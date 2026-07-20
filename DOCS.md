# DOCS — Документация бекенда ADMessenger-service

Технический справочник по бекенд-модулям сервиса. Документ ведётся поэтапно:
каждый этап описывает один модуль/подсистему — что это, как связано с остальными
и как этим пользоваться. Разделы добавляются по мере готовности.

> Документируется **только бекенд** (Node.js / TypeScript / Express / Socket.IO / Prisma).
> Клиентская часть в этот документ не входит.

## Оглавление и статус

| # | Тема | Файлы | Статус |
|---|------|-------|--------|
| 1 | Точка входа и запуск сервера | `src/index.ts`, `src/socket/index.ts`, `src/config/index.ts`, `src/logger.ts`, `src/prisma/client.ts`, `src/redis/client.ts` | ✅ Готово |
| 2 | Аутентификация (JWT) | `src/middleware/auth.ts`, `src/modules/auth/` | ⬜ Не расписано |
| 3 | Пользователи и контакты | `src/modules/users/` | ⬜ Не расписано |
| 4 | Чаты и сообщения | `src/modules/chats/` | ⬜ Не расписано |
| 5 | Звонки (WebRTC-сигналинг) | `src/modules/calls/` | ⬜ Не расписано |
| 6 | Presence (онлайн-статусы) | `src/modules/presence/` | ⬜ Не расписано |
| 7 | Уведомления (APNs) | `src/modules/notifications/` | ⬜ Не расписано |
| 8 | Медиа (заглушка) | `src/modules/media/` | ⬜ Не расписано |

---

## 1. Точка входа и запуск сервера

### Что это

Стартовая подсистема, которая поднимает единый HTTP-сервер и «навешивает» на него
два транспорта одновременно:

- **REST API** — на базе Express;
- **реал-тайм слой** — на базе Socket.IO.

Оба транспорта делят один и тот же экземпляр `http.Server`, поэтому REST и сокеты
работают на одном порту. Сюда же относятся общие инфраструктурные помощники:
конфигурация из окружения, логгер, singleton-клиенты Prisma и Redis.

### Файлы

| Файл | Назначение |
|------|------------|
| `src/index.ts` | Точка входа. Создаёт Express-приложение, монтирует роуты, поднимает `http.Server`, инициализирует Socket.IO, начинает слушать порт. |
| `src/socket/index.ts` | Фабрика `createSocketServer(httpServer)`: настраивает Socket.IO, JWT-аутентификацию хендшейка, presence и регистрацию доменных обработчиков. |
| `src/config/index.ts` | Единый объект `config` со всеми runtime-настройками, читаемыми из переменных окружения. |
| `src/logger.ts` | Минималистичный логгер с ISO-таймстампом (`log` / `warn` / `error`). |
| `src/prisma/client.ts` | Singleton `PrismaClient` (пул соединений к PostgreSQL). |
| `src/redis/client.ts` | Singleton-клиент Redis. |

### Как поднимается сервер (`src/index.ts`)

```ts
const app = express();
app.use(express.json());

app.use('/auth',  authRoutes);   // модуль auth
app.use('/calls', callsRoutes);  // модуль calls (REST-история)
app.use('/users', usersRoutes);  // модуль users
app.use('/chats', chatsRoutes);  // модуль chats

app.get('/health', (_req, res) => res.json({ ok: true }));

const httpServer = http.createServer(app);
createSocketServer(httpServer);              // тот же сервер отдаётся Socket.IO
httpServer.listen(config.port, () => { ... });
```

Ключевые моменты:

- **Единый сервер для REST и WebSocket.** `http.createServer(app)` оборачивает
  Express; этот же `httpServer` передаётся в `createSocketServer`. Отдельного порта
  для сокетов нет.
- **Точки монтирования REST-роутов:** `/auth`, `/calls`, `/users`, `/chats`.
  Каждый префикс соответствует одноимённому модулю в `src/modules/<module>/`.
- **`GET /health`** — простой healthcheck (`{ ok: true }`), удобен для проб
  Docker/оркестратора.
- **`express.json()`** — единственный глобальный middleware; тело запросов
  парсится как JSON. Авторизация подключается точечно в роутах модулей
  (`requireAuth`), а не глобально.
- В самом верху файла поднят лимит слушателей событий
  (`EventEmitter.defaultMaxListeners = 30`) — это связано с большим числом
  сокет-обработчиков, регистрируемых на каждое подключение.

### Инициализация Socket.IO (`src/socket/index.ts`)

`createSocketServer(httpServer)` возвращает настроенный `io` и делает следующее:

1. **CORS.** Открыт для всех источников (`origin: '*'`, методы `GET`/`POST`).
2. **Аутентификация хендшейка** (`io.use(...)`). Токен берётся из
   `socket.handshake.auth.token` **или** из заголовка `Authorization: Bearer <token>`.
   Токен проверяется через `jwt.verify(..., config.jwt.secret)`; результат —
   `JwtPayload` — кладётся в `socket.user`. Без валидного токена подключение
   отклоняется (`Unauthorized` / `Invalid token`).
3. **Комнаты по пользователю.** При подключении сокет входит в комнату с именем
   `userId` (`socket.join(userId)`). Это позволяет адресно слать события
   пользователю на все его устройства.
4. **Presence и мультиустройственность.** В памяти ведётся
   `Map<userId, число активных сокетов>`. При первом сокете пользователя он
   помечается онлайн (`presence.setOnline`) и остальным рассылается
   `presence:update { online: true }`. Новый клиент дополнительно получает
   снимок текущих онлайн-пользователей (`presence:snapshot`). На `disconnect`
   счётчик уменьшается; когда активных сокетов не остаётся — пользователь уходит
   офлайн (`presence.setOffline`) и рассылается `presence:update { online: false, lastSeen }`.
5. **Регистрация доменных обработчиков.** Для каждого сокета вызываются
   `registerCallHandlers(io, socket)` и `registerChatHandlers(io, socket)` —
   так модули `calls` и `chats` подключают свои сокет-события.

> Важно: счётчик подключений (`connectionCount`) — **in-memory**. При нескольких
> инстансах сервера или после рестарта это состояние не разделяется и теряется;
> для горизонтального масштабирования потребуется вынести его в Redis
> (см. модуль presence).

### Конфигурация (`src/config/index.ts`)

Весь runtime-конфиг собран в один объект `config`, значения читаются из
переменных окружения (с дефолтами для локальной разработки). Перед запуском
скопируйте `.env.example` → `.env`.

| Группа | Поля | Назначение |
|--------|------|------------|
| — | `port` | Порт HTTP-сервера (по умолчанию `3000`). |
| `jwt` | `secret`, `accessTtl`, `refreshTtl` | Секрет и TTL токенов. По умолчанию access = `15m`, refresh = `30d`. |
| `database` | `url` | Строка подключения к PostgreSQL. |
| `redis` | `url` | Адрес Redis (по умолчанию `redis://localhost:6379`). |
| `apns` | `keyPath`, `keyId`, `teamId`, `bundleId`, `production` | Настройки Apple Push Notification service (используются модулем notifications). |
| `turn` | `server`, `secret`, `ttl` | Параметры TURN-сервера для NAT-траверса WebRTC (модуль calls). |

Импортируется единообразно: `import { config } from '../config';`.

> ⚠️ `jwt.secret` по умолчанию — `'dev-secret-change-in-production'`. В проде
> обязательно задавайте `JWT_SECRET` через окружение.

### Инфраструктурные помощники

- **Логгер (`src/logger.ts`).** Тонкая обёртка над `console` с ISO-таймстампом:
  `import * as logger from '../logger'; logger.log('...')`. Даёт единый формат
  строк лога по всему бекенду.
- **Prisma (`src/prisma/client.ts`).** Экспортирует singleton `PrismaClient`
  с настроенным пулом (`connection_limit=20`, `pool_timeout=10`). Во всех модулях
  используйте именно этот импорт (`import prisma from '../../prisma/client'`), а не
  создавайте новый клиент — иначе пул соединений размножится.
- **Redis (`src/redis/client.ts`).** Singleton-клиент Redis; используется
  подсистемой presence для хранения онлайн-статусов.

### Взаимосвязи с другими модулями

```
src/index.ts
 ├── config            ← все настройки
 ├── logger            ← логирование старта
 ├── Express routes ──→ modules/auth, modules/calls, modules/users, modules/chats
 └── createSocketServer (src/socket)
      ├── middleware/auth (JwtPayload) ← проверка токена хендшейка
      ├── modules/presence            ← онлайн-статусы + Redis
      ├── modules/calls/calls.socket  ← registerCallHandlers
      └── modules/chats/chats.socket  ← registerChatHandlers
```

- **auth** — общий источник `JwtPayload`; используется и REST-middleware,
  и сокет-хендшейком.
- **presence** — вызывается прямо из сокет-слоя при connect/disconnect.
- **calls / chats** — регистрируют свои сокет-события через `register*Handlers`.
- **prisma / redis** — общие клиенты, к которым обращаются доменные модули.

### Как запустить

```bash
cp .env.example .env      # заполнить переменные окружения
npm run dev               # разработка (watch + авто-рестарт)

# либо
npm run build && npm start

# либо весь стек (postgres, redis, minio, coturn) через Docker
docker-compose up
```

После старта сервер слушает `config.port`; проверить живость —
`GET /health` → `{ "ok": true }`.

---
