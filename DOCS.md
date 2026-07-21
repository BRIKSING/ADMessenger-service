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

Единая точка чтения всех настроек рантайма. Весь бекенд берёт параметры **не из
`process.env` напрямую**, а из типизированного объекта `config`, который
экспортируется из `src/config/index.ts`. Это даёт три вещи:

- один список всех переменных окружения с их значениями по умолчанию;
- приведение типов в одном месте (`Number(...)`, булев флаг `production`);
- отсутствие «магических» `process.env.XXX`, разбросанных по коду.

### Как устроено (`src/config/index.ts`)

Первая строка файла — `import 'dotenv/config'`. Она подхватывает `.env` из
корня проекта и наполняет `process.env` **до** того, как ниже будут прочитаны
значения. Поэтому важно, чтобы `config` импортировался только после загрузки
`dotenv` (в `src/index.ts` это уже гарантировано — там `dotenv/config`
импортируется самым первым, см. тему 1).

Далее объявляется единственный экспорт — константа `config`, сгруппированная по
доменам:

| Секция | Ключ | Переменная окружения | Значение по умолчанию | Назначение |
|--------|------|----------------------|-----------------------|------------|
| — | `port` | `PORT` | `3000` | Порт HTTP+Socket.IO сервера |
| `jwt` | `secret` | `JWT_SECRET` | `dev-secret-change-in-production` | Секрет подписи JWT (REST и сокеты) |
| `jwt` | `accessTtl` | `JWT_ACCESS_TTL` | `15m` | TTL access-токена |
| `jwt` | `refreshTtl` | `JWT_REFRESH_TTL` | `30d` | TTL refresh-токена (задел, refresh ещё не реализован) |
| `database` | `url` | `DATABASE_URL` | `''` | Строка подключения PostgreSQL (для Prisma) |
| `redis` | `url` | `REDIS_URL` | `redis://localhost:6379` | Строка подключения Redis |
| `apns` | `keyPath` | `APNS_KEY_PATH` | `''` | Путь к `.p8`-ключу Apple Push |
| `apns` | `keyId` | `APNS_KEY_ID` | `''` | Key ID ключа APNs |
| `apns` | `teamId` | `APNS_TEAM_ID` | `''` | Team ID Apple-аккаунта |
| `apns` | `bundleId` | `APNS_BUNDLE_ID` | `''` | Bundle ID приложения (topic пуша) |
| `apns` | `production` | `NODE_ENV` | `false` | `true`, если `NODE_ENV === 'production'` → прод-шлюз APNs |
| `turn` | `server` | `TURN_SERVER` | `''` | Адрес TURN-сервера для WebRTC |
| `turn` | `secret` | `TURN_SECRET` | `''` | Секрет для генерации временных TURN-кредов |
| `turn` | `ttl` | `TURN_TTL` | `3600` | TTL временных TURN-кредов, сек |

Числовые значения (`port`, `turn.ttl`) прогоняются через `Number(...)` с
фолбэком (`Number(process.env.PORT) || 3000`), поэтому пустая или битая строка
не уронит приложение, а откатится к дефолту. Флаг `apns.production` —
производный: он не читает отдельную переменную, а выводится из `NODE_ENV`.

### Значения по умолчанию и безопасность

Дефолты подобраны так, чтобы сервис **поднимался локально без единой заданной
переменной** (кроме `DATABASE_URL`, без которой Prisma не подключится). Но два
дефолта опасны в проде и должны быть переопределены:

- `jwt.secret` = `dev-secret-change-in-production` — с дефолтным секретом любой
  может подделать токен. Обязательно задавайте `JWT_SECRET` в проде.
- CORS сокет-сервера открыт (`origin: '*'`, см. тему 1) — конфиг это не
  ограничивает.

### `.env.example` — шаблон окружения

`.env.example` — образец, который копируют в `.env` перед запуском
(`cp .env.example .env`). Он покрывает не только переменные, читаемые `config`,
но и параметры инфраструктуры из `docker-compose` и будущих модулей. Категории:

- **Ядро:** `NODE_ENV`, `PORT`.
- **Хранилища:** `DATABASE_URL`, `REDIS_URL`, а также `POSTGRES_*` (их читает
  контейнер Postgres в `docker-compose`, а не код) и `MINIO_ROOT_*`.
- **JWT:** `JWT_SECRET`, `JWT_ACCESS_TTL`, `JWT_REFRESH_TTL`.
- **S3/MinIO:** `S3_ENDPOINT`, `S3_BUCKET`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` —
  задел под медиа-модуль (пока не подключён в коде, см. тему 11).
- **WebRTC:** `TURN_SERVER`, `TURN_SECRET` (TURN, тема 8).
- **SMS:** `SMS_PROVIDER`, `TWILIO_*` — задел под OTP-верификацию (сейчас логин
  без SMS, см. тему 5).
- **APNs:** `APNS_KEY_PATH`, `APNS_KEY_ID`, `APNS_TEAM_ID`, `APNS_BUNDLE_ID`
  (пуши, тема 10).

> ⚠️ Расхождение, о котором стоит помнить: часть переменных из `.env.example`
> (`S3_*`, `SMS_PROVIDER`, `TWILIO_*`, `MINIO_*`, `POSTGRES_*`) **пока не
> читаются** объектом `config` — это плейсхолдеры под будущие модули либо
> настройки, потребляемые напрямую Docker/Prisma. И наоборот, `TURN_TTL`
> используется в `config`, но в `.env.example` его нет (работает дефолт `3600`).

### Взаимосвязи с другими модулями

`config` — «лист» графа зависимостей: он ни от чего внутри проекта не зависит
(только от `dotenv` и `process.env`), но от него зависят почти все:

- `src/index.ts` — `config.port` (тема 1);
- `src/middleware/auth` и `src/socket` — `config.jwt.secret` и TTL (темы 1, 5);
- `src/prisma/client` — через `DATABASE_URL` (тема 3);
- `src/redis/client` — `config.redis.url` (тема 4);
- модуль звонков — `config.turn.*` для TURN-кредов (тема 8);
- модуль уведомлений — `config.apns.*` (тема 10).

### Как использовать / расширять

- **Прочитать настройку:** `import { config } from '../config'` и обращаться к
  полю (`config.jwt.secret`). Не тянуть `process.env` напрямую в бизнес-коде.
- **Добавить новую переменную:** объявить поле в `config` с приведением типа и
  дефолтом (`foo: process.env.FOO || 'default'`), продублировать её в
  `.env.example` с примером значения — чтобы шаблон оставался полным.
- **Локальный запуск:** `cp .env.example .env`, при необходимости
  отредактировать значения, затем `npm run dev`. В Docker переменные приходят из
  `docker-compose.yml` / окружения контейнера.
