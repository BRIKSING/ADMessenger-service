# DOCS.md — Документация бекенда ADMessenger-service

Технический справочник по модулям бекенда. Документируется **только серверный код**
(Node.js / TypeScript / Express / Socket.IO / Prisma). Клиентская часть в этот документ
не входит.

Документ пополняется постепенно, по одной теме за раз. Ниже — список тем по модулям
репозитория и их статус. Уже описанные темы отмечены `[x]`, ещё не расписанные — `[ ]`.

## Оглавление / статус тем

- [x] 1. Точка входа и инфраструктура сервера (`src/index.ts`, `src/socket`, `src/config`, `src/logger`, `src/prisma`, `src/redis`, `src/middleware/auth`)
- [ ] 2. Модуль аутентификации — `src/modules/auth`
- [ ] 3. Модуль пользователей — `src/modules/users`
- [ ] 4. Модуль чатов — `src/modules/chats`
- [ ] 5. Модуль звонков (WebRTC-сигналинг) — `src/modules/calls`
- [ ] 6. Presence (онлайн-статусы) — `src/modules/presence`
- [ ] 7. Push-уведомления (APNs) — `src/modules/notifications`
- [ ] 8. Медиа (заглушка) — `src/modules/media`
- [ ] 9. Схема базы данных — `prisma/schema.prisma`

---

## 1. Точка входа и инфраструктура сервера

### Назначение

Это фундамент, на котором держатся все остальные модули: он поднимает единый HTTP-сервер,
на котором одновременно работают REST API (Express) и реальновременный слой (Socket.IO),
инициализирует общие зависимости (конфиг, логгер, клиенты PostgreSQL и Redis) и подключает
сквозную аутентификацию по JWT. Прежде чем разбираться в конкретном фича-модуле, полезно
понимать, как именно приходит запрос и какие общие сервисы ему доступны.

### Состав темы

| Файл | Роль |
|------|------|
| `src/index.ts` | Точка входа. Собирает Express-приложение, монтирует роуты, создаёт `http.Server`, поднимает Socket.IO, слушает порт. |
| `src/socket/index.ts` | Фабрика Socket.IO-сервера: аутентификация хендшейка, комнаты по `userId`, presence, подключение хендлеров модулей. |
| `src/config/index.ts` | Единая точка чтения всех переменных окружения. |
| `src/logger.ts` | Тонкая обёртка над `console.*` с ISO-таймстампом. |
| `src/prisma/client.ts` | Синглтон Prisma-клиента (PostgreSQL) с настроенным пулом соединений. |
| `src/redis/client.ts` | Синглтон Redis-клиента (`ioredis`). |
| `src/middleware/auth.ts` | JWT: middleware `requireAuth` для REST + `signAccessToken` + тип `JwtPayload`. |

### Как поднимается сервер (`src/index.ts`)

```
dotenv/config            → загрузка .env
EventEmitter.defaultMaxListeners = 30   → снимает предупреждение при множестве сокет-слушателей
express() + express.json()              → JSON-парсер тела запросов
app.use('/auth' | '/calls' | '/users' | '/chats', ...)  → монтирование REST-роутов модулей
GET /health → { ok: true }              → простой health-check (без авторизации)
http.createServer(app)                  → один HTTP-сервер на REST и WebSocket
createSocketServer(httpServer)          → навешивание Socket.IO на тот же сервер
httpServer.listen(config.port)          → старт (порт из config, по умолчанию 3000)
```

Ключевая архитектурная особенность: **REST и Socket.IO делят один `http.Server`**. Отдельного
порта под сокеты нет — WebSocket-соединения апгрейдятся на том же порту, что и HTTP.

### Реальновременный слой (`src/socket/index.ts`)

`createSocketServer(httpServer)` создаёт `socket.io`-сервер (CORS открыт: `origin: '*'`) и:

1. **Аутентификация хендшейка** (`io.use`): токен берётся из `handshake.auth.token`
   либо из заголовка `Authorization: Bearer <token>`. Токен проверяется тем же
   `config.jwt.secret`, что и REST. При успехе в `socket.user` кладётся `JwtPayload`
   (`{ userId, phone }`); при отсутствии/невалидности — соединение отклоняется.
2. **Комнаты по пользователю**: при `connection` сокет делает `socket.join(userId)`.
   Благодаря этому любой модуль может адресно доставить событие пользователю через
   `io.to(userId).emit(...)`, не зная конкретный `socket.id`. Это используют и звонки,
   и чаты.
3. **Учёт нескольких устройств**: in-memory `Map<userId, число активных сокетов>`
   (`connectionCount`). Пользователь считается онлайн, пока у него хотя бы один сокет.
   - Первый сокет пользователя (`prev === 0`) рассылает всем `presence:update { online: true }`.
   - Новому клиенту сразу отправляется `presence:snapshot { onlineUserIds }` — снимок
     тех, кто уже онлайн.
   - При `disconnect` счётчик уменьшается; когда он падает до нуля — вызывается
     `presence.setOffline(userId)` и всем рассылается `presence:update { online: false, lastSeen }`.
4. **Подключение модулей**: в конце обработчика `connection` вызываются
   `registerCallHandlers(io, socket)` и `registerChatHandlers(io, socket)` — именно так
   сокет-логика модулей звонков и чатов «навешивается» на каждое соединение.

> ⚠️ `connectionCount` живёт в памяти процесса и **теряется при рестарте**, а также не
> шардируется между несколькими инстансами. Для горизонтального масштабирования presence
> опирается ещё и на Redis (см. тему 6).

### Конфигурация (`src/config/index.ts`)

Весь рантайм-конфиг читается из переменных окружения в один объект `config`. Импортируйте
его, а не `process.env` напрямую:

```ts
import { config } from './config';
config.port;            // PORT (default 3000)
config.jwt.secret;      // JWT_SECRET (в проде обязательно переопределить!)
config.jwt.accessTtl;   // JWT_ACCESS_TTL (default '15m')
config.database.url;    // DATABASE_URL
config.redis.url;       // REDIS_URL (default redis://localhost:6379)
config.apns.*;          // APNS_* — ключ, keyId, teamId, bundleId, production
config.turn.*;          // TURN_SERVER / TURN_SECRET / TURN_TTL для WebRTC
```

Для локального запуска: `cp .env.example .env` и заполнить значения.

### Аутентификация (`src/middleware/auth.ts`)

Единый JWT-контур для REST и сокетов (общий `config.jwt.secret`):

- `JwtPayload = { userId: string; phone: string }` — полезная нагрузка токена.
- `requireAuth(req, res, next)` — Express-middleware для REST. Ждёт заголовок
  `Authorization: Bearer <token>`, проверяет подпись, кладёт результат в `req.user`.
  Иначе отвечает `401`. Тип `Request.user` расширен глобально (`declare global`), поэтому
  в защищённых роутах `req.user` типизирован без приведения.
- `signAccessToken(payload)` — подписывает access-токен со сроком `config.jwt.accessTtl`.
  Используется модулем `auth` при логине. Refresh-токенов пока нет (в конфиге есть
  `refreshTtl`, но он ещё не задействован).

### Логирование (`src/logger.ts`)

Минимальная обёртка: `log` / `warn` / `error` дублируют `console.*`, добавляя в начало
ISO-таймстамп (`new Date().toISOString()`). Во всех модулях принято импортировать
`import * as logger from '.../logger'` и писать `logger.log(...)`, а не звать `console`
напрямую.

### Клиенты БД и Redis

- **Prisma** (`src/prisma/client.ts`) — синглтон `PrismaClient`. К `DATABASE_URL`
  на лету дописываются параметры пула (`connection_limit=20&pool_timeout=10`).
  Импортируется как `import prisma from '../../prisma/client'` во всех сервисах,
  работающих с БД.
- **Redis** (`src/redis/client.ts`) — синглтон `ioredis` с `lazyConnect: true`
  (соединение открывается при первом обращении) и `maxRetriesPerRequest: 3`.
  Ошибки соединения логируются. Используется presence-слоем.

### Взаимосвязи с другими модулями

```
                         ┌────────────────────────────┐
   HTTP :PORT  ─────────▶│        http.Server          │
                         └──────────────┬──────────────┘
              ┌──────────────┬──────────┴───────────┐
              ▼              ▼                        ▼
        Express app     Socket.IO (io)          GET /health
              │              │
   ┌──────────┴───────┐   io.use(JWT) → socket.user
   │ /auth  /users    │   join(userId) → комнаты
   │ /calls /chats    │   registerCallHandlers / registerChatHandlers
   └──────────────────┘
        common: config · logger · prisma · redis · requireAuth/JwtPayload
```

- **auth / users / calls / chats** монтируются как REST-роутеры в `index.ts` и защищаются
  `requireAuth`.
- **calls / chats** дополнительно регистрируют сокет-хендлеры через `src/socket`.
- **presence** вызывается прямо из `src/socket` на connect/disconnect и хранит статусы в Redis.
- **config / logger / prisma / redis / auth-middleware** — общие зависимости, которые
  импортируют практически все модули.

### Как запустить

```bash
npm run dev      # watch-режим (авто-рестарт)
npm run build    # TypeScript → dist/
npm start        # запуск собранного dist/
docker-compose up   # полный стек: postgres, redis, minio, coturn
```

После старта доступен `GET /health` → `{ "ok": true }` для проверки живости сервиса.
