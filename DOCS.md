# DOCS — Техническая документация бекенда ADMessenger

Документация по backend-модулям сервиса **ADMessenger** — Node.js/TypeScript
сервер семейного мессенджера (Express REST API + Socket.IO в реальном времени
на одном HTTP-сервере).

Документ ведётся по темам. Каждая тема соответствует backend-модулю или
инфраструктурному слою. Темы описываются по очереди; уже готовые помечены ✅,
ещё не расписанные — 🔲.

## Содержание (темы по модулям)

| # | Тема | Расположение в коде | Статус |
|---|------|---------------------|--------|
| 1 | Ядро сервиса, конфигурация и инфраструктурные клиенты | `src/index.ts`, `src/config`, `src/logger.ts`, `src/prisma`, `src/redis` | ✅ Готово |
| 2 | Авторизация и middleware | `src/middleware/auth.ts`, `src/modules/auth` | 🔲 |
| 3 | Socket.IO-слой и жизненный цикл соединения | `src/socket` | 🔲 |
| 4 | Присутствие (presence) | `src/modules/presence` | 🔲 |
| 5 | Пользователи, контакты, блокировки | `src/modules/users` | 🔲 |
| 6 | Чаты и сообщения | `src/modules/chats` | 🔲 |
| 7 | Звонки и WebRTC-сигналинг | `src/modules/calls` | 🔲 |
| 8 | Push-уведомления (APNs / FCM) | `src/modules/notifications` | 🔲 |
| 9 | Медиа (S3/MinIO) | `src/modules/media` | 🔲 (заглушка) |
| 10 | Модель данных (Prisma schema) | `prisma/schema.prisma` | 🔲 |

> Примечание: документируется только backend-код. Клиентские (frontend/mobile)
> темы в этот документ не входят.

---

## 1. Ядро сервиса, конфигурация и инфраструктурные клиенты

### 1.1. Что это за модуль

Это фундамент всего сервиса — слой, который поднимает HTTP-сервер, монтирует
REST-роуты, инициализирует Socket.IO и предоставляет всем остальным модулям
единые точки доступа к конфигурации, логированию, базе данных и Redis.
Отдельной «бизнес-логики» здесь нет: задача ядра — собрать приложение из
модулей и дать им общие инфраструктурные зависимости.

В состав ядра входят пять частей:

| Файл | Назначение |
|------|-----------|
| `src/index.ts` | Точка входа (entry point). Создаёт Express-приложение, HTTP-сервер и Socket.IO, монтирует роуты, слушает порт. |
| `src/config/index.ts` | Единственный источник конфигурации. Читает `process.env` и отдаёт типизированный объект `config`. |
| `src/logger.ts` | Тонкая обёртка над `console` с ISO-таймстампом. Экспортирует `log` / `warn` / `error`. |
| `src/prisma/client.ts` | Singleton `PrismaClient` — единая точка доступа к PostgreSQL. |
| `src/redis/client.ts` | Singleton `ioredis` — единая точка доступа к Redis. |

### 1.2. Точка входа — `src/index.ts`

Порядок инициализации (важен именно такой порядок):

```ts
import 'dotenv/config';                        // 1. загрузка .env в process.env
import { EventEmitter } from 'events';
EventEmitter.defaultMaxListeners = 30;         // 2. поднят лимит слушателей
                                               //    (много Socket.IO-обработчиков)
const app = express();
app.use(express.json());                       // 3. JSON-парсер тела запроса

app.use('/auth',  authRoutes);                 // 4. монтирование REST-модулей
app.use('/calls', callsRoutes);
app.use('/users', usersRoutes);
app.use('/chats', chatsRoutes);

app.get('/health', (_req, res) => res.json({ ok: true })); // 5. healthcheck

const httpServer = http.createServer(app);     // 6. общий HTTP-сервер
createSocketServer(httpServer);                // 7. Socket.IO на том же сервере

httpServer.listen(config.port, ...);           // 8. старт прослушивания
```

Ключевые моменты, которые важно понимать:

- **Один HTTP-сервер на REST и WebSocket.** Express-приложение оборачивается в
  `http.createServer(app)`, и этот же `httpServer` передаётся в
  `createSocketServer()`. То есть REST и Socket.IO слушают один и тот же порт
  (`config.port`, по умолчанию 3000).
- **`import 'dotenv/config'` должен идти первым.** Он наполняет `process.env` до
  того, как импортируется `./config`. Тот же импорт продублирован в
  `src/config/index.ts` для случая, когда config подгружается независимо.
- **`EventEmitter.defaultMaxListeners = 30`** снимает предупреждение о «возможной
  утечке слушателей»: при большом числе Socket.IO-обработчиков дефолтного лимита
  (10) не хватает.
- **`GET /health`** — простой liveness-эндпоинт, возвращает `{ "ok": true }`.
  Используется в деплое / балансировщике для проверки живости процесса.

Смонтированные префиксы REST-роутов:

| Префикс | Модуль | Тема |
|---------|--------|------|
| `/auth`  | `modules/auth/auth.routes.ts`   | № 2 |
| `/calls` | `modules/calls/calls.routes.ts` | № 7 |
| `/users` | `modules/users/users.routes.ts` | № 5 |
| `/chats` | `modules/chats/chats.routes.ts` | № 6 |

### 1.3. Конфигурация — `src/config/index.ts`

Вся runtime-конфигурация читается из переменных окружения **только здесь** и
экспортируется единым объектом `config`. Ни один другой модуль не должен читать
`process.env` напрямую — он импортирует нужную секцию из `config`.

Структура объекта и соответствие переменным окружения:

| Путь в `config` | Переменная окружения | Значение по умолчанию | Где используется |
|------------------|----------------------|------------------------|------------------|
| `config.port` | `PORT` | `3000` | `src/index.ts` |
| `config.jwt.secret` | `JWT_SECRET` | `dev-secret-change-in-production` | `middleware/auth`, `socket` |
| `config.jwt.accessTtl` | `JWT_ACCESS_TTL` | `15m` | подпись access-токена |
| `config.jwt.refreshTtl` | `JWT_REFRESH_TTL` | `30d` | (зарезервировано под refresh-токены) |
| `config.database.url` | `DATABASE_URL` | `''` | Prisma |
| `config.redis.url` | `REDIS_URL` | `redis://localhost:6379` | `redis/client` |
| `config.apns.*` | `APNS_KEY_PATH` / `APNS_KEY_ID` / `APNS_TEAM_ID` / `APNS_BUNDLE_ID` | `''` | push-уведомления (тема № 8) |
| `config.apns.production` | вычисляется из `NODE_ENV` | `NODE_ENV === 'production'` | выбор prod/sandbox APNs |
| `config.turn.server` | `TURN_SERVER` | `''` | выдача TURN-credentials (тема № 7) |
| `config.turn.secret` | `TURN_SECRET` | `''` | HMAC-подпись TURN-credentials |
| `config.turn.ttl` | `TURN_TTL` | `3600` | TTL TURN-credentials, сек |

Практические заметы:

- **Значения по умолчанию рассчитаны на локальную разработку.** На боевом
  сервере `JWT_SECRET` **обязательно** переопределяется случайной строкой ≥32
  символов — иначе токены можно подделать.
- **`config.database.url` по умолчанию пустая строка.** Реальную строку
  подключения формирует и использует `src/prisma/client.ts` (см. 1.5), поэтому
  без `DATABASE_URL` Prisma не поднимется.
- Полный список переменных окружения и их описание — в `README.md` и
  `.env.example`. Перед запуском: `cp .env.example .env`.

### 1.4. Логирование — `src/logger.ts`

Минимальная обёртка над `console`, добавляющая ISO-таймстамп в начало каждой
строки:

```ts
import * as logger from '../logger';

logger.log('[auth] login:', userId);   // 2026-07-19T12:00:00.000Z [auth] login: <id>
logger.warn('...');
logger.error('[Redis] connection error:', err);
```

Соглашения по использованию:

- Импортируется как namespace: `import * as logger from '.../logger'`.
- В сообщениях принят префикс-тег модуля в квадратных скобках: `[auth]`,
  `[presence]`, `[Redis]` и т.п. — это упрощает грепанье логов.
- Специального уровня логирования / транспорта нет: всё уходит в stdout/stderr,
  а в Docker-окружении собирается через `docker compose logs -f app`.

### 1.5. Доступ к PostgreSQL — `src/prisma/client.ts`

Singleton `PrismaClient`, экспортируемый по умолчанию. Все модули работают с
базой **только через этот экземпляр** — второй `new PrismaClient()` создавать
нельзя (это привело бы к утечке пула соединений).

```ts
import prisma from '../../prisma/client';

const user = await prisma.user.findUnique({ where: { phone } });
```

Особенность инициализации — к строке подключения дописываются параметры пула:

```ts
url: `${DATABASE_URL}${DATABASE_URL.includes('?') ? '&' : '?'}connection_limit=20&pool_timeout=10`
```

- `connection_limit=20` — не более 20 соединений в пуле;
- `pool_timeout=10` — 10 секунд ожидания свободного соединения, затем ошибка.

Значения подобраны под семейный масштаб (~20 пользователей). Модель данных
(таблицы `User`, `Chat`, `Message`, `CallLog` и т.д.) описывается в теме № 10.

### 1.6. Доступ к Redis — `src/redis/client.ts`

Singleton `ioredis`, экспортируемый по умолчанию. Используется для presence
(тема № 4) и задуман под кэширование.

```ts
import redis from '../../redis/client';

await redis.set(`presence:${userId}`, '1', 'EX', 60);
```

Особенности конфигурации:

- `lazyConnect: true` — соединение открывается при первой команде, а не при
  импорте модуля. Это значит, что сервис поднимется даже если Redis временно
  недоступен, а падение Redis не роняет процесс на старте.
- `maxRetriesPerRequest: 3` — до трёх ретраев на команду.
- Обработчик `redis.on('error', ...)` логирует ошибки соединения через
  `logger.error`, не пробрасывая их наверх.

### 1.7. Как ядро связано с остальными модулями

```
                         ┌─────────────────┐
                         │   src/index.ts  │  entry point
                         └───┬──────────┬──┘
             монтирует REST  │          │  createSocketServer()
                             ▼          ▼
                   modules/*.routes   src/socket  ──► calls.socket
                             │          │              chats.socket
                             │          │              presence.service
                             ▼          ▼
       ┌─────────────────────────────────────────────────┐
       │  Общие зависимости (импортируются везде):        │
       │  config · logger · prisma/client · redis/client  │
       └─────────────────────────────────────────────────┘
```

- **Все модули зависят от ядра, ядро — почти ни от кого.** `config`, `logger`,
  `prisma`, `redis` — «листовые» зависимости без обратных связей, поэтому их
  можно импортировать откуда угодно без риска циклов.
- Исключение — `src/index.ts` и `src/socket/index.ts`, которые импортируют
  сами модули (роуты и socket-хендлеры), чтобы собрать приложение.
- Слой Socket.IO (`src/socket`, тема № 3) — тоже часть ядра по смыслу, но
  вынесен в отдельную тему из-за объёма (аутентификация handshake, presence,
  регистрация хендлеров звонков и чатов).

### 1.8. Как это запустить

```bash
cp .env.example .env      # заполнить DATABASE_URL, REDIS_URL, JWT_SECRET
docker compose up -d postgres redis
npm install
npm run prisma:migrate    # применить миграции к БД
npm run dev               # ts-node-dev, watch-режим

curl http://localhost:3000/health   # → {"ok":true}
```

Полная сборка стека (app + postgres + redis + minio + coturn) — `docker compose up -d`.
Подробности деплоя и полная таблица переменных окружения — в `README.md`.
