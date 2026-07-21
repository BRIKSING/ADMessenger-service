# DOCS.md — Документация бекенда ADMessenger-service

Технический справочник по бекенду **ADMessenger-service** — Node.js/TypeScript
сервис для семейного мессенджера (REST на Express + real-time на Socket.IO,
работающие на одном HTTP-сервере).

Документ ведётся помодульно. Каждый запуск технического писателя добавляет одну
новую тему. Ниже — реестр тем; отмеченные ✅ уже расписаны, ⬜ ждут очереди.

## Реестр тем (модули бекенда)

| # | Тема | Файлы | Статус |
|---|------|-------|--------|
| 1 | Точка входа и общая архитектура | `src/index.ts`, `src/socket/index.ts`, `src/logger.ts` | ✅ |
| 2 | Конфигурация | `src/config/index.ts`, `.env.example` | ✅ |
| 3 | База данных и Prisma | `prisma/schema.prisma`, `prisma/migrations/`, `src/prisma/client.ts` | ⬜ |
| 4 | Redis-клиент | `src/redis/client.ts` | ⬜ |
| 5 | Аутентификация | `src/middleware/auth.ts`, `src/modules/auth/` | ⬜ |
| 6 | Пользователи и контакты | `src/modules/users/` | ⬜ |
| 7 | Чаты | `src/modules/chats/` | ⬜ |
| 8 | Звонки и WebRTC-сигналинг | `src/modules/calls/` | ⬜ |
| 9 | Presence (онлайн-статусы) | `src/modules/presence/` | ⬜ |
| 10 | Push-уведомления | `src/modules/notifications/` | ⬜ |
| 11 | Медиа (заглушка) | `src/modules/media/` | ⬜ |

---

## 1. Точка входа и общая архитектура

**Файлы:** `src/index.ts`, `src/socket/index.ts`, `src/logger.ts`

### Что это за модуль

Это «корень» приложения — код, который поднимает и связывает всё остальное.
Один процесс Node.js обслуживает **два транспорта одновременно** поверх одного
`http.Server`:

- **REST API** — Express-приложение с JSON-роутами;
- **Real-time слой** — сервер Socket.IO, подключённый к тому же HTTP-серверу.

Разделения на два порта нет: и HTTP-запросы, и WebSocket-соединения приходят на
один и тот же `config.port` (по умолчанию `3000`).

### Как устроен запуск (`src/index.ts`)

Порядок инициализации:

1. `import 'dotenv/config'` — переменные окружения из `.env` загружаются **первым
   делом**, до импорта `config`, иначе конфиг прочитает пустые значения.
2. `EventEmitter.defaultMaxListeners = 30` — поднимает лимит слушателей, чтобы
   Node не сыпал предупреждениями `MaxListenersExceededWarning` при большом числе
   параллельных сокет-соединений и обработчиков.
3. Создаётся Express-приложение, включается `express.json()` для разбора тела
   запроса в JSON.
4. Монтируются роут-модули по префиксам:

   | Префикс | Роутер | Модуль |
   |---------|--------|--------|
   | `/auth`  | `authRoutes`  | `src/modules/auth` |
   | `/calls` | `callsRoutes` | `src/modules/calls` |
   | `/users` | `usersRoutes` | `src/modules/users` |
   | `/chats` | `chatsRoutes` | `src/modules/chats` |

5. `GET /health` — простой liveness-эндпоинт, отвечает `{ ok: true }` без
   аутентификации (удобно для healthcheck в Docker/оркестраторе).
6. `http.createServer(app)` оборачивает Express в HTTP-сервер.
7. `createSocketServer(httpServer)` навешивает Socket.IO на этот же сервер.
8. `httpServer.listen(config.port, …)` — старт прослушивания порта.

Модуль ничего не экспортирует — это исполняемая точка входа (её запускает
`npm start` через `dist/index.js` или `npm run dev` в watch-режиме).

### Real-time слой (`src/socket/index.ts`)

`createSocketServer(httpServer)` создаёт `socket.io`-сервер и возвращает
экземпляр `io`. Ключевые обязанности:

- **CORS:** `origin: '*'` — приём соединений с любого источника (продовое
  окружение стоит ужесточить).
- **Аутентификация handshake (`io.use`)** — до установки соединения проверяется
  JWT. Токен берётся из `socket.handshake.auth.token` **или** из заголовка
  `Authorization: Bearer <token>`. Валидный payload (`JwtPayload`) кладётся в
  `socket.user`; при отсутствии/невалидности токена соединение отклоняется
  (`Unauthorized` / `Invalid token`). Тип расширенного сокета — `AuthSocket`.
- **Комнаты по пользователю:** при подключении сокет входит в комнату с именем
  `userId` (`socket.join(userId)`). Это позволяет адресовать событие конкретному
  пользователю на всех его устройствах разом — механизм, на котором держатся
  личные уведомления, входящие звонки и доставка сообщений.
- **Учёт presence (multi-device):** in-memory `Map<userId, число сокетов>`
  (`connectionCount`) считает активные соединения на пользователя. Первое
  устройство переводит пользователя в онлайн и рассылает `presence:update`
  остальным; последнее закрытое соединение — в офлайн (с записью `lastSeen`).
  Новый клиент сразу получает снимок онлайн-пользователей событием
  `presence:snapshot`. Детали — в теме 9 (Presence).
- **Регистрация обработчиков:** для каждого подключения вызываются
  `registerCallHandlers(io, socket)` и `registerChatHandlers(io, socket)` —
  именно они навешивают доменные события звонков и чатов.

### Взаимосвязи с другими модулями

```
                       ┌───────────────────────────┐
                       │        src/index.ts        │
                       │  Express app + http.Server │
                       └──────────┬────────────┬────┘
                     REST-роуты   │            │  createSocketServer()
        ┌──────────────┬──────────┴───┐        │
        ▼              ▼              ▼         ▼
   /auth,/users   /chats,/calls   /health   src/socket/index.ts
   (modules/*)    (modules/*)               (Socket.IO + JWT + presence)
        │              │                         │  registerXxxHandlers()
        │              │                         ▼
        │              │                 modules/calls/calls.socket.ts
        │              │                 modules/chats/chats.socket.ts
        └──────────────┴──── config, middleware/auth, prisma, redis, logger
```

Модуль зависит от:

- `src/config` — порт, секрет JWT, параметры Redis/APNs/TURN (тема 2).
- `src/middleware/auth` — тип `JwtPayload` и проверка токена; тот же секрет, что
  и у REST-мидлвари `requireAuth` (тема 5).
- Роут-модули `modules/{auth,calls,users,chats}` — HTTP-часть (темы 5–8).
- Сокет-обработчики `modules/calls/calls.socket`, `modules/chats/chats.socket`
  (темы 7–8) и `modules/presence` (тема 9).
- `src/logger` — логирование старта и событий presence.

От этого модуля напрямую **никто не импортирует** (кроме процесса запуска):
`index.ts` — вершина графа зависимостей.

### Логирование (`src/logger.ts`)

Тонкая обёртка над `console`, добавляющая ISO-таймстамп к каждой строке. Три
функции: `log`, `warn`, `error`. Используется во всём бекенде через
`import * as logger from '../logger'`. Отдельного файла/уровня логирования и
транспорта пока нет — вывод идёт в stdout/stderr.

### Как использовать / расширять

- **Добавить новый REST-модуль:** создать `src/modules/<name>/<name>.routes.ts`,
  экспортировать `express.Router()` по умолчанию и подключить в `index.ts`:
  `app.use('/<name>', <name>Routes)`.
- **Добавить real-time событие:** реализовать `registerXxxHandlers(io, socket)`
  в модуле и вызвать его в `io.on('connection', …)` внутри `src/socket/index.ts`.
  Чтобы адресовать событие пользователю — эмитить в комнату `io.to(userId)`.
- **Запуск локально:** `npm run dev` (watch), либо `npm run build && npm start`.
  Полный стек с Postgres/Redis/MinIO/coturn — `docker-compose up`.
- **Проверка живости:** `GET /health` → `{ "ok": true }`.

---

## 2. Конфигурация

**Файлы:** `src/config/index.ts`, `.env.example`

### Что это за модуль

Единая точка чтения runtime-настроек. Весь бекенд получает параметры **только
отсюда** — прямых обращений к `process.env` в доменном коде быть не должно.
`src/config/index.ts` собирает переменные окружения в один типизированный
объект `config`, а `.env.example` играет роль шаблона: перечисляет все
переменные, которые сервис умеет читать, с безопасными значениями для
локальной разработки.

Модуль экспортирует единственную именованную константу:

```ts
import { config } from './config';   // путь относительный, глубина зависит от места
```

Первая строка файла — `import 'dotenv/config'`. Она загружает `.env` в
`process.env` в момент импорта модуля, поэтому `config` можно безопасно читать
сразу после импорта. Дублирующий `import 'dotenv/config'` есть и в `src/index.ts`
(тема 1) — это осознанная подстраховка на случай, когда `config` импортируется
раньше точки входа: `dotenv` идемпотентен и повторный вызов ничего не ломает.

### Структура объекта `config`

| Ключ | Переменные окружения | Значение по умолчанию | Назначение |
|------|----------------------|-----------------------|------------|
| `port` | `PORT` | `3000` | Порт HTTP-сервера (REST + Socket.IO, тема 1). |
| `jwt.secret` | `JWT_SECRET` | `dev-secret-change-in-production` | Секрет подписи/проверки JWT. |
| `jwt.accessTtl` | `JWT_ACCESS_TTL` | `15m` | TTL access-токена. |
| `jwt.refreshTtl` | `JWT_REFRESH_TTL` | `30d` | TTL refresh-токена (зарезервировано; refresh пока не реализован). |
| `database.url` | `DATABASE_URL` | `''` (пусто) | Строка подключения PostgreSQL для Prisma (тема 3). |
| `redis.url` | `REDIS_URL` | `redis://localhost:6379` | Адрес Redis (тема 4). |
| `apns.keyPath` | `APNS_KEY_PATH` | `''` | Путь к `.p8`-ключу APNs (тема 10). |
| `apns.keyId` | `APNS_KEY_ID` | `''` | Key ID APNs. |
| `apns.teamId` | `APNS_TEAM_ID` | `''` | Team ID разработчика Apple. |
| `apns.bundleId` | `APNS_BUNDLE_ID` | `''` | Bundle ID приложения (для `note.topic`). |
| `apns.production` | `NODE_ENV` | `false` | `true`, если `NODE_ENV === 'production'` — выбор prod/sandbox шлюза APNs. |
| `turn.server` | `TURN_SERVER` | `''` | Адрес TURN-сервера для WebRTC (тема 8). |
| `turn.secret` | `TURN_SECRET` | `''` | Общий секрет для генерации временных TURN-креденшелов. |
| `turn.ttl` | `TURN_TTL` | `3600` | Срок жизни выданных TURN-креденшелов, сек. |

### Правила преобразования типов

- **Числа:** `port` и `turn.ttl` оборачиваются в `Number(...)`. Используется
  паттерн `Number(process.env.X) || default`: если переменная не задана или не
  парсится в число, `Number` вернёт `NaN`, `NaN || default` даст значение по
  умолчанию. Побочный эффект: `0` — тоже falsy, поэтому явно задать `PORT=0` или
  `TURN_TTL=0` нельзя, всегда подставится дефолт (`3000` / `3600`).
- **Булево `apns.production`:** вычисляется из `NODE_ENV`, отдельной переменной
  нет.
- **Строки:** для всех остальных полей — `process.env.X || default`. Пустая
  строка (`''`) для `database.url`, `apns.*`, `turn.*` означает «фича не
  сконфигурирована»; потребляющий код проверяет это сам (например, инициализация
  APNs в теме 10 пропускается при пустом `keyPath`).

### Взаимосвязи с другими модулями

`config` — низкоуровневый модуль без зависимостей от остального кода
(зависит только от `dotenv`). От него, наоборот, зависят почти все:

```
                         ┌────────────────────┐
                         │  src/config/index  │  ← process.env / .env
                         └─────────┬──────────┘
        ┌──────────┬──────────┬────┴─────┬───────────┬──────────────┐
        ▼          ▼          ▼          ▼           ▼              ▼
   index.ts   middleware/  socket/    redis/    modules/       modules/
   (port)      auth (jwt)  index(jwt) client    calls.routes   notifications
                                      (redis)   (turn)         (apns)
```

Конкретные потребители (по результатам поиска использований):

- `src/index.ts` — `config.port` для `listen` (тема 1).
- `src/middleware/auth.ts` — `config.jwt.secret` и `config.jwt.accessTtl` для
  подписи/проверки токенов (тема 5).
- `src/socket/index.ts` — `config.jwt.secret` для проверки JWT на handshake
  (тема 1).
- `src/redis/client.ts` — `config.redis.url` (тема 4).
- `src/modules/calls/calls.routes.ts` — `config.turn.{server,secret,ttl}` для
  выдачи временных TURN-креденшелов клиенту (тема 8).
- `src/modules/notifications/notifications.service.ts` — весь блок `config.apns`
  для инициализации и отправки push (тема 10).

> ⚠️ **JWT-секрет должен совпадать** у REST-мидлвари (`middleware/auth`) и у
> сокет-хендшейка (`socket/index`), иначе токен, валидный для HTTP, будет
> отвергнут на WebSocket. Поскольку оба читают одно и то же `config.jwt.secret`,
> согласованность гарантирована самим фактом единого источника — это одна из
> причин, почему настройки собраны в одном модуле.

### `.env.example` vs `config`

`.env.example` — исчерпывающий список переменных для копирования в `.env`
(`cp .env.example .env`). Он **шире**, чем объект `config`: часть переменных
потребляется не Node-кодом, а инфраструктурой из `docker-compose` и пока не
подключёнными сервисами. Такие переменные в `config` отсутствуют:

| Переменная(ые) | Где используется | В `config`? |
|----------------|------------------|-------------|
| `S3_ENDPOINT`, `S3_BUCKET`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` | Медиа/MinIO — модуль-заглушка (тема 11) | нет |
| `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD` | Контейнер MinIO в `docker-compose` | нет |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | Контейнер Postgres в `docker-compose` (Prisma читает готовый `DATABASE_URL`) | нет |
| `SMS_PROVIDER`, `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM` | Планируемая SMS/OTP-верификация (не реализована) | нет |

Обратное тоже верно: `JWT_REFRESH_TTL` присутствует и в `.env.example`, и в
`config.jwt.refreshTtl`, но refresh-токены в текущей реализации не выпускаются —
поле зарезервировано на будущее.

### Как использовать / расширять

- **Прочитать настройку:** `import { config } from '<путь>/config'` и обращаться
  к полю (`config.jwt.secret`). Никогда не читайте `process.env` напрямую в
  доменном коде — добавьте поле в `config`.
- **Добавить новую настройку:**
  1. Добавьте переменную в `.env.example` с безопасным дефолтом-примером.
  2. Добавьте поле в объект `config` с той же логикой дефолта
     (`process.env.X || default` для строк, `Number(process.env.X) || default`
     для чисел).
  3. Потребляйте через `config.<...>`.
- **Секреты в проде:** обязательно переопределите `JWT_SECRET`, `TURN_SECRET`,
  пароли БД и креды APNs — дефолты в коде и `.env.example` предназначены только
  для локальной разработки.
- **Локальный старт:** `cp .env.example .env`, при необходимости отредактировать,
  затем `npm run dev` или `docker-compose up` (compose пробрасывает те же
  переменные в контейнеры).
