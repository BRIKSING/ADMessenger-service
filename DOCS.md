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
| 3 | База данных и Prisma | `prisma/schema.prisma`, `prisma/migrations/`, `src/prisma/client.ts` | ✅ |
| 4 | Redis-клиент | `src/redis/client.ts` | ✅ |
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

---

## 3. База данных и Prisma

**Файлы:** `prisma/schema.prisma`, `prisma/migrations/`, `src/prisma/client.ts`

### Что это за модуль

Слой хранения данных всего бекенда. В качестве СУБД используется **PostgreSQL**,
а доступ к ней организован через **Prisma ORM**. Модуль отвечает за три вещи:

- **описание схемы** данных (`prisma/schema.prisma`) — таблицы, связи, индексы,
  enum-типы;
- **историю миграций** (`prisma/migrations/`) — версионированные SQL-скрипты,
  приводящие реальную БД к состоянию схемы;
- **единый клиент** (`src/prisma/client.ts`) — один экземпляр `PrismaClient` на
  весь процесс, через который доменные модули читают и пишут данные.

Прямых SQL-запросов в коде нет — весь доступ идёт через типобезопасный
Prisma-клиент (`prisma.user.findUnique(...)`, `prisma.message.create(...)` и т. п.).

### Схема данных (`prisma/schema.prisma`)

Генератор — `prisma-client-js`, источник данных — `postgresql` с URL из
переменной окружения `DATABASE_URL` (`url = env("DATABASE_URL")`).

**Enum-типы:**

| Enum | Значения | Где используется |
|------|----------|------------------|
| `DevicePlatform` | `IOS`, `ANDROID` | `DeviceToken.platform` |
| `DeviceTokenType` | `APNS`, `APNS_VOIP`, `FCM` | `DeviceToken.type` (push, тема 10) |
| `ChatType` | `DIRECT`, `GROUP` | `Chat.type` (тема 7) |
| `MessageType` | `TEXT`, `SYSTEM` | `Message.type` (тема 7) |
| `CallType` | `VOICE`, `VIDEO` | `CallLog.type` (тема 8) |
| `CallStatus` | `ACCEPTED`, `DECLINED`, `MISSED` | `CallLog.status` (тема 8) |

**Модели (таблицы):**

| Модель | Первичный ключ | Назначение | Тема-потребитель |
|--------|----------------|------------|------------------|
| `User` | `id` (uuid) | Аккаунт пользователя (`phone` уникален, `username` опц. уникален) | 5, 6 |
| `Contact` | составной `(ownerId, contactId)` | Запись «X добавил Y в контакты» (направленная) | 6 |
| `Block` | составной `(blockerId, blockedId)` | Запись блокировки (направленная) | 6 |
| `DeviceToken` | `id` (uuid) | Push-токен устройства (`token` уникален) | 10 |
| `Chat` | `id` (uuid) | Чат: личный (`DIRECT`) или групповой (`GROUP`) | 7 |
| `ChatMember` | составной `(chatId, userId)` | Участие пользователя в чате + `lastReadAt` | 7 |
| `Message` | `id` (uuid) | Сообщение (мягкое удаление через `deletedAt`, правки через `editedAt`) | 7 |
| `MessageRead` | составной `(messageId, userId)` | Отметка «пользователь прочитал сообщение» (галочки прочтения) | 7 |
| `CallLog` | `id` (uuid) | Журнал звонка (кто, кому, тип, статус, тайминги) | 8 |

**Ключевые моменты моделирования:**

- **UUID-идентификаторы.** Основные сущности используют `@default(uuid())` —
  идентификаторы генерируются на стороне приложения/Prisma, а не автоинкрементом.
- **Составные ключи для связей «многие-ко-многим».** `Contact`, `Block`,
  `ChatMember`, `MessageRead` — это join-таблицы с составным `@@id`, что заодно
  гарантирует уникальность пары и отсутствие дублей.
- **Направленность контактов и блокировок.** `Contact` и `Block` хранят пару
  «владелец → цель»; обратная связь описана вторым `@relation` на `User`
  (`contacts`/`contactOf`, `blockedUsers`/`blockedBy`). Двусторонность (если
  нужна) реализуется на уровне логики, а не схемы.
- **Именованные отношения.** Там, где две связи ведут к одной модели, Prisma
  требует имя отношения: `CallLog` ↔ `User` — `"Initiator"`/`"Target"`;
  `Message` ↔ `Message` (ответы) — `"ReplyTo"` (самоссылка `replyTo`/`replies`).
- **Мягкое удаление и правки сообщений.** `Message.deletedAt` и `Message.editedAt`
  — nullable-поля; удаление не стирает строку, а проставляет метку (см. тему 7,
  DELETE с `forAll`). `content` тоже nullable (после «удаления для всех»).
- **Индекс под ленту сообщений.** `Message` имеет
  `@@index([chatId, createdAt(sort: Desc)])` — это опорный индекс для
  cursor-based выборки истории чата (свежие сверху). Без него пагинация по
  большому чату деградирует в full scan.
- **Прочтения.** `MessageRead` фиксирует факт прочтения по паре
  (сообщение, пользователь); `ChatMember.lastReadAt` хранит «докуда дочитал» на
  уровне чата — эти два механизма дополняют друг друга (точечные галочки против
  быстрого подсчёта непрочитанного).

### Миграции (`prisma/migrations/`)

- Каталог содержит версионированные миграции; на текущий момент одна —
  `20260502100834_init/migration.sql` (полное создание всех enum'ов и таблиц,
  ~174 строки чистого SQL).
- `migration_lock.toml` фиксирует провайдер (`postgresql`) и **должен**
  находиться под контролем версий — не редактируйте его вручную.
- Миграции применяются командами (см. `package.json`):
  - `npm run prisma:migrate` → `prisma migrate dev` — в разработке: создаёт новую
    миграцию из изменений схемы и применяет её к локальной БД;
  - `npm run prisma:deploy` → `prisma migrate deploy` — в проде/CI: применяет
    уже существующие миграции без генерации новых;
  - `npm run prisma:generate` → `prisma generate` — перегенерация типизированного
    клиента после правок схемы (типы `@prisma/client` обновляются).

### Клиент (`src/prisma/client.ts`)

Модуль экспортирует **singleton** `PrismaClient` (`export default prisma`) —
единственный экземпляр на процесс. Это важно: создание нового `PrismaClient` на
каждый запрос быстро исчерпало бы пул соединений PostgreSQL.

Особенность реализации — URL подключения переопределяется в рантайме:

```ts
url: `${process.env.DATABASE_URL}${DATABASE_URL includes '?' ? '&' : '?'}connection_limit=20&pool_timeout=10`
```

К строке из `DATABASE_URL` дописываются параметры пула Prisma:

- `connection_limit=20` — максимум 20 соединений в пуле на процесс;
- `pool_timeout=10` — до 10 секунд ожидания свободного соединения, прежде чем
  запрос упадёт с ошибкой таймаута.

Тернарник с проверкой `?` аккуратно выбирает разделитель (`?` или `&`), чтобы не
сломать URL, в котором уже есть query-параметры.

> **Связь с темой 2 (Конфигурация).** Клиент читает `process.env.DATABASE_URL`
> **напрямую**, а не через объект `config`. Поле `config.database.url` существует,
> но здесь не используется — держите `DATABASE_URL` в окружении согласованным
> (Prisma-схема тоже читает именно эту переменную).

### Взаимосвязи с другими модулями

`src/prisma/client.ts` — низкоуровневая зависимость почти всего доменного слоя.
Импортёры (`import prisma from '../../prisma/client'`):

```
                         src/prisma/client.ts  ◄── DATABASE_URL (env)
                                  │  (единый PrismaClient)
   ┌───────────┬───────────┬──────┴──────┬───────────┬──────────────┐
   ▼           ▼           ▼             ▼           ▼              ▼
 modules/    modules/    modules/     modules/    modules/       modules/
 auth        users       chats        calls       presence       notifications
 (User)      (Contact,   (Chat,       (CallLog)   (User.lastSeen)(DeviceToken)
             Block)      Message,…)
```

- `modules/auth` — тема 5 (`User`: логин/создание по номеру телефона).
- `modules/users` — тема 6 (`User`, `Contact`, `Block`).
- `modules/chats` — тема 7 (`Chat`, `ChatMember`, `Message`, `MessageRead`).
- `modules/calls` — тема 8 (`CallLog`).
- `modules/presence` — тема 9 (обновление `User.lastSeen`).
- `modules/notifications` — тема 10 (`DeviceToken`).

Сам модуль зависит только от `@prisma/client` и переменной окружения
`DATABASE_URL`; от других частей приложения — нет.

### Как использовать / расширять

- **Запрос из кода:** импортируйте singleton и вызывайте типобезопасные методы:
  `import prisma from '../../prisma/client'; const u = await prisma.user.findUnique({ where: { phone } });`.
  Не создавайте новый `new PrismaClient()` в модулях — используйте общий.
- **Изменить схему:** отредактируйте `schema.prisma` → `npm run prisma:migrate`
  (создаст и применит миграцию) → `npm run prisma:generate` (обновит типы). В
  проде выкатывайте через `npm run prisma:deploy`.
- **Новая связь к `User`:** при второй связи к той же модели обязательно задайте
  уникальное имя `@relation("…")` с обеих сторон, иначе Prisma не сгенерирует
  клиент.
- **Оптимизация выборок:** для новых «лент» (частая сортировка по времени внутри
  сущности) добавляйте составной `@@index`, как у `Message`.
- **Пул соединений:** тюнится через `connection_limit` / `pool_timeout` в
  `src/prisma/client.ts`; согласуйте `connection_limit` с числом инстансов и
  лимитом соединений самого PostgreSQL, чтобы не упереться в `max_connections`.
- **Локальная БД:** поднимается контейнером `postgres:16` из `docker-compose`
  (`npm run docker:up`); строка подключения — в `.env` (`DATABASE_URL`).

---

## 4. Redis-клиент

**Файлы:** `src/redis/client.ts`

### Что это за модуль

Тонкий модуль-обёртка, поднимающий **единый клиент Redis** на весь процесс.
Redis используется как быстрое **in-memory хранилище эфемерного состояния** —
прежде всего онлайн-статусов пользователей (presence). В отличие от PostgreSQL
(долговременное хранилище, тема 3), Redis держит данные с коротким временем
жизни (TTL) и рассчитан на высокочастотные операции чтения/записи по ключу.

Клиент построен на библиотеке **`ioredis`** (`^5.3.2`) и экспортируется как
singleton — по той же причине, что и Prisma-клиент: один пул соединений на
процесс, а не новое подключение на каждый запрос.

> **Историческая заметка.** В `CLAUDE.md` Redis помечен как «not yet used in
> code» — это устарело: с появлением модуля `presence` (тема 9) клиент реально
> задействован (см. «Кто использует»).

### Как устроено (`src/redis/client.ts`)

```ts
import Redis from 'ioredis';
import { config } from '../config';
import * as logger from '../logger';

const redis = new Redis(config.redis.url, {
  lazyConnect: true,
  maxRetriesPerRequest: 3,
});

redis.on('error', (err) => logger.error('[Redis] connection error:', err));

export default redis;
```

Ключевые решения:

- **Адрес подключения — из конфига.** `config.redis.url` (переменная `REDIS_URL`,
  дефолт `redis://localhost:6379`, см. тему 2). Прямого чтения `process.env`
  здесь нет — единый источник правды соблюдён.
- **`lazyConnect: true` — ленивое подключение.** Соединение с Redis **не**
  устанавливается в момент импорта модуля; оно открывается автоматически при
  **первой команде** (`set`/`del`/`exists` и т. п.). Благодаря этому запуск
  приложения не блокируется и не падает, если Redis временно недоступен: сокет-
  и REST-слой поднимаются, а presence начнёт работать, как только Redis появится.
- **`maxRetriesPerRequest: 3` — ограничение ретраев.** Каждая команда
  повторяется не более трёх раз при проблемах с соединением, после чего
  промис отклоняется с ошибкой. Это защищает вызывающий код от бесконечного
  «зависания» запроса при недоступном Redis.
- **Обработчик `error`.** `ioredis` эмитит событие `error` на клиенте; без
  подписчика Node мог бы уронить процесс необработанным исключением. Здесь
  ошибка логируется через `src/logger` с префиксом `[Redis]` — процесс
  продолжает работать, ошибки соединения не фатальны.
- **`export default redis`.** Наружу отдаётся готовый экземпляр — импортеры
  просто вызывают на нём команды `ioredis`.

### Кто использует

На данный момент единственный потребитель — сервис presence:

| Импортёр | Что делает с Redis |
|----------|--------------------|
| `src/modules/presence/presence.service.ts` (тема 9) | ключи `presence:<userId>` со значением `'1'` и TTL `60 с`: `set … EX 60` при выходе в онлайн, `del` при офлайне, `exists` для проверки статуса |

Паттерн presence опирается ровно на те свойства, которые даёт Redis: атомарные
операции по ключу и **TTL как страховку** — если сервер упадёт без корректного
`disconnect`, «залипший» онлайн-ключ сам протухнет через 60 секунд, и статус не
останется вечно-онлайн.

### Взаимосвязи с другими модулями

```
             config.redis.url (REDIS_URL)          src/logger
                      │                                 ▲
                      ▼                                 │ error-логи
              src/redis/client.ts  ── singleton (ioredis) ──┐
                      │                                      │
                      ▼                                      │
        src/modules/presence/presence.service.ts  ──────────┘
        (ключи presence:<userId>, TTL 60с)
                      │
                      ▼
             src/socket/index.ts (учёт онлайн/офлайн, тема 1 и 9)
```

- **Зависит от:** `src/config` (тема 2 — строка подключения) и `src/logger`
  (тема 1 — логирование ошибок соединения). Больше ни от чего.
- **От него зависит:** `src/modules/presence` (тема 9), а через presence —
  сокет-слой `src/socket/index.ts`, который обновляет онлайн-статусы при
  connect/disconnect.
- **Инфраструктура:** контейнер `redis:7-alpine` из `docker-compose.yml`
  поднимает локальный Redis; в проде адрес задаётся через `REDIS_URL`.

### Как использовать / расширять

- **Обратиться к Redis из кода:** импортируйте singleton и вызывайте команды
  `ioredis` напрямую —
  `import redis from '../../redis/client'; await redis.set('key', 'val', 'EX', 60);`.
  Не создавайте `new Redis(...)` в модулях, используйте общий экземпляр.
- **Новые сценарии кэша.** Redis хорошо подходит для эфемерных данных с TTL:
  кэш профилей/контактов, счётчики, rate-limiting, идемпотентность пушей. Всегда
  задавайте TTL там, где данные не должны жить вечно, и выбирайте осмысленные
  пространства имён ключей (`<домен>:<id>`), как это сделано для `presence:`.
- **Устойчивость к сбоям.** Из-за `lazyConnect` и `maxRetriesPerRequest` команды
  могут отклоняться, если Redis недоступен. Для некритичных путей (например,
  presence — «мягкая» функциональность) оборачивайте вызовы в `try/catch`, чтобы
  недоступность Redis не ломала основной пользовательский сценарий.
- **Продакшн-чек-лист:** задайте боевой `REDIS_URL` (с паролем/TLS при
  необходимости), согласуйте пул соединений с числом инстансов сервиса и следите
  за логами `[Redis] connection error` как за сигналом проблем с брокером.
- **Pub/Sub на будущее.** Для горизонтального масштабирования (несколько
  инстансов сокет-сервера) `ioredis` умеет pub/sub — тот же клиент можно
  использовать как основу для Socket.IO Redis-адаптера, чтобы события доставлялись
  между инстансами. Сейчас этого нет: presence-состояние в Redis общее, но
  Socket.IO-события рассылаются в пределах одного процесса.
