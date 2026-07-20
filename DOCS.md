# DOCS.md — Техническая документация бекенда ADMessenger-service

Документация серверной части мессенджера для семейного общения.
Сервис написан на **Node.js + TypeScript**, отдаёт одновременно REST API (Express)
и real-time слой (Socket.IO) на одном HTTP-сервере.

Документ ведётся по модулям репозитория. Каждая тема расписывается отдельно:
что это за модуль, с чем он связан и как им пользоваться.

## Оглавление тем

Статус: ✅ — расписано, ⬜ — ещё не расписано.

| # | Тема | Файлы | Статус |
|---|------|-------|--------|
| 1 | [Ядро и инфраструктура](#1-ядро-и-инфраструктура) | `src/index.ts`, `src/config/`, `src/prisma/`, `src/redis/`, `src/socket/`, `src/logger.ts` | ✅ |
| 2 | Модуль Auth (аутентификация) | `src/middleware/auth.ts`, `src/modules/auth/` | ⬜ |
| 3 | Модуль Users (контакты, поиск, блокировки) | `src/modules/users/` | ⬜ |
| 4 | Модуль Chats (текстовые чаты) | `src/modules/chats/` | ⬜ |
| 5 | Модуль Calls (WebRTC-сигналинг) | `src/modules/calls/` | ⬜ |
| 6 | Модуль Presence (онлайн-статусы) | `src/modules/presence/` | ⬜ |
| 7 | Модуль Notifications (push/APNs) | `src/modules/notifications/` | ⬜ |
| 8 | База данных (Prisma schema) | `prisma/schema.prisma` | ⬜ |

---

## 1. Ядро и инфраструктура

Это базовый слой сервиса — «каркас», который поднимает HTTP-сервер, подключает
Express и Socket.IO, читает конфигурацию из окружения и предоставляет остальным
модулям единые клиенты к PostgreSQL и Redis, а также логгер. Своей бизнес-логики
почти не содержит: его задача — собрать приложение из модулей и запустить.

### 1.1 Точка входа — `src/index.ts`

Файл, который выполняется командами `npm start` / `npm run dev`. Пошагово:

1. `import 'dotenv/config'` — переменные из `.env` попадают в `process.env`.
2. `EventEmitter.defaultMaxListeners = 30` — поднимает лимит слушателей событий
   (Socket.IO и WebRTC-сигналинг вешают много обработчиков, дефолтные 10 приводили
   бы к предупреждениям о «возможной утечке»).
3. Создаётся Express-приложение, включается парсер JSON-тел (`express.json()`).
4. Монтируются роутеры модулей:

   | Префикс | Роутер | Модуль |
   |---------|--------|--------|
   | `/auth` | `authRoutes` | Auth |
   | `/calls` | `callsRoutes` | Calls |
   | `/users` | `usersRoutes` | Users |
   | `/chats` | `chatsRoutes` | Chats |

5. `GET /health` → `{ ok: true }` — проба живости для оркестраторов/балансировщиков.
6. Express-приложение оборачивается в `http.createServer(app)`. **Важно:** REST и
   WebSocket живут на одном `http.Server` — Socket.IO подключается к нему через
   `createSocketServer(httpServer)` (см. 1.5), поэтому и API, и сокеты слушают один
   и тот же порт.
7. `httpServer.listen(config.port, …)` — старт, порт берётся из конфига.

Чтобы **подключить новый REST-модуль**, достаточно добавить его роутер и строку
`app.use('/<prefix>', <router>)` рядом с существующими.

### 1.2 Конфигурация — `src/config/index.ts`

Экспортирует единый объект `config`. Вся runtime-настройка читается **только**
из переменных окружения — в коде хардкода нет. У большинства значений есть
дефолты для локальной разработки (но не для продакшена — например,
`JWT_SECRET` по умолчанию `'dev-secret-change-in-production'`).

Разделы объекта `config`:

| Раздел | Поля | Назначение |
|--------|------|-----------|
| `port` | `PORT` (по умолч. `3000`) | Порт HTTP-сервера |
| `jwt` | `secret`, `accessTtl` (`15m`), `refreshTtl` (`30d`) | Подпись и TTL токенов |
| `database` | `url` (`DATABASE_URL`) | Строка подключения к PostgreSQL |
| `redis` | `url` (по умолч. `redis://localhost:6379`) | Подключение к Redis |
| `apns` | `keyPath`, `keyId`, `teamId`, `bundleId`, `production` | Apple Push Notifications (для модуля Notifications) |
| `turn` | `server`, `secret`, `ttl` (`3600`) | TURN-сервер для WebRTC NAT traversal |

Локальный старт: скопируйте `.env.example` → `.env` и заполните значения.
**Правило:** новые настройки добавляются полем в `config`, а не читаются из
`process.env` напрямую в модулях — так все параметры видны в одном месте.

### 1.3 Клиент PostgreSQL — `src/prisma/client.ts`

Экспортирует **singleton** `PrismaClient` (`export default prisma`). Все модули
импортируют именно этот экземпляр — второй раз `new PrismaClient()` создавать
нельзя, иначе быстро исчерпается пул соединений БД.

К строке `DATABASE_URL` на лету дописываются параметры пула
`connection_limit=20&pool_timeout=10` (корректно через `?` или `&` в зависимости
от того, есть ли уже query-строка в URL).

Использование в модуле:

```ts
import prisma from '../../prisma/client';
const user = await prisma.user.findUnique({ where: { id } });
```

Схема данных и миграции лежат в `prisma/schema.prisma` и `prisma/migrations/`
(подробно — в теме 8). После изменения схемы: `npm run prisma:generate`,
затем `npm run prisma:migrate`.

### 1.4 Клиент Redis — `src/redis/client.ts`

Экспортирует **singleton** клиента `ioredis` (`export default redis`). Опции:

- `lazyConnect: true` — соединение открывается при первой команде, а не на импорте
  (сервис поднимается, даже если Redis временно недоступен).
- `maxRetriesPerRequest: 3` — ограничение повторов на команду.
- Ошибки подключения логируются через общий логгер, приложение при этом не падает.

Redis используется как быстрое хранилище эфемерного состояния — в первую очередь
онлайн-статусов (модуль Presence, тема 6).

### 1.5 Бутстрап Socket.IO — `src/socket/index.ts`

`createSocketServer(httpServer)` навешивает Socket.IO на общий HTTP-сервер и
возвращает экземпляр `io`. Здесь сосредоточена сквозная real-time логика,
общая для всех сокет-модулей.

**Авторизация handshake (`io.use`).** Токен берётся из `handshake.auth.token`
или из заголовка `Authorization: Bearer <token>`. Он верифицируется тем же
`config.jwt.secret`, что и REST; расшифрованный `JwtPayload` кладётся в
`socket.user`. Тип `AuthSocket` (`interface AuthSocket extends Socket { user: JwtPayload }`)
экспортируется отсюда и используется во всех сокет-обработчиках. Нет валидного
токена → соединение отклоняется (`Unauthorized` / `Invalid token`).

**Комнаты и мультиустройство.** При подключении сокет входит в комнату с именем
`userId` (`socket.join(userId)`). Это позволяет адресно слать события конкретному
пользователю на все его устройства сразу — этим механизмом пользуются Calls и Chats.
Число активных сокетов на пользователя считается в in-memory `Map<userId, count>`
`connectionCount` — поддержка нескольких устройств одновременно.

**Presence на уровне соединения** (детали — тема 6):
- при подключении вызывается `presence.setOnline(userId)`;
- новый клиент получает снимок онлайн-пользователей событием `presence:snapshot`;
- при **первом** устройстве пользователя остальным рассылается
  `presence:update { userId, online: true }`;
- при `disconnect` счётчик уменьшается, и только когда обнулился (вышло последнее
  устройство) — `presence.setOffline(userId)` и общий `presence:update { online: false, lastSeen }`.

**Регистрация обработчиков модулей.** Для каждого соединения вызываются
`registerCallHandlers(io, authSocket)` и `registerChatHandlers(io, authSocket)`.
Чтобы добавить новый real-time модуль, реализуйте функцию вида
`register<Feature>Handlers(io, socket)` и вызовите её здесь.

> ⚠️ `connectionCount` живёт в памяти процесса и **теряется при рестарте**, а также
> не разделяется между несколькими инстансами сервиса. Для горизонтального
> масштабирования этот учёт нужно выносить в Redis (adapter/pub-sub).

### 1.6 Логгер — `src/logger.ts`

Минималистичная обёртка над `console`, добавляющая ISO-таймстамп в начало каждой
строки. Экспортирует `log`, `warn`, `error`. Во всём коде принято логировать через
него, а не через `console.*` напрямую:

```ts
import * as logger from '../logger';
logger.log('[presence] connected:', userId);
```

### 1.7 Как всё связано

```
                         ┌────────────────────────────┐
   .env ──► config ──►   │        src/index.ts        │
                         │  http.Server (один порт)   │
                         └───────┬──────────────┬─────┘
                                 │              │
                     Express (REST)      Socket.IO (createSocketServer)
                       /auth /users        handshake-auth (JWT)
                       /calls /chats        комнаты по userId
                                 │              │
                                 ▼              ▼
                          модули: auth · users · chats · calls · presence · notifications
                                 │              │
                          prisma (singleton)   redis (singleton)
                                 │              │
                              PostgreSQL      Redis
```

Ключевые правила слоя ядра:
- один общий `http.Server` для REST и WebSocket;
- единый секрет JWT (`config.jwt.secret`) и для REST-мидлвары, и для handshake сокета;
- **singleton**-клиенты `prisma` и `redis` — импортировать, не пересоздавать;
- вся конфигурация — через объект `config`, логирование — через `logger`.

---

*Следующая нерасписанная тема: №2 «Модуль Auth (аутентификация)».*
