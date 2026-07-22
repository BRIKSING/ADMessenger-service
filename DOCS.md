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
| 5 | Аутентификация | `src/middleware/auth.ts`, `src/modules/auth/` | ✅ |
| 6 | Пользователи и контакты | `src/modules/users/` | ✅ |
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

Единая точка подключения к **Redis** для всего бекенда. Модуль поднимает один
экземпляр клиента `ioredis` и экспортирует его как **singleton** — тот же приём,
что и у Prisma-клиента (тема 3): один пул соединений на процесс, а не новое
подключение на каждый вызов.

Сам файл крохотный (12 строк) и намеренно «глупый»: он **только создаёт
подключение и логирует ошибки**. Никакой доменной логики (ключи, TTL, формат
значений) здесь нет — она живёт в модулях-потребителях. На сегодня в коде Redis
используется ровно в одном месте — в сервисе presence (тема 9) для хранения
онлайн-статусов; всё остальное (кэш, rate-limit, pub/sub между инстансами) —
задел на будущее.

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

Разбор ключевых решений:

- **Адрес подключения — из конфига.** `config.redis.url` (тема 2), по умолчанию
  `redis://localhost:6379`, переопределяется переменной окружения `REDIS_URL`.
  Прямого обращения к `process.env` здесь нет — источник правды один.
- **`lazyConnect: true`.** Клиент **не открывает** TCP-соединение в момент
  импорта модуля. Подключение устанавливается лениво — при первой реальной
  команде (`redis.set`, `redis.exists` и т. п.). Благодаря этому приложение
  стартует даже если Redis временно недоступен: падать (если упадёт) оно будет
  только на первой операции, а не на этапе загрузки модулей.
- **`maxRetriesPerRequest: 3`.** Каждая команда повторяется максимум три раза при
  сетевых сбоях, после чего промис отклоняется с ошибкой. Это предохранитель от
  «вечно висящих» запросов, если Redis лёг.
- **Обработчик `error`.** Подписка на событие `error` обязательна: без слушателя
  `ioredis` (как и любой Node-`EventEmitter`) при ошибке соединения выбрасывает
  необработанное исключение и может уронить процесс. Здесь ошибки лишь пишутся в
  лог (`logger.error`, тема 1) с префиксом `[Redis]`, а переподключением
  занимается сам `ioredis` (встроенный авто-reconnect).

### Взаимосвязи с другими модулями

```
                         src/config (redis.url)  ◄── RENV: REDIS_URL
                                  │
                                  ▼
                        src/redis/client.ts  ──►  src/logger (ошибки)
                                  │  (единый ioredis-клиент)
                                  ▼
                     src/modules/presence/presence.service.ts
                        (ключи presence:<userId>, TTL 60с)
                                  ▲
                 ┌────────────────┼─────────────────┐
                 │                │                 │
        src/socket/index.ts  chats.socket.ts   calls.socket.ts
        (setOnline/          (isOnline —        (isOnline —
         setOffline на        доставка/пуш)      онлайн-звонок?)
         connect/disconnect)
```

Модуль **зависит** от:

- `src/config` — строка подключения `config.redis.url` (тема 2);
- `src/logger` — вывод ошибок соединения (тема 1).

Модуль **используется** (напрямую импортируется) только сервисом presence:

- `src/modules/presence/presence.service.ts` (тема 9) — единственный
  потребитель. Он инкапсулирует работу с Redis в три функции:
  - `setOnline(userId)` → `redis.set('presence:<userId>', '1', 'EX', 60)` —
    ставит флаг онлайна с TTL 60 секунд (страховка на случай падения сервера без
    корректного `disconnect`);
  - `setOffline(userId)` → `redis.del('presence:<userId>')` **плюс** запись
    `User.lastSeen` в БД (Prisma, тема 3);
  - `isOnline(userId)` → `redis.exists('presence:<userId>')`.

Через этот сервис Redis косвенно задействован в `src/socket/index.ts` (тема 1 —
переключение онлайн/офлайн на connect/disconnect), в `chats.socket.ts` (тема 7)
и `calls.socket.ts` (тема 8), где проверяется, онлайн ли адресат.

> **Важно про презенс из двух источников.** «Быстрый» онлайн-статус для
> multi-device живёт в in-memory `Map` внутри `src/socket/index.ts` (тема 1), а
> Redis-ключ `presence:*` — это разделяемое между инстансами состояние с TTL.
> При горизонтальном масштабировании (несколько инстансов бекенда) именно Redis
> становится общим источником правды о presence; in-memory `Map` знает только про
> сокеты своего процесса. Детально это разбирается в теме 9.

### Как использовать / расширять

- **Получить клиент:** импортируйте singleton и вызывайте команды `ioredis`
  напрямую: `import redis from '../../redis/client'; await redis.set(key, val);`.
  Не создавайте `new Redis(...)` в модулях — используйте общий экземпляр, иначе
  расплодите соединения.
- **Договоритесь о namespace ключей.** Действующее соглашение — префикс через
  двоеточие (`presence:<userId>`). Придерживайтесь того же формата
  (`<домен>:<id>`) для новых ключей, чтобы их было легко искать и чистить.
- **Всегда ставьте TTL там, где уместно.** Для эфемерного состояния (онлайн,
  краткоживущий кэш) используйте `EX`/`PX`, как в presence, — так ключи не
  «протухают» навечно при сбоях.
- **Задел на будущее.** Клиент готов и под другие сценарии, которые пока не
  реализованы: кэш выборок, rate-limit логина, а также **Socket.IO Redis
  adapter** для рассылки событий между несколькими инстансами (сейчас
  `createSocketServer` работает в одном процессе, тема 1). Всё это подключается
  поверх уже существующего singleton.
- **Локальный Redis:** поднимается контейнером `redis:7-alpine` из
  `docker-compose`; адрес — в `.env` (`REDIS_URL`). Если Redis не запущен,
  приложение стартует (из-за `lazyConnect`), но операции presence будут падать —
  смотрите лог по префиксу `[Redis]`.

---

## 5. Аутентификация

**Файлы:** `src/middleware/auth.ts`, `src/modules/auth/auth.routes.ts`

### Что это за модуль

Слой аутентификации бекенда. Отвечает за две вещи:

- **выдачу токенов** — по номеру телефона выпускается JWT (`POST /auth/login`);
- **проверку токенов** — на каждом защищённом REST-роуте и на handshake
  Socket.IO подпись JWT валидируется, а полезная нагрузка кладётся в `req.user` /
  `socket.user`.

Схема **stateless**: сервер не хранит сессий. Всё, что нужно для авторизации
запроса, содержится в самом токене (`userId`, `phone`) и проверяется общим
секретом `config.jwt.secret`. Refresh-токенов пока нет — выпускается только
короткоживущий access-токен (по умолчанию TTL `15m`, тема 2).

> **Важно (текущее состояние).** Логин **не верифицирует** владение номером:
> нет OTP/SMS-шага. Любой, кто передал валидный по формату номер `+7XXXXXXXXXX`,
> получает токен, а несуществующий пользователь при этом **создаётся на лету**.
> Это осознанное упрощение для разработки (см. комментарий «тестовая авторизация
> по телефону без OTP» в коде). Перед продом сюда встраивается SMS/OTP — заготовка
> под провайдера уже есть в `.env.example` (`SMS_PROVIDER`, `TWILIO_*`, тема 2).

### Мидлварь и хелперы (`src/middleware/auth.ts`)

Модуль экспортирует тип и две функции.

**`interface JwtPayload { userId: string; phone: string }`** — форма полезной
нагрузки токена. Через `declare global { namespace Express { interface Request {
user: JwtPayload } } }` тип `Request.user` расширяется глобально, поэтому в любом
роуте после `requireAuth` доступен типизированный `req.user` без приведения.

**`requireAuth(req, res, next)`** — Express-мидлварь защиты роутов:

1. Читает заголовок `Authorization`; если его нет или он не начинается с
   `Bearer ` — отвечает `401 { error: 'Unauthorized' }` и прерывает цепочку.
2. Отрезает префикс `Bearer ` (`header.slice(7)`) и проверяет токен через
   `jwt.verify(token, config.jwt.secret)`.
3. При успехе кладёт декодированный payload в `req.user` и вызывает `next()`.
4. При любой ошибке верификации (истёк срок, битая подпись) — `401
   { error: 'Invalid token' }`.

**`signAccessToken(payload): string`** — подписывает access-токен тем же
секретом с TTL из `config.jwt.accessTtl`. Единственный потребитель — роут
логина.

> Оба направления (подпись и проверка) используют **один и тот же**
> `config.jwt.secret`. Тот же секрет применяет и handshake Socket.IO
> (`src/socket/index.ts`, тема 1) — поэтому токен, выданный по REST, годится и
> для WS-подключения. Рассинхрон секрета между инстансами сразу ломает WS-вход.

### Роуты (`src/modules/auth/auth.routes.ts`)

Роутер монтируется в `src/index.ts` под префиксом `/auth` (тема 1). Входные
данные валидируются через **zod** (`safeParse` → `400` с
`error.flatten()` при невалидности).

**`POST /auth/login`** — вход/регистрация по номеру телефона (без OTP):

- Тело: `{ phone: "+7XXXXXXXXXX", displayName?: string }`. Схема `loginSchema`
  требует строгий формат номера (`/^\+7\d{10}$/`); `displayName` опционален
  (1–64 символа).
- Ищет пользователя по `phone` (`prisma.user.findUnique`). Если не найден —
  **создаёт** нового (`displayName` ← переданное имя или сам номер) и логирует
  `[auth] new user registered`. Если найден — логирует `[auth] login`.
- Выпускает токен `signAccessToken({ userId, phone })` и отвечает
  `{ accessToken, user: { id, phone, displayName } }`.

**`GET /auth/me`** — профиль текущего пользователя. Защищён `requireAuth`; берёт
`req.user.userId`, читает `prisma.user.findUnique` и возвращает запись `User`
целиком (`404 { error: 'User not found' }`, если пользователь удалён, но токен
ещё валиден).

### Взаимосвязи с другими модулями

```
        config.jwt (secret, accessTtl)      ◄── ENV: JWT_SECRET / JWT_ACCESS_TTL
                 │  (тема 2)
                 ▼
        src/middleware/auth.ts
        ├── signAccessToken ──► modules/auth/auth.routes (POST /auth/login)
        ├── requireAuth ──────► защищённые REST-роуты:
        │        /auth/me, /users/*, /chats/*, /calls/*  (темы 6–8)
        └── JwtPayload (тип) ─► src/socket/index.ts handshake (тема 1)
                                        │  проверка того же секрета
                                        ▼
                                 socket.user на всех сокет-обработчиках
```

Модуль **зависит** от:

- `src/config` — `jwt.secret` и `jwt.accessTtl` (тема 2);
- `src/prisma/client` — модель `User` для логина и `/auth/me` (тема 3);
- `src/logger` — записи о входе/регистрации (тема 1);
- `zod` — валидация тела запроса.

Модуль **используется**:

- `requireAuth` — почти всеми защищёнными REST-роутами: `/auth/me`, а также
  `/users/*` (тема 6), `/chats/*` (тема 7), `/calls/*` (тема 8);
- `JwtPayload` — типом сокет-слоя (`AuthSocket.user`) в `src/socket/index.ts`
  (тема 1), который выполняет **аналогичную** проверку JWT на handshake, но
  своим кодом (не вызывая `requireAuth`, т. к. это Express-, а не Socket.IO-API).

### Как использовать / расширять

- **Получить токен (клиент):**
  `POST /auth/login` с телом `{ "phone": "+79991234567" }` → в ответе
  `accessToken`. Дальше слать его в заголовке `Authorization: Bearer <token>`
  для REST и в `auth.token` (или тем же заголовком) при подключении Socket.IO.
- **Защитить новый роут:** повесьте `requireAuth` перед хендлером
  (`router.get('/x', requireAuth, handler)`) и обращайтесь к `req.user.userId` /
  `req.user.phone` — тип уже подхватится.
- **Добавить поле в токен:** расширьте `JwtPayload`, положите поле при вызове
  `signAccessToken` и учтите, что **старые токены** этого поля не содержат до
  перевыпуска (TTL истечёт максимум через `accessTtl`).
- **Ввести refresh-токены:** поле `config.jwt.refreshTtl` уже зарезервировано
  (тема 2). Понадобится отдельный эндпоинт обмена и хранилище/ротация refresh —
  сейчас их нет.
- **Включить верификацию номера (OTP):** добавьте шаг отправки/проверки кода
  перед созданием пользователя в `POST /auth/login`; провайдер конфигурируется
  через `SMS_PROVIDER` / `TWILIO_*` (тема 2).
- **Продакшн-обязательное:** переопределите `JWT_SECRET` (дефолт небезопасен) —
  один и тот же секрет должен быть у всех инстансов, иначе токены не будут
  проходить кросс-инстансно ни по REST, ни по WS.

---

## 6. Пользователи и контакты

**Файлы:** `src/modules/users/users.routes.ts`, `src/modules/users/users.service.ts`

### Что это за модуль

Модуль пользовательского домена: всё, что касается **профиля**, **адресной
книги** (контакты), **блокировок** и **push-токенов устройств**. Роутер
монтируется в `src/index.ts` под префиксом `/users` (тема 1) и **целиком**
защищён `requireAuth` — первой строкой роутера стоит `router.use(requireAuth)`,
поэтому анонимных эндпоинтов в модуле нет, а во всех хендлерах доступен
типизированный `req.user` (тема 5).

Разделение ответственности классическое для этого репозитория:

- **`users.routes.ts`** — тонкий транспортный слой: разбор/валидация входных
  данных через **zod**, вызов сервиса, формирование JSON-ответа. HTTP-статусы и
  формат ошибок задаются здесь.
- **`users.service.ts`** — доменная логика и вся работа с БД через Prisma-клиент
  (тема 3). Роуты сами Prisma почти не трогают (единственное исключение —
  device-token, см. ниже).

### Публичная проекция пользователя (`PUBLIC_USER_FIELDS`)

Ключевая деталь безопасности модуля — константа `PUBLIC_USER_FIELDS` в сервисе.
Это whitelist полей, которые разрешено отдавать наружу:

```ts
const PUBLIC_USER_FIELDS = {
  id: true, displayName: true, username: true,
  avatarUrl: true, bio: true, lastSeen: true,
} as const;
```

Все выборки пользователей (`searchUsers`, `getContacts`, `getBlockedUsers`,
`updateProfile`) используют этот `select`, поэтому чувствительные поля модели
`User` — прежде всего **`phone`** — наружу не утекают. Единственное место, где
`phone` вообще читается, — `syncContacts`, и там он используется только для
серверного хэширования и **вырезается** из ответа (см. ниже).

### Эндпоинты (`users.routes.ts`)

| Метод | Путь | Тело / параметры | Назначение |
|-------|------|------------------|------------|
| POST | `/users/contacts/sync` | `{ hashes: string[64] }` (1–5000) | Сопоставить телефонную книгу устройства с пользователями сервиса |
| GET | `/users/contacts` | — | Список сохранённых контактов |
| GET | `/users/search` | `?q=` (1–64 симв.) | Поиск пользователей по `username`/`displayName` |
| POST | `/users/:id/block` | — | Заблокировать пользователя |
| DELETE | `/users/:id/block` | — | Снять блокировку |
| GET | `/users/blocked` | — | Список заблокированных |
| PATCH | `/users/me` | `{ displayName?, username?, bio? }` | Обновить свой профиль |
| POST | `/users/me/device-token` | `{ token, type, platform }` | Зарегистрировать push-токен устройства |
| DELETE | `/users/me/device-token` | `{ token }` | Удалить push-токен (логаут) |

**Синхронизация контактов по хэшам (`POST /users/contacts/sync`).** Самый
нетривиальный эндпоинт, реализующий приватный contact discovery. Клиент **не**
присылает телефоны в открытом виде — он присылает массив их SHA-256-хэшей
(`z.string().length(64)`, до 5000 штук). Сервис `syncContacts`:

1. читает всех пользователей, кроме себя, с полем `phone`;
2. хэширует их номера на своей стороне (`crypto.createHash('sha256')`) и
   оставляет тех, чей хэш попал в присланный массив;
3. для каждого совпадения делает `upsert` в таблицу `Contact`
   (`ownerId → contactId`, тема 3) — повторный sync не плодит дублей благодаря
   составному ключу `ownerId_contactId`;
4. возвращает совпавших пользователей **без поля `phone`**
   (`({ phone: _phone, ...rest }) => rest`).

> **Замечание по масштабированию.** Текущая реализация грузит **всех**
> пользователей в память и хэширует на каждый запрос — это O(N) на sync и
> подходит для раннего этапа/небольшой базы. При росте базы это место —
> кандидат на предвычисленный хэш номера в БД с индексом и выборкой по
> `IN (...)`. Задокументировано как осознанное упрощение, не баг.

**Поиск (`GET /users/search`).** Параметр `q` обрезается до 64 символов; пустой
→ `400 { error: 'Query is required' }`. Сервис `searchUsers` ищет
регистронезависимо (`mode: 'insensitive'`) по `username` **или** `displayName`,
исключает самого себя (`id: { not: requesterId }`) и отдаёт максимум **20**
записей в публичной проекции.

**Блокировки.** `blockUser` — `upsert` в `Block` (идемпотентно). Роут запрещает
блокировать самого себя (`id === req.user.userId` → `400`). `unblockUser` —
`delete` с `.catch(() => null)`, поэтому снятие несуществующей блокировки не
падает, а тихо возвращает `{ ok: true }`. `getBlockedUsers` отдаёт список
заблокированных в публичной проекции.

Отдельно сервис экспортирует **`isBlocked(blockerId, blockedId)`** — хелпер-
предикат (проверка одной записи `Block`). Внутри самого модуля он пока не
вызывается: это точка интеграции для других доменов (чаты/звонки — темы 7–8),
чтобы перед доставкой сообщения или звонком проверять, не заблокирован ли
отправитель. На текущий момент импортёров нет — задел на будущее.

**Профиль (`PATCH /users/me`).** Обновляет `displayName` (1–64), `username`
(3–32, строго `^[a-z0-9_]+$`) и/или `bio` (≤256). Все поля опциональны; zod
отсекает невалидные значения до обращения к БД. `username` в модели `User`
уникален (тема 3) — попытка занять существующий ник вернётся ошибкой уникального
ограничения Prisma (сейчас не перехватывается в специальный 4xx). Ответ — тоже
публичная проекция.

**Push-токены устройств (`/users/me/device-token`).** Единственные два хендлера,
которые работают с Prisma **напрямую из роута**, минуя сервис:

- `POST` — `prisma.deviceToken.upsert` по уникальному `token`. При повторной
  регистрации того же токена обновляются `userId` и `platform` — так токен
  «переезжает» на актуального пользователя устройства (важно при смене аккаунта
  на том же телефоне). Поля `type`/`platform` валидируются enum'ами, совпадающими
  со схемой (`DeviceTokenType`, `DevicePlatform`, тема 3).
- `DELETE` — `deleteMany` по паре `(userId, token)`; вызывается при логауте,
  чтобы на устройство перестали приходить пуши.

Эти записи `DeviceToken` — вход для будущего модуля push-уведомлений (тема 10),
который будет выбирать токены получателя и слать через APNs/FCM.

### Взаимосвязи с другими модулями

```
        requireAuth (тема 5) ──► router.use(...) защищает весь /users
                 │
                 ▼
        modules/users/users.routes.ts ──zod──► валидация входа
                 │  (вызовы сервиса)                    │ device-token
                 ▼                                      ▼
        modules/users/users.service.ts ───────► prisma (тема 3):
          syncContacts   → User, Contact                User, Contact,
          getContacts    → Contact                      Block, DeviceToken
          searchUsers    → User
          block/unblock  → Block
          updateProfile  → User
          isBlocked ─ ─ ─(задел)─ ─► чаты/звонки (темы 7–8)
```

Модуль **зависит** от:

- `src/middleware/auth` — `requireAuth` защищает роутер целиком; `req.user`
  даёт `userId` во всех хендлерах (тема 5);
- `src/prisma/client` — модели `User`, `Contact`, `Block`, `DeviceToken`
  (тема 3);
- `zod` — валидация тел запросов и enum'ов device-token;
- `crypto` (Node core) — SHA-256 для сопоставления контактов.

Модуль **используется**:

- напрямую пока никем из другого кода бекенда не импортируется;
- `isBlocked` — задуманная точка интеграции для чатов (тема 7) и звонков
  (тема 8);
- таблица `DeviceToken`, наполняемая здесь, — источник данных для push-
  уведомлений (тема 10);
- `lastSeen` в публичной проекции обновляется модулем presence (тема 9).

### Как использовать / расширять

- **Синхронизировать контакты (клиент):** посчитайте `SHA-256` от каждого
  нормализованного номера из адресной книги (в том же формате `+7XXXXXXXXXX`,
  что хранится в `User.phone`, — иначе хэши не совпадут) и отправьте массив в
  `POST /users/contacts/sync`. Нормализация формата на клиенте критична: сервер
  хэширует ровно то, что лежит в БД.
- **Отдавать пользователей наружу только через `PUBLIC_USER_FIELDS`.** Любую
  новую выборку `User` делайте с этим `select` (или расширяйте саму константу
  осознанно) — это единственный барьер, не пускающий `phone` и служебные поля в
  ответы.
- **Добавить поле профиля:** заведите его в модели `User` (миграция, тема 3),
  добавьте в zod-схему `PATCH /users/me`, при необходимости — в
  `PUBLIC_USER_FIELDS`, и передайте в `updateProfile`.
- **Подключить блокировки в доставку:** используйте `isBlocked(...)` в
  сокет-обработчиках чатов/звонков перед рассылкой события — предикат уже готов.
- **Обработать конфликт `username`:** при вводе продового UX стоит ловить
  Prisma-ошибку уникальности (`P2002`) в `PATCH /users/me` и возвращать
  осмысленный `409`, а не 500.
- **Чистка device-token:** протухшие токены (APNs/FCM вернули `Unregistered`)
  удаляются `DELETE /users/me/device-token` или, в перспективе, самим модулем
  уведомлений (тема 10) по фидбеку от push-провайдера.
