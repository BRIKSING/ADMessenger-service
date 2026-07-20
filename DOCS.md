# DOCS.md — Техническая документация бэкенда ADMessenger-service

Документация описывает серверную часть мессенджера для семьи: REST API на Express
и real-time слой на Socket.IO, работающие на одном HTTP-сервере. Документ ведётся
модуль за модулем — каждая тема расписывается отдельно, чтобы новому разработчику
было понятно назначение модуля, его связи с остальными частями системы и способ
использования.

> Документируется **только backend-код**. Фронтенд и мобильные клиенты за рамками
> этого документа.

## Содержание (темы по модулям)

Статус: ✅ — тема расписана · ⬜ — тема ещё не расписана.

| # | Тема | Файлы | Статус |
|---|------|-------|--------|
| 1 | [Точка входа и сборка сервера](#1-точка-входа-и-сборка-сервера) | `src/index.ts`, `src/socket/index.ts` | ✅ |
| 2 | Конфигурация | `src/config/index.ts` | ⬜ |
| 3 | Логирование | `src/logger.ts` | ⬜ |
| 4 | База данных и Prisma | `prisma/schema.prisma`, `src/prisma/client.ts` | ⬜ |
| 5 | Redis-клиент | `src/redis/client.ts` | ⬜ |
| 6 | Аутентификация и middleware | `src/middleware/auth.ts`, `src/modules/auth/` | ⬜ |
| 7 | Пользователи (контакты, поиск, блокировки) | `src/modules/users/` | ⬜ |
| 8 | Чаты и сообщения | `src/modules/chats/` | ⬜ |
| 9 | Звонки и WebRTC-сигналинг | `src/modules/calls/` | ⬜ |
| 10 | Presence — статус «онлайн» | `src/modules/presence/` | ⬜ |
| 11 | Push-уведомления (APNs) | `src/modules/notifications/` | ⬜ |
| 12 | Медиа (заглушка) | `src/modules/media/` | ⬜ |

---

## 1. Точка входа и сборка сервера

**Файлы:** `src/index.ts` (bootstrap приложения), `src/socket/index.ts` (сборка
Socket.IO-сервера).

### Назначение

Это «корень» всего бэкенда. Здесь создаётся единый `http.Server`, на который
одновременно навешиваются:

- **Express-приложение** — обслуживает REST API;
- **Socket.IO-сервер** — обслуживает real-time события (сообщения, звонки, presence).

Оба слоя слушают **один и тот же порт** и разделяют один HTTP-сервер — отдельного
процесса для сокетов нет.

### Как поднимается REST-слой (`src/index.ts`)

```
1. import 'dotenv/config'        → подхватываем переменные окружения из .env
2. EventEmitter.defaultMaxListeners = 30
                                 → поднимаем лимит слушателей (много Socket.IO-хендлеров
                                   на одном сокете иначе вызывают warning про memory leak)
3. app = express() + express.json()
                                 → JSON-парсер тела запросов
4. Монтирование роутеров:
     /auth   → modules/auth/auth.routes
     /calls  → modules/calls/calls.routes
     /users  → modules/users/users.routes
     /chats  → modules/chats/chats.routes
5. GET /health                   → { ok: true } — healthcheck (используется в
                                   docker-compose / оркестраторе для проверки живости)
6. httpServer = http.createServer(app)
7. createSocketServer(httpServer) → навешиваем real-time слой на тот же сервер
8. httpServer.listen(config.port) → старт; порт берётся из config (по умолчанию 3000)
```

Важно: `createSocketServer` вызывается **до** `listen`, но получает уже созданный
`httpServer`, поэтому Socket.IO успевает зарегистрировать свои обработчики апгрейда
соединения до того, как сервер начнёт принимать трафик.

### Как поднимается real-time слой (`src/socket/index.ts`)

`createSocketServer(httpServer)` создаёт экземпляр `socket.io` `Server` и возвращает
его. Ключевые части:

**1. CORS.** Разрешены все источники (`origin: '*'`, методы `GET`, `POST`). Это
удобно для разработки; в проде источники стоит ограничить.

**2. Аутентификация рукопожатия (`io.use(...)`).** Каждое подключение обязано
предъявить JWT. Токен ищется в двух местах:

- `socket.handshake.auth.token` — предпочтительный способ (Socket.IO client
  передаёт его в поле `auth`);
- заголовок `Authorization: Bearer <token>` — запасной вариант.

Токен проверяется через `jwt.verify(token, config.jwt.secret)`. Результат
(`JwtPayload = { userId, phone }`) кладётся в `socket.user`. При отсутствии или
невалидности токена соединение отклоняется (`Unauthorized` / `Invalid token`).
Тип `AuthSocket` расширяет стандартный `Socket` полем `user`.

**3. Обработка подключения (`io.on('connection')`).** На каждое установленное
соединение:

- сокет вступает в **комнату с именем `userId`** (`socket.join(userId)`) — это
  адресация «пользователю», чтобы слать события конкретному человеку на все его
  устройства одновременно;
- обновляется **presence** (см. тему 10): счётчик активных сокетов пользователя
  и запись «онлайн» в Redis;
- регистрируются доменные обработчики:
  - `registerCallHandlers(io, authSocket)` — сигналинг звонков (тема 9);
  - `registerChatHandlers(io, authSocket)` — сообщения чата (тема 8).

**4. Учёт нескольких устройств.** In-memory `Map<userId, number>`
(`connectionCount`) считает, сколько сокетов открыто у пользователя. Это позволяет
корректно показывать «онлайн», пока активно хотя бы одно устройство, и слать
`presence:update` (offline) только когда закрылось последнее.

⚠️ `connectionCount` живёт **в памяти процесса** и теряется при рестарте/масштабировании
на несколько инстансов. Долгоживущее состояние presence при этом дублируется в Redis
(см. `presence.service`).

### Presence-события, испускаемые этим модулем

| Событие | Кому | Когда |
|---------|------|-------|
| `presence:snapshot` `{ onlineUserIds }` | только что подключившемуся | сразу при коннекте — снимок тех, кто уже онлайн |
| `presence:update` `{ userId, online: true }` | всем остальным | при подключении **первого** устройства пользователя |
| `presence:update` `{ userId, online: false, lastSeen }` | всем | при отключении **последнего** устройства пользователя |

### Взаимосвязи с другими модулями

```
src/index.ts
 ├─ config            (тема 2)  — порт, JWT-секрет
 ├─ logger            (тема 3)  — стартовый лог
 ├─ modules/*/routes  (темы 6–9) — REST-эндпоинты
 └─ socket/index.ts
      ├─ config              — JWT-секрет для проверки рукопожатия
      ├─ middleware/auth     (тема 6) — тип JwtPayload
      ├─ modules/presence    (тема 10) — setOnline / setOffline
      ├─ modules/calls.socket(тема 9)  — сигналинг звонков
      └─ modules/chats.socket(тема 8)  — обмен сообщениями
```

### Как использовать / расширять

- **Добавить новый REST-модуль:** создать роутер в `src/modules/<name>/` и
  смонтировать его в `src/index.ts` через `app.use('/<name>', <name>Routes)`.
- **Добавить новую группу socket-событий:** написать `register<Name>Handlers(io, socket)`
  и вызвать её в блоке `io.on('connection')` рядом с остальными `register*`.
- **Локальный запуск:** `npm run dev` (watch-режим). Сервер поднимется на
  `config.port`, healthcheck — `GET /health`.
- **Проверка сокет-слоя:** при подключении Socket.IO-клиента обязательно передать
  JWT в `auth: { token }`, иначе рукопожатие будет отклонено.

---
