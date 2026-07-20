# ADMessenger-service — Документация бекенда

Документация серверной части мессенджера для семейного общения. Проект написан на
**Node.js + TypeScript**, использует **Express** (REST API) и **Socket.IO** (реального
времени), **PostgreSQL** через **Prisma** и **Redis** для presence.

Документ ведётся по модулям репозитория. Каждый раздел описывает: *что это за модуль*,
*как он связан с другими модулями* и *как им пользоваться*.

## Статус документирования

Легенда: ✅ — раздел расписан · ⬜ — раздел ещё не расписан.

| # | Тема (модуль) | Исходники | Статус |
|---|---------------|-----------|--------|
| 1 | Точка входа, HTTP-сервер и Socket.IO | `src/index.ts`, `src/socket/index.ts` | ✅ |
| 2 | Конфигурация | `src/config/index.ts` | ⬜ |
| 3 | Логирование | `src/logger.ts` | ⬜ |
| 4 | Аутентификация (JWT) | `src/middleware/auth.ts`, `src/modules/auth/` | ⬜ |
| 5 | Пользователи, контакты, блокировки | `src/modules/users/` | ⬜ |
| 6 | Чаты и сообщения | `src/modules/chats/` | ⬜ |
| 7 | Звонки и WebRTC-сигналинг | `src/modules/calls/` | ⬜ |
| 8 | Присутствие (online/offline) | `src/modules/presence/` | ⬜ |
| 9 | Push-уведомления (APNS) | `src/modules/notifications/` | ⬜ |
| 10 | База данных и Prisma | `prisma/schema.prisma`, `src/prisma/client.ts` | ⬜ |
| 11 | Redis-клиент | `src/redis/client.ts` | ⬜ |
| 12 | Медиа (заглушка) | `src/modules/media/` | ⬜ |

---

## 1. Точка входа, HTTP-сервер и Socket.IO

**Исходники:** `src/index.ts`, `src/socket/index.ts`

### Что это за модуль

Это загрузчик (bootstrap) всего приложения и единственное место, где «собираются
воедино» остальные модули. Здесь создаётся один общий `http.Server`, поверх которого
одновременно работают два транспорта:

- **REST API** — экземпляр Express с подключёнными роут-модулями;
- **реальное время** — сервер Socket.IO, поднятый на том же HTTP-сервере.

Оба слоя используют один и тот же порт (`config.port`, по умолчанию `3000`), поэтому
клиенту достаточно одного адреса и для HTTP-запросов, и для WebSocket-соединения.

#### `src/index.ts` — сборка HTTP-слоя

```ts
const app = express();
app.use(express.json());              // разбор JSON-тел запросов

app.use('/auth',  authRoutes);        // модуль 4 — аутентификация
app.use('/calls', callsRoutes);       // модуль 7 — история звонков (REST-часть)
app.use('/users', usersRoutes);       // модуль 5 — пользователи/контакты
app.use('/chats', chatsRoutes);       // модуль 6 — чаты/сообщения (REST-часть)

app.get('/health', (_req, res) => res.json({ ok: true }));  // liveness-проба

const httpServer = http.createServer(app);
createSocketServer(httpServer);       // навешиваем Socket.IO на тот же сервер

httpServer.listen(config.port, () => {
  logger.log(`Server running on port ${config.port}`);
});
```

Несколько важных деталей верхних строк файла:

- `import 'dotenv/config'` — переменные окружения из `.env` подгружаются раньше всего,
  чтобы к моменту чтения `config` они уже были доступны.
- `EventEmitter.defaultMaxListeners = 30` — поднятый лимит слушателей. Socket.IO при
  большом числе одновременных соединений навешивает много обработчиков; дефолтные 10
  приводили бы к предупреждениям о «возможной утечке памяти».
- Маршрут `GET /health` возвращает `{ ok: true }` — используется как проба
  живучести (health-check) для Docker/оркестратора.

#### `src/socket/index.ts` — сборка realtime-слоя

Функция `createSocketServer(httpServer)` создаёт `Server` из `socket.io`, выполняет
аутентификацию рукопожатия и регистрирует обработчики доменных модулей.

```ts
const io = new Server(httpServer, {
  cors: { origin: '*', methods: ['GET', 'POST'] },
});

// Middleware аутентификации рукопожатия (см. модуль 4)
io.use((socket, next) => {
  const token =
    (socket.handshake.auth as Record<string, string>).token ||
    (socket.handshake.headers.authorization as string | undefined)?.replace('Bearer ', '');
  if (!token) return next(new Error('Unauthorized'));
  try {
    (socket as AuthSocket).user = jwt.verify(token, config.jwt.secret) as JwtPayload;
    next();
  } catch {
    next(new Error('Invalid token'));
  }
});
```

Токен принимается двумя способами — в поле `handshake.auth.token` (рекомендуемый для
Socket.IO способ) или в заголовке `Authorization: Bearer <token>`. После проверки
подпись раскрывается в `JwtPayload` и кладётся в `socket.user` — далее все доменные
обработчики считают, что сокет уже аутентифицирован.

Тип `AuthSocket` расширяет стандартный `Socket` гарантированным полем `user`:

```ts
export interface AuthSocket extends Socket {
  user: JwtPayload;   // { userId, phone }
}
```

### Жизненный цикл соединения и presence

При каждом успешном подключении сокет выполняет служебную логику присутствия, а затем
делегирует доменные события другим модулям:

1. **Вход в персональную комнату.** `socket.join(userId)` — каждый пользователь состоит
   в комнате, названной его `userId`. Это позволяет адресно доставлять события
   (входящий звонок, новое сообщение) всем устройствам конкретного пользователя, не зная
   идентификаторов их сокетов.

2. **Учёт нескольких устройств.** В памяти процесса ведётся
   `Map<userId, число активных сокетов>` (`connectionCount`). Пользователь считается
   онлайн, пока у него есть хотя бы один активный сокет — это корректно обрабатывает
   ситуацию «телефон + планшет».

3. **Обновление presence.** При первом устройстве (`prev === 0`) вызывается
   `presence.setOnline(userId)` (модуль 8, пишет в Redis) и остальным клиентам
   рассылается `presence:update { userId, online: true }`. Новый клиент дополнительно
   получает снимок текущих онлайн-пользователей событием `presence:snapshot`.

4. **Отключение.** На `disconnect` счётчик уменьшается; когда активных сокетов не
   осталось, вызывается `presence.setOffline(userId)` (удаляет ключ из Redis и пишет
   `lastSeen` в БД) и всем рассылается `presence:update { userId, online: false, lastSeen }`.

> ⚠️ **Важно:** `connectionCount` живёт в памяти одного процесса и теряется при
> перезапуске сервера. Снимок онлайн-пользователей (`presence:snapshot`) строится именно
> из этой карты, поэтому при горизонтальном масштабировании (несколько инстансов) он
> будет неполным — потребуется общий адаптер Socket.IO (например, на Redis) и
> согласованный источник presence.

После presence-логики регистрируются доменные обработчики:

```ts
registerCallHandlers(io, authSocket);   // модуль 7 — call:offer/answer/ice-candidate/...
registerChatHandlers(io, authSocket);   // модуль 6 — message:send/read, typing:*
```

### Связи с другими модулями

| Направление | Модуль | Что используется |
|-------------|--------|------------------|
| импортирует | `config` (модуль 2) | порт, секрет JWT |
| импортирует | `logger` (модуль 3) | логи старта и presence |
| импортирует | `middleware/auth` (модуль 4) | тип `JwtPayload`, семантика Bearer-токена |
| импортирует | `modules/auth` (модуль 4) | роуты `/auth` |
| импортирует | `modules/users` (модуль 5) | роуты `/users` |
| импортирует | `modules/chats` (модуль 6) | роуты `/chats` и `registerChatHandlers` |
| импортирует | `modules/calls` (модуль 7) | роуты `/calls` и `registerCallHandlers` |
| импортирует | `modules/presence` (модуль 8) | `setOnline` / `setOffline` |

По сути это «корень графа зависимостей»: модуль ничего не экспортирует для остальных, а
только связывает их. Все доменные модули (4–8) подключаются здесь и больше нигде.

### Как этим пользоваться

**Запуск в разработке** (watch-режим с автоперезапуском):

```bash
npm run dev
```

**Сборка и запуск скомпилированного кода:**

```bash
npm run build   # TypeScript → dist/
npm start       # node dist/index.js
```

**Полный стек через Docker** (Postgres, Redis, MinIO, coturn):

```bash
docker-compose up
```

**Проверка живучести:**

```bash
curl http://localhost:3000/health   # → { "ok": true }
```

**Подключение realtime-клиента** (пример на socket.io-client):

```ts
import { io } from 'socket.io-client';

const socket = io('http://localhost:3000', {
  auth: { token: '<JWT-токен из POST /auth/login>' },
});

socket.on('connect', () => console.log('connected'));
socket.on('presence:snapshot', ({ onlineUserIds }) => console.log('online:', onlineUserIds));
socket.on('presence:update', (p) => console.log('presence changed:', p));
```

Все REST-эндпоинты, кроме `POST /auth/login` и `GET /health`, требуют заголовок
`Authorization: Bearer <token>` (см. модуль 4). Для WebSocket токен передаётся при
рукопожатии — без валидного токена соединение отклоняется с ошибкой `Unauthorized`.
