# DOCS.md — Документация бекенда ADMessenger-service

Технический справочник по бекенд-модулям сервиса семейного мессенджера.
Стек: **Node.js + TypeScript**, **Express** (REST), **Socket.IO** (real-time),
**Prisma + PostgreSQL** (данные), **Redis** (presence/кэш), **APNs** (пуш-уведомления).

Документ ведётся по темам-модулям. Каждый прогон технического писателя берёт
**первую нерасписанную тему** из оглавления и подробно её документирует.

---

## Оглавление (темы по модулям)

Статусы: ✅ — расписано, ⬜ — ожидает документирования.

| # | Тема | Расположение в коде | Статус |
|---|------|---------------------|--------|
| 1 | Аутентификация и авторизация | `src/middleware/auth.ts`, `src/modules/auth/`, `src/config/` | ✅ |
| 2 | Точка входа и HTTP-сервер | `src/index.ts` | ⬜ |
| 3 | Слой Socket.IO и presence | `src/socket/`, `src/modules/presence/` | ⬜ |
| 4 | Пользователи (контакты, поиск, блокировки) | `src/modules/users/` | ⬜ |
| 5 | Чаты и сообщения | `src/modules/chats/` | ⬜ |
| 6 | Звонки и WebRTC-сигналинг | `src/modules/calls/` | ⬜ |
| 7 | Push-уведомления (APNs) | `src/modules/notifications/` | ⬜ |
| 8 | Хранилища: Prisma и Redis | `src/prisma/`, `src/redis/` | ⬜ |
| 9 | Схема БД | `prisma/schema.prisma`, `prisma/migrations/` | ⬜ |

> Медиа (`src/modules/media/`) — пока заглушка, документируется после реализации.

---

## 1. Аутентификация и авторизация

### 1.1. Назначение

Модуль отвечает за вход пользователя в систему и защиту эндпоинтов. Реализована
**JWT-авторизация по access-токену** без refresh-токенов и без OTP/SMS-подтверждения
(упрощённая схема для текущего этапа разработки). Один и тот же механизм проверки
токена используется и в REST-слое (Express middleware), и при рукопожатии Socket.IO.

Модуль состоит из трёх частей:

| Файл | Роль |
|------|------|
| `src/config/index.ts` | Секрет и TTL токенов, читаются из переменных окружения |
| `src/middleware/auth.ts` | Выпуск и проверка токенов, Express-middleware `requireAuth` |
| `src/modules/auth/auth.routes.ts` | REST-эндпоинты `POST /auth/login` и `GET /auth/me` |

### 1.2. Формат токена

Payload токена описан интерфейсом `JwtPayload` (`src/middleware/auth.ts`):

```ts
interface JwtPayload {
  userId: string; // User.id (uuid)
  phone: string;  // телефон в формате +7XXXXXXXXXX
}
```

Токен подписывается секретом `config.jwt.secret` и живёт `config.jwt.accessTtl`
(по умолчанию **15 минут**). Значения берутся из окружения:

```
JWT_SECRET=...            # обязателен в проде (дефолт 'dev-secret-change-in-production')
JWT_ACCESS_TTL=15m        # TTL access-токена
JWT_REFRESH_TTL=30d       # зарезервировано, refresh пока не реализован
```

> ⚠️ В проде обязательно задавайте `JWT_SECRET`. Дефолтное значение небезопасно и
> предназначено только для локальной разработки.

### 1.3. Публичный API модуля

Файл `src/middleware/auth.ts` экспортирует две функции:

```ts
// Подписать access-токен для пользователя.
signAccessToken(payload: JwtPayload): string

// Express-middleware: проверяет заголовок Authorization: Bearer <token>.
// При успехе кладёт payload в req.user и вызывает next().
// При ошибке отвечает 401 и прерывает цепочку.
requireAuth(req, res, next): void
```

Дополнительно модуль расширяет тип `Express.Request`, добавляя поле `user: JwtPayload`,
поэтому в любом защищённом обработчике `req.user.userId` доступен без приведения типов.

### 1.4. REST-эндпоинты

#### `POST /auth/login` — вход / автосоздание пользователя

Тело запроса валидируется через `zod`:

```jsonc
{
  "phone": "+79991234567",   // обязателен, строго ^\+7\d{10}$
  "displayName": "Мама"      // необязателен, 1..64 символа
}
```

Логика:
1. Ищем пользователя по `phone`.
2. Если не найден — **создаём автоматически** (`displayName` берётся из тела запроса
   либо подставляется телефон). OTP/SMS-верификации нет.
3. Выпускаем access-токен и возвращаем его вместе с профилем.

Ответ `200`:

```jsonc
{
  "accessToken": "eyJhbGciOi...",
  "user": { "id": "uuid", "phone": "+79991234567", "displayName": "Мама" }
}
```

Ответ `400` — если тело не прошло валидацию (`parsed.error.flatten()` в поле `error`).

#### `GET /auth/me` — текущий профиль

Защищён `requireAuth`. Возвращает полную запись `User` по `req.user.userId`.
`404`, если пользователь не найден (например, удалён после выпуска токена).

### 1.5. Авторизация в Socket.IO

Рукопожатие Socket.IO использует тот же секрет и тот же `JwtPayload`
(см. `src/socket/index.ts`). Токен передаётся клиентом одним из двух способов:

```ts
// вариант A — через auth-объект (предпочтительно)
io('/', { auth: { token: accessToken } });

// вариант B — через заголовок
io('/', { extraHeaders: { Authorization: `Bearer ${accessToken}` } });
```

`io.use(...)` проверяет токен и кладёт декодированный payload в `socket.user`.
Невалидный/отсутствующий токен приводит к отказу в подключении
(`Error('Unauthorized')` / `Error('Invalid token')`).

### 1.6. Взаимосвязи с другими модулями

- **`config`** — источник секрета и TTL; меняется только через переменные окружения.
- **`prisma`** — `auth.routes.ts` читает/создаёт записи `User`.
- **Все защищённые REST-модули** (`users`, `chats`, `calls`) монтируют `requireAuth`
  перед своими обработчиками и полагаются на `req.user`.
- **`socket`** — переиспользует `JwtPayload` и секрет для аутентификации сокет-соединений;
  все сокет-хендлеры (`calls.socket`, `chats.socket`, presence) доверяют `socket.user`.

### 1.7. Как использовать (примеры)

Защитить новый REST-маршрут:

```ts
import { requireAuth } from '../../middleware/auth';

router.get('/secret', requireAuth, (req, res) => {
  res.json({ me: req.user.userId }); // req.user гарантированно заполнен
});
```

Выпустить токен вручную (например, в служебном скрипте):

```ts
import { signAccessToken } from '../middleware/auth';

const token = signAccessToken({ userId: user.id, phone: user.phone });
```

### 1.8. Ограничения и TODO

- Нет refresh-токенов — после истечения 15 минут клиент повторяет `POST /auth/login`.
- Нет OTP/SMS-верификации: вход по номеру создаёт пользователя без подтверждения владения.
- Нет отзыва токенов (logout только на клиенте: удаление токена).
- `JWT_REFRESH_TTL` присутствует в конфиге, но пока не задействован.
