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

Единая точка чтения настроек рантайма. Весь бекенд **не обращается к
`process.env` напрямую** (за парой исключений, см. ниже), а импортирует готовый
объект `config` из `src/config/index.ts`. Модуль решает три задачи:

1. читает переменные окружения;
2. приводит их к нужным типам (`Number(...)` для портов и TTL);
3. подставляет значения по умолчанию, чтобы сервис поднимался «из коробки» в
   dev-режиме без заполненного `.env`.

Первой строкой выполняется `import 'dotenv/config'` — это загружает `.env` в
`process.env` до того, как модуль прочитает переменные. Тот же импорт есть и в
`src/index.ts`; двойная загрузка безопасна (`dotenv` не перезатирает уже
выставленные значения), но именно импорт **внутри `config`** гарантирует, что
даже при прямом импорте конфига из тестов/скриптов переменные уже подхвачены.

### Структура объекта `config`

`config` — обычный экспортируемый объект-синглтон (не класс, не функция). Секции:

| Секция | Поле | Переменная окружения | Значение по умолчанию | Где используется |
|--------|------|----------------------|-----------------------|------------------|
| —              | `port`         | `PORT`              | `3000`                              | `src/index.ts` — порт HTTP/сокет-сервера |
| `jwt`          | `secret`       | `JWT_SECRET`        | `dev-secret-change-in-production`   | `middleware/auth.ts`, `socket/index.ts` — подпись/проверка JWT |
| `jwt`          | `accessTtl`    | `JWT_ACCESS_TTL`    | `15m`                               | `middleware/auth.ts` — TTL access-токена |
| `jwt`          | `refreshTtl`   | `JWT_REFRESH_TTL`   | `30d`                               | зарезервировано (refresh-токенов пока нет) |
| `database`     | `url`          | `DATABASE_URL`      | `''`                                | зарезервировано (Prisma читает env напрямую, см. ниже) |
| `redis`        | `url`          | `REDIS_URL`         | `redis://localhost:6379`            | `src/redis/client.ts` |
| `apns`         | `keyPath`      | `APNS_KEY_PATH`     | `''`                                | `modules/notifications/notifications.service.ts` |
| `apns`         | `keyId`        | `APNS_KEY_ID`       | `''`                                | там же |
| `apns`         | `teamId`       | `APNS_TEAM_ID`      | `''`                                | там же |
| `apns`         | `bundleId`     | `APNS_BUNDLE_ID`    | `''`                                | там же — `note.topic` пуша (и `.voip` для звонков) |
| `apns`         | `production`   | `NODE_ENV`          | `NODE_ENV === 'production'`         | выбор prod/sandbox шлюза APNs |
| `turn`         | `server`       | `TURN_SERVER`       | `''`                                | `modules/calls/calls.routes.ts` — выдача ICE-серверов |
| `turn`         | `secret`       | `TURN_SECRET`       | `''`                                | там же — HMAC-логин/пароль coturn |
| `turn`         | `ttl`          | `TURN_TTL`          | `3600`                              | там же — время жизни TURN-креденшелов |

### Важные нюансы

- **`jwt.secret` — общий на два транспорта.** Один и тот же секрет проверяет
  токены и в REST-мидлвари `requireAuth` (`middleware/auth.ts`), и в
  handshake-хендлере Socket.IO (`socket/index.ts`). Менять его нужно
  синхронно — иначе разойдётся авторизация REST и real-time. Дефолт
  `dev-secret-change-in-production` **обязателен к замене** в проде.
- **`database.url` в конфиге фактически не используется.** Prisma берёт строку
  подключения из `env("DATABASE_URL")` (в `prisma/schema.prisma`), а
  `src/prisma/client.ts` сам читает `process.env.DATABASE_URL`, дополняя её
  параметрами пула (`connection_limit=20&pool_timeout=10`). Поле `config.database.url`
  оставлено как единая «витрина» настроек, но менять поведение БД через него
  нельзя — правьте `DATABASE_URL`.
- **`jwt.refreshTtl` зарезервировано.** Refresh-токенов в текущей реализации нет
  (см. тему 5), значение читается, но нигде не применяется.
- **`apns.production` завязан на `NODE_ENV`.** Отдельного флага нет: при
  `NODE_ENV=production` пуши уходят через боевой шлюз APNs, иначе — через
  sandbox. Это единственное место, где `NODE_ENV` влияет на логику бекенда.

### Соотношение с `.env.example`

`.env.example` — шаблон переменных (скопируйте в `.env` перед локальным
запуском). Он **шире**, чем объект `config`: часть переменных читается не
бекенд-кодом, а инфраструктурой `docker-compose` или заготовлена под ещё не
реализованные модули.

| Переменные | Кто читает | Статус |
|-----------|------------|--------|
| `PORT`, `DATABASE_URL`, `REDIS_URL`, `JWT_*`, `APNS_*`, `TURN_SERVER`, `TURN_SECRET` | код бекенда через `config` (и Prisma для `DATABASE_URL`) | используется |
| `NODE_ENV` | `config.apns.production` | используется |
| `POSTGRES_USER/PASSWORD/DB` | контейнер `postgres` в `docker-compose` | инфраструктура |
| `MINIO_ROOT_USER/PASSWORD`, `S3_ENDPOINT/BUCKET/ACCESS_KEY/SECRET_KEY` | контейнер `minio`; S3-код в бекенде пока не подключён (модуль `media` — заглушка, тема 11) | заготовка |
| `SMS_PROVIDER`, `TWILIO_ACCOUNT_SID/AUTH_TOKEN/FROM` | будущая SMS/OTP-верификация (сейчас логин без OTP, тема 5) | заготовка |
| `TURN_TTL` | `config.turn.ttl` (в `.env.example` отсутствует — берётся дефолт `3600`) | используется, дефолт |

Отсюда следует правило: **не всякая переменная из `.env.example` доступна через
`config`.** Если бекенду нужна новая настройка — её мало добавить в `.env`,
нужно ещё завести поле в `src/config/index.ts`.

### Взаимосвязи с другими модулями

```
                   ┌─────────────────────┐
   .env  ──dotenv──▶│  src/config/index.ts │  (singleton `config`)
                   └──────────┬──────────┘
        ┌───────────┬─────────┼──────────┬─────────────┐
        ▼           ▼         ▼          ▼             ▼
   index.ts   middleware/  redis/    modules/calls  modules/
   (port)     auth +       client    routes         notifications
              socket/index (redis)   (turn)         (apns)
              (jwt.secret)
```

`config` — лист графа зависимостей: он ни от чего доменного не зависит (только
от `dotenv`), а импортируется почти всеми модулями. Практически это значит, что
менять конфиг безопасно для порядка загрузки — циклических импортов не создаёт.

### Как использовать / расширять

- **Прочитать настройку:** `import { config } from '../config';` и обращаться к
  полю (`config.jwt.secret`, `config.turn.ttl`, …). Не тянуть `process.env`
  напрямую в доменном коде.
- **Добавить новую настройку:**
  1. добавить строку в `.env.example` (и в свой `.env`);
  2. добавить поле в соответствующую секцию `src/config/index.ts` с приведением
     типа и разумным дефолтом;
  3. импортировать `config` там, где значение нужно.
- **Локальный старт:** `cp .env.example .env`, заполнить секреты (как минимум
  `JWT_SECRET`, `DATABASE_URL`), затем `npm run dev`. Полный стек с уже
  прописанными в `docker-compose` значениями — `docker-compose up`.
- **Прод-чеклист:** заменить `JWT_SECRET`, задать реальные `DATABASE_URL`/
  `REDIS_URL`, выставить `NODE_ENV=production` (влияет на шлюз APNs), заполнить
  `APNS_*` и `TURN_*`, если используются пуши и звонки.
