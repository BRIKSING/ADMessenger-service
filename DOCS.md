# DOCS — Техническая документация бекенда ADMessenger-service

Документация по модулям бекенда семейного мессенджера **ADMessenger-service**
(Node.js + TypeScript, Express + Socket.IO, PostgreSQL/Prisma, Redis).

Документ пополняется по одному модулю за раз. Ниже — список тем; отмеченные
галочкой уже расписаны, остальные ждут своей очереди.

## Оглавление / статус тем

- [x] 1. Точка входа и сборка сервера (`src/index.ts`, `src/socket/index.ts`)
- [ ] 2. Конфигурация (`src/config/index.ts`)
- [ ] 3. Логирование (`src/logger.ts`)
- [ ] 4. Аутентификация (`src/middleware/auth.ts`, `src/modules/auth/`)
- [ ] 5. Пользователи и контакты (`src/modules/users/`)
- [ ] 6. Чаты и сообщения (`src/modules/chats/`)
- [ ] 7. Звонки и WebRTC-сигналинг (`src/modules/calls/`)
- [ ] 8. Presence — статусы онлайн/оффлайн (`src/modules/presence/`)
- [ ] 9. Push-уведомления (`src/modules/notifications/`)
- [ ] 10. Медиа (`src/modules/media/` — заглушка)
- [ ] 11. База данных и Prisma (`prisma/`, `src/prisma/`)
- [ ] 12. Redis (`src/redis/`)
- [ ] 13. Инфраструктура и запуск (Docker Compose, переменные окружения)

---

## 1. Точка входа и сборка сервера

**Файлы:** `src/index.ts`, `src/socket/index.ts`
**Связанные модули:** конфигурация (`src/config`), логирование (`src/logger`),
аутентификация (`src/middleware/auth`), presence (`src/modules/presence`),
все REST- и socket-модули (`auth`, `users`, `chats`, `calls`).

### Что это за модуль

Точка входа — это «корень» приложения, который собирает все части бекенда в один
процесс. Особенность архитектуры: **REST API (Express) и реал-тайм-слой (Socket.IO)
живут на одном и том же HTTP-сервере**, а значит слушают один порт. Отдельного
процесса под сокеты нет.

Модуль решает три задачи:

1. Поднять Express-приложение и смонтировать REST-роуты модулей.
2. Обернуть Express в нативный `http.Server` (нужно, чтобы к тому же серверу
   можно было «прицепить» Socket.IO).
3. Инициализировать Socket.IO поверх этого же HTTP-сервера, настроить
   аутентификацию рукопожатия и подключить обработчики событий из модулей.

### Как устроен `src/index.ts`

Порядок действий в файле важен и читается сверху вниз:

```ts
import 'dotenv/config';                       // 1. подхватываем .env до всего остального
import { EventEmitter } from 'events';
EventEmitter.defaultMaxListeners = 30;        // 2. поднимаем лимит слушателей

const app = express();
app.use(express.json());                      // 3. JSON-парсер тела запроса

app.use('/auth',  authRoutes);                // 4. REST-модули по префиксам
app.use('/calls', callsRoutes);
app.use('/users', usersRoutes);
app.use('/chats', chatsRoutes);

app.get('/health', (_req, res) => res.json({ ok: true }));   // 5. healthcheck

const httpServer = http.createServer(app);    // 6. общий HTTP-сервер
createSocketServer(httpServer);               // 7. Socket.IO поверх него

httpServer.listen(config.port, () => { ... }); // 8. старт на config.port
```

Пояснения к неочевидным местам:

- **`import 'dotenv/config'` первой строкой.** Переменные окружения должны быть
  загружены раньше, чем импортируется `./config` (который их читает). Поэтому
  импорт стоит самым первым — до любых модулей приложения.
- **`EventEmitter.defaultMaxListeners = 30`.** Socket.IO и БД-клиент навешивают
  много слушателей на один процесс. Значение по умолчанию (10) вызывает
  предупреждение `MaxListenersExceededWarning`; лимит поднят, чтобы шум в логах
  не мешал.
- **Префиксы роутов.** Каждый REST-модуль экспортирует Express-`Router` по
  умолчанию и монтируется на свой префикс. Чтобы добавить новый REST-модуль,
  достаточно создать `*.routes.ts` с `export default router` и добавить одну
  строку `app.use('/<prefix>', <router>)`.
- **`/health`.** Единственный роут, объявленный прямо в точке входа (не в модуле).
  Используется healthcheck'ами (Docker/оркестратор) — отвечает `{ ok: true }`
  без обращения к БД.
- **Разделение `app` и `httpServer`.** `app.listen()` создал бы собственный
  HTTP-сервер, к которому Socket.IO уже не прицепить. Поэтому сервер создаётся
  явно через `http.createServer(app)`, и один и тот же объект передаётся и в
  `listen()`, и в `createSocketServer()`.

### Как устроен `src/socket/index.ts`

`createSocketServer(httpServer)` создаёт экземпляр `socket.io#Server`, привязанный
к переданному HTTP-серверу, и возвращает его. Внутри — три слоя.

**1. CORS.** Разрешены все источники (`origin: '*'`, методы `GET`/`POST`). Это
удобно для разработки; для продакшена origin стоит ограничить.

**2. Middleware аутентификации рукопожатия (`io.use`).** Токен ищется в двух
местах — так же, как это описано для REST:

```ts
const token =
  (socket.handshake.auth as Record<string, string>).token ||
  (socket.handshake.headers.authorization as string | undefined)?.replace('Bearer ', '');
```

Токен проверяется через `jwt.verify(token, config.jwt.secret)`. При успехе
распарсенный `JwtPayload` (`{ userId, phone }`) кладётся в `socket.user`, и дальше
любой обработчик может считать пользователя авторизованным. При отсутствии или
невалидности токена соединение отклоняется (`next(new Error(...))`). Тип
`AuthSocket` (наследник `Socket` с обязательным полем `user`) экспортируется из
этого файла — его импортируют обработчики модулей.

**3. Обработчик `connection`.** На каждое новое соединение:

- Сокет входит в комнату с именем `userId` (`socket.join(userId)`). Это ключевой
  приём адресации: чтобы отправить событие конкретному пользователю на все его
  устройства, достаточно `io.to(userId).emit(...)`. Так работают и звонки, и чаты,
  и presence.
- Ведётся **счётчик активных сокетов на пользователя** — `Map<userId, count>`
  (`connectionCount`). Он нужен для поддержки нескольких устройств: presence
  «онлайн» выставляется при первом сокете, а «оффлайн» — только когда закрылся
  последний.
- Новому клиенту сразу отправляется снимок присутствия `presence:snapshot`
  (список уже онлайн-пользователей), а остальным — `presence:update`
  (`online: true`), но **только при первом устройстве** пользователя.
- На `disconnect` счётчик уменьшается; при обнулении вызывается
  `presence.setOffline(userId)` и всем рассылается `presence:update`
  (`online: false, lastSeen`).
- В конце подключаются доменные обработчики:
  `registerCallHandlers(io, authSocket)` и `registerChatHandlers(io, authSocket)`.

### Взаимосвязи с другими модулями

| Зависимость | Зачем |
|-------------|-------|
| `src/config` | порт сервера (`config.port`), секрет JWT (`config.jwt.secret`) |
| `src/middleware/auth` | тип `JwtPayload`, единый формат полезной нагрузки токена |
| `src/logger` | логирование старта сервера и событий presence |
| `src/modules/presence` | `setOnline`/`setOffline` при подключении/отключении сокета |
| `src/modules/*/*.routes` | REST-роутеры, монтируемые в Express |
| `src/modules/*/*.socket` | функции-регистраторы socket-обработчиков (`registerCallHandlers`, `registerChatHandlers`) |

**Важно про состояние.** `connectionCount` хранится в памяти процесса и **теряется
при рестарте**. Он не разделяется между несколькими инстансами сервиса — при
горизонтальном масштабировании счётчик у каждого инстанса свой. Для мульти-инстанс
presence потребуется адаптер Socket.IO (Redis) и общий источник истины (см. тему
про presence/Redis).

### Как использовать / расширять

**Добавить REST-модуль:**

1. Создать `src/modules/<name>/<name>.routes.ts` с `const router = Router(); ... export default router;`.
2. В `src/index.ts` добавить импорт и `app.use('/<name>', <name>Routes)`.

**Добавить socket-модуль:**

1. Создать `src/modules/<name>/<name>.socket.ts` с функцией
   `export function register<Name>Handlers(io: Server, socket: AuthSocket) { ... }`.
2. В `src/socket/index.ts` внутри обработчика `connection` вызвать
   `register<Name>Handlers(io, authSocket)`.

**Обратиться к текущему пользователю в обработчике:** он всегда доступен как
`socket.user` (`AuthSocket`) — дополнительной проверки токена в самих обработчиках
не требуется, её уже сделал `io.use`.

**Локальный запуск:** `npm run dev` (watch-режим) или `npm run build && npm start`.
Сервер поднимется на `config.port` (по умолчанию `3000`), REST — по префиксам выше,
Socket.IO — на том же порту.
