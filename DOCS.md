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

Единая точка чтения runtime-настроек. Весь бекенд получает параметры **только**
через объект `config`, экспортируемый из `src/config/index.ts`, а не через прямое
обращение к `process.env` в бизнес-логике. Это даёт три вещи: значения по
умолчанию собраны в одном месте, приведение типов (`Number(...)`) делается один
раз, а список «что вообще настраивается» виден целиком.

Первая строка модуля — `import 'dotenv/config'`. Она подхватывает переменные из
файла `.env` в `process.env` в момент импорта. Важно: `src/index.ts` тоже делает
`import 'dotenv/config'` самым первым, до импорта `config`, — dotenv идемпотентен
(повторный вызов ничего не ломает), но порядок гарантирует, что к моменту чтения
`config` переменные окружения уже загружены.

### Структура объекта `config`

| Ключ | Переменные окружения | Значение по умолчанию | Назначение |
|------|----------------------|-----------------------|------------|
| `port` | `PORT` | `3000` | Порт HTTP+Socket.IO сервера (тема 1) |
| `jwt.secret` | `JWT_SECRET` | `dev-secret-change-in-production` | Секрет подписи/проверки JWT |
| `jwt.accessTtl` | `JWT_ACCESS_TTL` | `15m` | TTL access-токена |
| `jwt.refreshTtl` | `JWT_REFRESH_TTL` | `30d` | TTL refresh-токена (зарезервировано) |
| `database.url` | `DATABASE_URL` | `''` (пусто) | Строка подключения PostgreSQL для Prisma (тема 3) |
| `redis.url` | `REDIS_URL` | `redis://localhost:6379` | Подключение к Redis (тема 4) |
| `apns.keyPath` | `APNS_KEY_PATH` | `''` | Путь к `.p8`-ключу APNs (тема 10) |
| `apns.keyId` | `APNS_KEY_ID` | `''` | Key ID ключа APNs |
| `apns.teamId` | `APNS_TEAM_ID` | `''` | Team ID Apple-аккаунта |
| `apns.bundleId` | `APNS_BUNDLE_ID` | `''` | Bundle ID приложения |
| `apns.production` | `NODE_ENV` | `false` | `true`, если `NODE_ENV === 'production'` — выбор prod/sandbox шлюза APNs |
| `turn.server` | `TURN_SERVER` | `''` | Адрес TURN-сервера для WebRTC NAT-traversal (тема 8) |
| `turn.secret` | `TURN_SECRET` | `''` | Общий секрет TURN для генерации временных креденшелов |
| `turn.ttl` | `TURN_TTL` | `3600` | Срок жизни TURN-креденшела, сек |

Приведение типов: `port` и `turn.ttl` оборачиваются в `Number(...)` (env-значения
всегда строки); `apns.production` — производное булево от `NODE_ENV`.

### Значения по умолчанию и «безопасный локальный старт»

Дефолты подобраны так, чтобы сервис поднимался локально «из коробки» без полного
`.env`: порт `3000`, Redis на `localhost:6379`, dev-секрет JWT. Есть два
исключения без разумного дефолта:

- `database.url` по умолчанию **пустая строка** — без валидного `DATABASE_URL`
  Prisma-клиент (тема 3) не подключится. Это обязательная переменная.
- `jwt.secret` по умолчанию — предупреждающая строка
  `dev-secret-change-in-production`. Её **обязательно** переопределять в проде:
  оставленный дефолт означает, что любой может подписать валидный токен.

### `.env.example` vs. реально читаемые переменные

`.env.example` — шаблон для копирования (`cp .env.example .env`), но он **шире**,
чем то, что читает `config`. Часть переменных в примере предназначена для
`docker-compose` (тема инфраструктуры) и для ещё не реализованных модулей, а в
код через `config` пока **не попадает**:

- `S3_ENDPOINT`, `S3_BUCKET`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`,
  `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD` — для MinIO/S3; модуль `media`
  (тема 11) — заглушка, `config` их не читает.
- `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` — используются контейнером
  Postgres в `docker-compose`; приложение работает с готовой `DATABASE_URL`.
- `SMS_PROVIDER`, `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM` —
  зарезервированы под SMS/OTP; сейчас логин без верификации (тема 5), в `config`
  этих полей нет.

Вывод для разработчика: если добавляешь новую интеграцию, недостаточно вписать
переменную в `.env` — её нужно **явно завести в `config`**, иначе код её не
увидит.

### Взаимосвязи с другими модулями

`config` — лист графа зависимостей: он ни от чего в проекте не зависит (только от
`dotenv`), но от него зависят почти все. Потребители:

```
                      src/config/index.ts
                              │
   ┌──────────┬──────────┬────┴─────┬───────────┬──────────┐
   ▼          ▼          ▼          ▼           ▼          ▼
 index.ts  middleware  prisma/    redis/     modules/    modules/
 (port)    /auth       client     client     calls       notifications
           (jwt.*)    (db.url)   (redis.url) (turn.*)    (apns.*)
```

- **`src/index.ts`** — `config.port` для `listen` (тема 1).
- **`src/middleware/auth.ts`** и `src/socket/index.ts` — `config.jwt.secret`,
  `config.jwt.accessTtl` для выпуска и проверки токенов (тема 5).
- **`src/prisma/client.ts`** — `config.database.url` (тема 3).
- **`src/redis/client.ts`** — `config.redis.url` (тема 4).
- **`modules/calls`** — `config.turn.*` для WebRTC-креденшелов (тема 8).
- **`modules/notifications`** — `config.apns.*` для push (тема 10).

### Как использовать / расширять

- **Прочитать настройку:** `import { config } from '../config'` и обращаться к
  полю (`config.jwt.secret`). Не читать `process.env` напрямую в модулях.
- **Добавить новую настройку:**
  1. добавить переменную в `.env.example` (документирующий шаблон);
  2. завести поле в `config` с дефолтом и, при необходимости, приведением типа
     (`Number(...)` / булев флаг);
  3. читать её через `config` в коде.
- **Локальный запуск:** `cp .env.example .env`, заполнить как минимум
  `DATABASE_URL` (обязательно) и `JWT_SECRET`, затем `npm run dev`.
- **Прод:** обязательно переопределить `JWT_SECRET`, задать реальные
  `DATABASE_URL`/`REDIS_URL`; для пушей — заполнить блок `APNS_*` и выставить
  `NODE_ENV=production` (переключает `apns.production` на боевой шлюз).
