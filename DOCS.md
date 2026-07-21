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

Единая точка чтения настроек рантайма. Весь бекенд получает параметры **только**
отсюда — прямых обращений к `process.env` в доменном коде быть не должно.
Модуль экспортирует один объект `config`, собранный из переменных окружения с
подстановкой значений по умолчанию, поэтому приложение запускается «из коробки»
даже без `.env` (с dev-дефолтами).

### Как устроено (`src/config/index.ts`)

```ts
import 'dotenv/config';        // (1) грузим .env ещё до чтения process.env
export const config = { … };   // (2) плоский объект с секциями
```

1. `import 'dotenv/config'` стоит **первой строкой**: побочный импорт заполняет
   `process.env` значениями из `.env` до того, как ниже вычислятся поля `config`.
   Тот же импорт есть и в `src/index.ts` — dotenv идемпотентен, повторный вызов
   безвреден, но именно импорт внутри `config` гарантирует корректность при любом
   порядке загрузки модулей.
2. Каждое поле — это `process.env.X` с **фолбэком** через `||`. Числовые значения
   оборачиваются в `Number(...)`, булевы выводятся из `NODE_ENV`.

Секции объекта и их назначение:

| Секция | Поле | Переменная окружения | Дефолт | Кто читает |
|--------|------|----------------------|--------|-----------|
| — | `port` | `PORT` | `3000` | `src/index.ts` (порт HTTP-сервера) |
| `jwt` | `secret` | `JWT_SECRET` | `dev-secret-change-in-production` | `middleware/auth` (подпись/проверка), `socket/index` (handshake) |
| `jwt` | `accessTtl` | `JWT_ACCESS_TTL` | `15m` | `middleware/auth` (TTL access-токена) |
| `jwt` | `refreshTtl` | `JWT_REFRESH_TTL` | `30d` | зарезервировано (refresh-токенов ещё нет) |
| `database` | `url` | `DATABASE_URL` | `''` | см. примечание ниже |
| `redis` | `url` | `REDIS_URL` | `redis://localhost:6379` | `src/redis/client` |
| `apns` | `keyPath` / `keyId` / `teamId` / `bundleId` | `APNS_KEY_PATH` / `APNS_KEY_ID` / `APNS_TEAM_ID` / `APNS_BUNDLE_ID` | `''` | `modules/notifications` (push через APNs) |
| `apns` | `production` | выводится из `NODE_ENV === 'production'` | `false` | `modules/notifications` (выбор prod/sandbox APNs) |
| `turn` | `server` / `secret` / `ttl` | `TURN_SERVER` / `TURN_SECRET` / `TURN_TTL` | `''` / `''` / `3600` | `modules/calls` (выдача TURN-креденшелов клиенту) |

> **Примечание про `database.url`.** Поле есть в `config`, но доменный код его
> напрямую не использует: Prisma читает `DATABASE_URL` из окружения
> самостоятельно (через `datasource db { url = env("DATABASE_URL") }` в
> `schema.prisma`). Держите обе переменные согласованными — они указывают на одну
> и ту же БД.

### `.env.example`

Это шаблон окружения: скопируйте его в `.env` (`cp .env.example .env`) и
подставьте реальные значения перед локальным запуском. Важно понимать, что
`.env.example` **шире**, чем объект `config` — часть переменных потребляется не
TypeScript-кодом, а инфраструктурой:

| Группа переменных | Кто реально читает | Статус в коде бекенда |
|-------------------|--------------------|-----------------------|
| `PORT`, `JWT_*`, `REDIS_URL`, `DATABASE_URL`, `TURN_*`, `APNS_*`, `NODE_ENV` | `config` / Prisma | используются |
| `POSTGRES_USER/PASSWORD/DB`, `MINIO_ROOT_USER/PASSWORD` | `docker-compose.yml` (init контейнеров) | инфраструктура, не через `config` |
| `S3_ENDPOINT`, `S3_BUCKET`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` | — | заготовка под медиа (модуль `media` — заглушка, тема 11) |
| `SMS_PROVIDER`, `TWILIO_*` | — | заготовка под SMS/OTP (пока логин без верификации) |

То есть наличие переменной в `.env.example` ещё не значит, что она подключена в
коде: S3/MinIO и SMS/Twilio присутствуют «на вырост».

### Взаимосвязи с другими модулями

`config` — низкоуровневая зависимость: он **ни от чего не зависит** (кроме
dotenv) и импортируется многими модулями. Актуальные потребители:

```
                         src/config/index.ts
                                  │
      ┌───────────┬───────────────┼───────────────┬───────────────┐
      ▼           ▼               ▼               ▼               ▼
 src/index.ts  middleware/    src/redis/     modules/calls   modules/
 (port)        auth (jwt)     client (redis) (turn)          notifications
                  ▲                                          (apns)
                  │
            socket/index.ts (jwt.secret на handshake)
```

- `src/index.ts` — тема 1 (порт HTTP-сервера).
- `src/middleware/auth` и `src/socket/index` — тема 5 (общий `jwt.secret` для
  REST и Socket.IO; секрет должен совпадать, иначе токены REST не пройдут по WS).
- `src/redis/client` — тема 4 (строка подключения Redis).
- `src/modules/calls` — тема 8 (генерация временных TURN-креденшелов из
  `turn.secret` + `turn.ttl`).
- `src/modules/notifications` — тема 10 (инициализация APNs-провайдера).

### Как использовать / расширять

- **Добавить новый параметр:** объявите поле в `config` с фолбэком
  (`process.env.NEW_VAR || '<default>'`), добавьте переменную в `.env.example`,
  импортируйте `config` в нужном модуле. Не читайте `process.env` напрямую в
  доменном коде — так конфиг остаётся единственным источником правды.
- **Числа и булевы:** приводите тип на месте (`Number(process.env.X) || N`);
  `process.env` всегда строковый, забытое приведение — частый источник багов.
- **Продакшн-чек-лист:** обязательно переопределите `JWT_SECRET` (дефолт
  небезопасен), задайте реальные `DATABASE_URL`, `REDIS_URL`, `TURN_*`, `APNS_*`
  и выставьте `NODE_ENV=production` (влияет на выбор боевого APNs-окружения).
- **Секреты не коммитим:** в репозитории лежит только `.env.example`; сам `.env`
  должен быть в `.gitignore`.
