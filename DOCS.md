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

Единая точка чтения настроек всего бекенда. Модуль экспортирует **один
константный объект** `config`, собранный из переменных окружения. Весь остальной
код обращается к настройкам только через него — «сырой» `process.env` в доменных
модулях не используется. Это даёт три вещи: одно место для дефолтов, типобезопасный
доступ (TypeScript выводит форму объекта) и предсказуемое приведение типов
(`Number(...)` для числовых значений).

### Как это работает (`src/config/index.ts`)

Первая строка файла — `import 'dotenv/config'`. Это сайд-эффект-импорт: при
загрузке модуля `dotenv` читает файл `.env` из корня проекта и заполняет
`process.env`. Поэтому `config` **обязан импортироваться после** того, как
окружение доступно; точка входа (`src/index.ts`) дополнительно делает
`import 'dotenv/config'` первой строкой, чтобы гарантировать порядок (см. тему 1).

Объект `config` разбит на секции:

| Ключ | Env-переменная | Дефолт | Приведение / примечание |
|------|----------------|--------|--------------------------|
| `port` | `PORT` | `3000` | `Number(...) || 3000` |
| `jwt.secret` | `JWT_SECRET` | `'dev-secret-change-in-production'` | **обязательно переопределить в проде** |
| `jwt.accessTtl` | `JWT_ACCESS_TTL` | `'15m'` | строка формата `zeit/ms` |
| `jwt.refreshTtl` | `JWT_REFRESH_TTL` | `'30d'` | зарезервировано — refresh-токенов в коде пока нет |
| `database.url` | `DATABASE_URL` | `''` | пустая строка → Prisma упадёт при старте, значение обязательно |
| `redis.url` | `REDIS_URL` | `'redis://localhost:6379'` | |
| `apns.keyPath` | `APNS_KEY_PATH` | `''` | путь к `.p8`-ключу |
| `apns.keyId` | `APNS_KEY_ID` | `''` | |
| `apns.teamId` | `APNS_TEAM_ID` | `''` | |
| `apns.bundleId` | `APNS_BUNDLE_ID` | `''` | topic для push; для VoIP-пушей добавляется суффикс `.voip` |
| `apns.production` | `NODE_ENV` | `false` | `true` только если `NODE_ENV === 'production'` |
| `turn.server` | `TURN_SERVER` | `''` | адрес TURN-сервера `host:port` |
| `turn.secret` | `TURN_SECRET` | `''` | общий секрет для генерации TURN-креденшелов |
| `turn.ttl` | `TURN_TTL` | `3600` | `Number(...) || 3600`, время жизни TURN-креденшела, сек |

Важная особенность: почти все дефолты — «dev-friendly», то есть приложение
поднимется и с пустым `.env`, но с небезопасными значениями (`jwt.secret`,
пустые APNs/TURN). Для боевого окружения обязательны как минимум `JWT_SECRET`
и `DATABASE_URL`.

### Кто и что читает из `config`

Прямые потребители в коде (по секциям объекта):

- `config.port` → `src/index.ts` — порт, который слушает общий HTTP-сервер.
- `config.jwt.secret` / `config.jwt.accessTtl` → `src/middleware/auth.ts`
  (подпись и проверка REST-токена) и `src/socket/index.ts` (проверка токена на
  handshake Socket.IO). **Секрет один и тот же** для REST и WebSocket — токен,
  выданный `POST /auth/login`, работает в обоих транспортах (тема 5).
- `config.database.url` → используется Prisma-клиентом через переменную
  окружения `DATABASE_URL` (тема 3).
- `config.redis.url` → `src/redis/client.ts` — строка подключения к Redis
  (тема 4).
- `config.apns.*` → `src/modules/notifications/notifications.service.ts` —
  инициализация APNs-провайдера и topic для обычных и VoIP-пушей (тема 10).
- `config.turn.*` → `src/modules/calls/calls.routes.ts` — выдача временных
  TURN-креденшелов клиенту для обхода NAT в WebRTC (тема 8).

### Взаимосвязи с другими модулями

```
                 ┌──────────────────────┐
   .env  ───────▶│  src/config/index.ts │◀── dotenv/config
                 │      export config   │
                 └───────────┬──────────┘
        ┌─────────────┬──────┼───────┬──────────────┬───────────────┐
        ▼             ▼      ▼        ▼              ▼               ▼
   index.ts    middleware/  socket/  redis/      notifications/   calls/
   (port)      auth (jwt)   index    client      service (apns)   routes (turn)
                            (jwt)    (redis.url)
```

`config` — лист графа зависимостей со стороны настроек: он ни от чего внутри
проекта не зависит (только от `dotenv` и `process.env`), но от него зависит
почти каждый модуль. Менять форму объекта нужно осторожно — сломается сразу
несколько потребителей.

### `.env.example` — шаблон окружения

`.env.example` — эталон для копирования: `cp .env.example .env` перед первым
запуском. Он шире, чем текущий `config`: помимо переменных из таблицы выше
содержит ключи для инфраструктуры и ещё не подключённых в код фич:

- `S3_ENDPOINT`, `S3_BUCKET`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`,
  `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD` — для MinIO (S3-совместимое хранилище
  медиа). Модуль `media` — заглушка (тема 11), в `config` эти ключи пока не
  читаются.
- `SMS_PROVIDER`, `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM` — для
  отправки SMS/OTP. В текущей реализации логина OTP нет (пользователь создаётся
  сразу), поэтому в `config` их тоже нет.
- `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` — используются
  `docker-compose` для инициализации контейнера Postgres, а не приложением
  напрямую (приложение ходит в БД по `DATABASE_URL`).

То есть наличие переменной в `.env.example` **не означает**, что она уже читается
кодом — часть ключей заготовлена под будущие модули. Источник истины о
фактически используемых настройках — объект `config`.

### Как использовать / расширять

- **Добавить новую настройку:** добавить поле в соответствующую секцию
  `config` с дефолтом (`process.env.NEW_VAR || '...'`, для чисел —
  `Number(process.env.NEW_VAR) || N`), продублировать переменную в
  `.env.example`, и читать её через `config.<section>.<field>`, а не из
  `process.env` напрямую.
- **Новая секция:** завести отдельный вложенный объект (как `jwt`/`apns`/`turn`),
  чтобы настройки одной подсистемы лежали вместе.
- **Локальный запуск:** `cp .env.example .env`, заполнить как минимум
  `DATABASE_URL` и `JWT_SECRET`, затем `npm run dev`. При запуске через
  `docker-compose up` значения приходят из секции `environment`/`.env` compose-файла.
- **Прод-чеклист:** переопределить `JWT_SECRET`, задать реальный `DATABASE_URL`,
  выставить `NODE_ENV=production` (включает `apns.production`), заполнить
  APNs- и TURN-секреты.
