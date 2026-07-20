# DOCS — Документация бэкенда ADMessenger-service

Технический справочник по backend-модулям сервиса. Документ ведётся
поэтапно: каждый модуль репозитория оформляется отдельной темой. Ниже —
индекс тем; ✅ означает, что тема уже расписана, ⬜ — что тема ещё ждёт
документирования.

> Документируется **только backend-код** (`src/`, `prisma/`). Фронтенд и
> инфраструктурные конфиги (Dockerfile, coturn и т.п.) в этот документ не
> входят.

## Индекс тем

| № | Тема | Файлы | Статус |
|---|------|-------|--------|
| 1 | Ядро сервиса: запуск сервера и конфигурация | `src/index.ts`, `src/config/index.ts`, `src/logger.ts`, `src/prisma/client.ts`, `src/redis/client.ts` | ✅ |
| 2 | Аутентификация | `src/middleware/auth.ts`, `src/modules/auth/auth.routes.ts` | ⬜ |
| 3 | Socket.IO-слой и presence | `src/socket/index.ts`, `src/modules/presence/presence.service.ts` | ⬜ |
| 4 | Пользователи, контакты, блокировки | `src/modules/users/*` | ⬜ |
| 5 | Чаты и сообщения | `src/modules/chats/*` | ⬜ |
| 6 | Звонки и WebRTC-сигналинг | `src/modules/calls/*` | ⬜ |
| 7 | Push-уведомления | `src/modules/notifications/*` | ⬜ |
| 8 | Медиа (заглушка) | `src/modules/media/*` | ⬜ |
| 9 | Модель данных (Prisma) | `prisma/schema.prisma` | ⬜ |

---

## 1. Ядро сервиса: запуск сервера и конфигурация

### Что это за модуль

Это фундамент всего сервиса — слой, который поднимает процесс, собирает
воедино HTTP- и WebSocket-серверы, читает конфигурацию из окружения и
предоставляет остальным модулям общие singleton-клиенты (PostgreSQL,
Redis) и логгер. Никакой бизнес-логики здесь нет; задача слоя — правильно
инициализировать всё остальное и раздать зависимости.

Входит в тему пять файлов:

| Файл | Роль |
|------|------|
| `src/index.ts` | Точка входа. Создаёт Express-приложение, монтирует роуты, поднимает единый `http.Server` и запускает на нём Socket.IO. |
| `src/config/index.ts` | Единая типизированная конфигурация, собранная из переменных окружения. |
| `src/logger.ts` | Минималистичный логгер с ISO-таймстампом. |
| `src/prisma/client.ts` | Singleton PrismaClient (доступ к PostgreSQL). |
| `src/redis/client.ts` | Singleton ioredis-клиент. |

### Точка входа — `src/index.ts`

Последовательность запуска:

1. `import 'dotenv/config'` — переменные из `.env` попадают в
   `process.env` **до** чтения конфигурации.
2. `EventEmitter.defaultMaxListeners = 30` — поднимает лимит слушателей,
   потому что Socket.IO при большом числе подключений навешивает много
   обработчиков и стандартного лимита (10) не хватает.
3. Создаётся Express-приложение с `express.json()` для парсинга тел
   запросов в JSON.
4. Монтируются REST-роутеры модулей:

   | Префикс | Роутер |
   |---------|--------|
   | `/auth`  | `modules/auth/auth.routes` |
   | `/calls` | `modules/calls/calls.routes` |
   | `/users` | `modules/users/users.routes` |
   | `/chats` | `modules/chats/chats.routes` |

5. `GET /health` — простой healthcheck, отвечает `{ ok: true }` (удобно
   для проб Docker / балансировщика).
6. Express-приложение оборачивается в `http.createServer(app)`, и на том
   же `httpServer` поднимается Socket.IO через
   `createSocketServer(httpServer)` (см. тему 3). Важно: HTTP и WebSocket
   слушают **один и тот же порт** — отдельного сервера для сокетов нет.
7. `httpServer.listen(config.port, …)` — старт прослушивания.

```
                 ┌────────────────────────────┐
   HTTP  ──────▶ │        http.Server         │
   WS    ──────▶ │  ┌──────────┐  ┌─────────┐ │
                 │  │ Express  │  │Socket.IO│ │
                 │  │  /auth   │  │ presence│ │
                 │  │  /calls  │  │ calls   │ │
                 │  │  /users  │  │ chats   │ │
                 │  │  /chats  │  └─────────┘ │
                 │  │  /health │              │
                 │  └──────────┘              │
                 └────────────────────────────┘
```

### Конфигурация — `src/config/index.ts`

Экспортирует единственный объект `config`. Все значения берутся из
`process.env` с разумными дефолтами, поэтому **в коде переменные
окружения напрямую читать не нужно** — всегда обращайтесь к `config`.

| Ключ | Переменная(ые) окружения | Назначение / дефолт |
|------|--------------------------|---------------------|
| `port` | `PORT` | Порт HTTP+WS сервера. По умолчанию `3000`. |
| `jwt.secret` | `JWT_SECRET` | Секрет подписи JWT. Дефолт `dev-secret-change-in-production` — **обязательно переопределить в проде**. |
| `jwt.accessTtl` | `JWT_ACCESS_TTL` | TTL access-токена, дефолт `15m`. |
| `jwt.refreshTtl` | `JWT_REFRESH_TTL` | TTL refresh-токена, дефолт `30d` (refresh пока не реализован). |
| `database.url` | `DATABASE_URL` | Строка подключения к PostgreSQL. |
| `redis.url` | `REDIS_URL` | Строка подключения к Redis, дефолт `redis://localhost:6379`. |
| `apns.*` | `APNS_KEY_PATH`, `APNS_KEY_ID`, `APNS_TEAM_ID`, `APNS_BUNDLE_ID`, `NODE_ENV` | Параметры Apple Push (см. тему 7). `production` = `NODE_ENV === 'production'`. |
| `turn.*` | `TURN_SERVER`, `TURN_SECRET`, `TURN_TTL` | Параметры TURN-сервера для WebRTC (см. тему 6). `ttl` дефолт `3600`. |

Пример использования из любого модуля:

```ts
import { config } from '../config';

server.listen(config.port);
jwt.verify(token, config.jwt.secret);
```

Локально: скопируйте `.env.example` → `.env` и заполните значения перед
запуском.

### Логгер — `src/logger.ts`

Тонкая обёртка над `console`, добавляющая ISO-таймстамп в начало каждой
строки. Экспортирует три функции: `log`, `warn`, `error`.

```ts
import * as logger from './logger';

logger.log('Server running on port', config.port);
logger.error('[Redis] connection error:', err);
```

Соглашение по проекту: сообщения помечаются префиксом-модулем в
квадратных скобках (`[auth]`, `[presence]`, `[Redis]`), чтобы логи было
удобно грепать.

### PrismaClient — `src/prisma/client.ts`

Singleton-экземпляр `PrismaClient`, экспортируемый по умолчанию. Все
модули работают с БД **только через этот импорт** — второй экземпляр
плодить нельзя (это исчерпало бы пул соединений).

Особенность: к `DATABASE_URL` на лету дописываются параметры пула —
`connection_limit=20&pool_timeout=10` (с корректной подстановкой `?`/`&`
в зависимости от того, есть ли уже query-строка в URL).

```ts
import prisma from '../../prisma/client';

const user = await prisma.user.findUnique({ where: { phone } });
```

Схема данных, с которой работает клиент, описана в теме 9.

### Redis-клиент — `src/redis/client.ts`

Singleton `ioredis`-клиент поверх `config.redis.url`. Настройки:

- `lazyConnect: true` — соединение открывается при первом обращении, а не
  на старте процесса (сервис поднимется даже если Redis временно
  недоступен).
- `maxRetriesPerRequest: 3` — ограничение ретраев на запрос.
- Ошибки соединения логируются через `logger.error`.

Сейчас Redis используется presence-сервисом (тема 3) для хранения
онлайн-статусов с TTL.

```ts
import redis from '../../redis/client';

await redis.set(`presence:${userId}`, '1', 'EX', 60);
```

### Взаимосвязи с другими модулями

- **Все** модули зависят от `config`, `logger` и `prisma` — это общие
  зависимости уровня ядра.
- `src/index.ts` — единственное место, где REST-роутеры модулей
  собираются в приложение; добавляя новый модуль с REST-частью, роутер
  монтируют именно здесь.
- Socket.IO поднимается поверх того же `httpServer` — детали в теме 3.
- `redis/client` пока используется только presence-слоем; остальные
  зависимости на будущее (кэш, pub/sub) ещё не подключены.

### Как запустить

```bash
cp .env.example .env      # заполнить DATABASE_URL, JWT_SECRET и пр.
npm run prisma:generate   # сгенерировать Prisma-клиент
npm run prisma:migrate    # применить миграции (dev)
npm run dev               # запуск в watch-режиме
```

После старта в логах появится строка вида
`2026-07-20T… Server running on port 3000`, а `GET /health` вернёт
`{ "ok": true }`.
