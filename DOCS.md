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

Единая точка чтения runtime-настроек. Весь бекенд берёт параметры **только**
отсюда — код не обращается к `process.env` напрямую (за одним исключением:
`NODE_ENV` читается внутри самого конфига). Такой подход даёт три вещи: типовую
структуру настроек, значения по умолчанию для локальной разработки и одно место,
куда смотреть, чтобы понять «что вообще настраивается».

Модуль экспортирует один замороженный по смыслу объект `config` (собирается один
раз при импорте). Первая строка файла — `import 'dotenv/config'`, поэтому даже
если кто-то импортирует `config` раньше, чем точка входа успела подтянуть `.env`,
переменные окружения всё равно будут загружены.

### Структура `config`

| Ключ | Переменные окружения | Значение по умолчанию | Назначение |
|------|----------------------|-----------------------|------------|
| `port` | `PORT` | `3000` | Порт HTTP + Socket.IO сервера |
| `jwt.secret` | `JWT_SECRET` | `dev-secret-change-in-production` | Секрет подписи/проверки JWT |
| `jwt.accessTtl` | `JWT_ACCESS_TTL` | `15m` | TTL access-токена |
| `jwt.refreshTtl` | `JWT_REFRESH_TTL` | `30d` | TTL refresh-токена (refresh пока не реализован) |
| `database.url` | `DATABASE_URL` | `''` | Строка подключения PostgreSQL (для Prisma) |
| `redis.url` | `REDIS_URL` | `redis://localhost:6379` | Строка подключения Redis |
| `apns.keyPath` | `APNS_KEY_PATH` | `''` | Путь к `.p8`-ключу APNs |
| `apns.keyId` | `APNS_KEY_ID` | `''` | Key ID ключа APNs |
| `apns.teamId` | `APNS_TEAM_ID` | `''` | Team ID Apple-аккаунта |
| `apns.bundleId` | `APNS_BUNDLE_ID` | `''` | Bundle ID приложения (topic пуша) |
| `apns.production` | `NODE_ENV` | `false` | `true`, если `NODE_ENV === 'production'` → прод-шлюз APNs |
| `turn.server` | `TURN_SERVER` | `''` | Адрес TURN-сервера (WebRTC NAT traversal) |
| `turn.secret` | `TURN_SECRET` | `''` | Общий секрет для генерации TURN-креденшелов |
| `turn.ttl` | `TURN_TTL` | `3600` | Время жизни TURN-креденшела, сек |

Числовые поля (`port`, `turn.ttl`) прогоняются через `Number(...) || <default>`:
пустая или нечисловая переменная окружения молча откатывается к дефолту.

### Что важно знать про значения по умолчанию

- **`jwt.secret`** имеет «рабочий» дефолт `dev-secret-change-in-production`. Это
  удобно для локального старта, но **в проде обязательно переопределять** —
  иначе токены подписываются публично известным секретом. Тот же секрет
  используется и REST-мидлварью, и хендшейком сокета (см. ниже).
- **`database.url`** по умолчанию **пустая строка** — без `DATABASE_URL` Prisma
  не подключится. Это осознанно: у БД нет разумного локального дефолта.
- **`apns.*`** и **`turn.*`** по умолчанию пустые — соответствующие фичи (пуши,
  TURN) просто не активируются, пока не заданы переменные.

### Взаимосвязи с другими модулями

`config` — лист графа зависимостей: он ни от чего внутри проекта не зависит (кроме
`dotenv`), а импортируется почти отовсюду. Кто и что именно берёт:

| Потребитель | Файл | Использует |
|-------------|------|-----------|
| Точка входа | `src/index.ts` | `config.port` |
| Хендшейк сокета | `src/socket/index.ts` | `config.jwt.secret` |
| Auth-мидлварь | `src/middleware/auth.ts` | `config.jwt.secret`, `config.jwt.accessTtl` |
| Redis-клиент | `src/redis/client.ts` | `config.redis.url` |
| Пуш-уведомления | `src/modules/notifications/notifications.service.ts` | весь `config.apns` |
| TURN-креденшелы | `src/modules/calls/calls.routes.ts` | `config.turn.{server,secret,ttl}` |

Важный инвариант: **JWT подписывается и проверяется одним и тем же
`config.jwt.secret`** в трёх местах — при выпуске токена (`signToken` в
`middleware/auth.ts`), при проверке REST-запроса (`requireAuth`) и при
Socket.IO-хендшейке (`src/socket/index.ts`). Меняя секрет, вы инвалидируете все
выданные токены разом.

### `.env.example` — шаблон окружения

`.env.example` — эталонный список переменных для копирования в `.env`
(`cp .env.example .env`). Он шире, чем то, что читает `config`, потому что
описывает **весь стек `docker-compose`**, а не только Node-процесс:

- **Читаются кодом:** `PORT`, `DATABASE_URL`, `REDIS_URL`, `JWT_SECRET`,
  `JWT_ACCESS_TTL`, `JWT_REFRESH_TTL`, `TURN_SERVER`, `TURN_SECRET`, `APNS_*`,
  `NODE_ENV`.
- **Пока не читаются кодом** (заготовки под будущие модули / инфраструктуру):
  - `S3_*`, `MINIO_*` — MinIO/S3 для медиа (модуль `media` — заглушка);
  - `SMS_PROVIDER`, `TWILIO_*` — отправка OTP/SMS (в текущей авторизации SMS нет);
  - `POSTGRES_USER/PASSWORD/DB` — переменные контейнера Postgres в
    `docker-compose` (в саму строку `DATABASE_URL` их значения должны совпадать).

То есть наличие переменной в `.env.example` **не гарантирует**, что она уже
используется в коде — часть из них зарезервирована под нереализованные фичи.

### Как использовать / расширять

- **Добавить новый параметр:** дописать поле в объект `config`
  (`src/config/index.ts`) с чтением из `process.env.X` и разумным дефолтом, затем
  добавить переменную в `.env.example`. Импортировать в коде через
  `import { config } from '../config'` — **не** обращаться к `process.env`
  напрямую, чтобы не растаскивать конфигурацию по кодовой базе.
- **Локальный запуск:** `cp .env.example .env`, при необходимости поправить
  значения, затем `npm run dev`. Для полного стека — `docker-compose up`
  (compose сам прокидывает переменные из `.env` в контейнеры).
- **Прод-чеклист:** обязательно задать `JWT_SECRET`, `DATABASE_URL`, `REDIS_URL`;
  для пушей — заполнить `APNS_*`; для звонков за NAT — `TURN_SERVER`/`TURN_SECRET`
  и выставить `NODE_ENV=production` (переключает APNs на прод-шлюз).
