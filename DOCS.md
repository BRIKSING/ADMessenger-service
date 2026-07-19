# DOCS — Техническая документация бекенда ADMessenger

Этот документ описывает **внутреннее устройство бекенда** ADMessenger по модулям:
что делает модуль, как он связан с другими модулями и как им пользоваться из кода.

> В отличие от `README.md` (деплой, переменные окружения, статус фич), здесь
> разбирается **код**: точки входа модулей, их публичный интерфейс и зависимости.
> Документация ведётся поэтапно — по одному модулю за раз.

## Оглавление / статус документирования

Темы сформированы по модулям репозитория. Отмеченные (`[x]`) — уже расписаны.

- [x] 1. Конфигурация — `src/config`
- [ ] 2. Логирование — `src/logger.ts`
- [ ] 3. Prisma-клиент и схема БД — `src/prisma`, `prisma/schema.prisma`
- [ ] 4. Redis-клиент — `src/redis`
- [ ] 5. Аутентификация — `src/middleware/auth.ts`, `src/modules/auth`
- [ ] 6. Socket.IO-сервер — `src/socket`
- [ ] 7. Пользователи — `src/modules/users`
- [ ] 8. Чаты и сообщения — `src/modules/chats`
- [ ] 9. Звонки и WebRTC-сигналинг — `src/modules/calls`
- [ ] 10. Присутствие (online/offline) — `src/modules/presence`
- [ ] 11. Push-уведомления — `src/modules/notifications`
- [ ] 12. Медиа (заглушка) — `src/modules/media`

---

## 1. Конфигурация — `src/config`

### Назначение

Модуль конфигурации — это **единственная точка чтения переменных окружения** в
приложении. Он читает `process.env`, приводит значения к нужным типам, подставляет
значения по умолчанию и экспортирует один неизменяемый объект `config`, который
используют все остальные модули.

Такой подход даёт три вещи:

1. **Типобезопасность** — `config.port` это `number`, а не `string | undefined`.
2. **Единые дефолты** — значения по умолчанию заданы в одном месте, а не разбросаны
   по коду через `process.env.X || '...'`.
3. **Явные зависимости** — по импортам `config` сразу видно, какой модуль от каких
   настроек зависит.

### Расположение и точка входа

| Файл | Роль |
|------|------|
| `src/config/index.ts` | Единственный файл модуля. Экспортирует `config`. |

Первой строкой файл выполняет `import 'dotenv/config'`, поэтому переменные из `.env`
подхватываются автоматически при импорте модуля — отдельно вызывать `dotenv.config()`
не нужно.

### Публичный интерфейс

Экспортируется один именованный объект:

```ts
import { config } from '../config';
```

Структура объекта и источники значений:

| Путь | Тип | ENV-переменная | Значение по умолчанию |
|------|-----|----------------|-----------------------|
| `config.port` | `number` | `PORT` | `3000` |
| `config.jwt.secret` | `string` | `JWT_SECRET` | `'dev-secret-change-in-production'` |
| `config.jwt.accessTtl` | `string` | `JWT_ACCESS_TTL` | `'15m'` |
| `config.jwt.refreshTtl` | `string` | `JWT_REFRESH_TTL` | `'30d'` |
| `config.database.url` | `string` | `DATABASE_URL` | `''` |
| `config.redis.url` | `string` | `REDIS_URL` | `'redis://localhost:6379'` |
| `config.apns.keyPath` | `string` | `APNS_KEY_PATH` | `''` |
| `config.apns.keyId` | `string` | `APNS_KEY_ID` | `''` |
| `config.apns.teamId` | `string` | `APNS_TEAM_ID` | `''` |
| `config.apns.bundleId` | `string` | `APNS_BUNDLE_ID` | `''` |
| `config.apns.production` | `boolean` | `NODE_ENV` | `false` (`true`, если `NODE_ENV === 'production'`) |
| `config.turn.server` | `string` | `TURN_SERVER` | `''` |
| `config.turn.secret` | `string` | `TURN_SECRET` | `''` |
| `config.turn.ttl` | `number` | `TURN_TTL` | `3600` (секунд) |

### Взаимосвязи с другими модулями

`config` — это **корень дерева зависимостей**: он ни от чего внутри проекта не зависит
(только от `dotenv`), но от него зависят почти все модули.

| Модуль-потребитель | Что берёт из `config` | Зачем |
|--------------------|-----------------------|-------|
| `src/index.ts` | `config.port` | Порт, на котором слушает HTTP-сервер |
| `src/middleware/auth.ts` | `config.jwt.secret`, `config.jwt.accessTtl` | Подпись и проверка JWT |
| `src/socket/index.ts` | `config.jwt.secret` | Проверка токена в handshake Socket.IO |
| `src/redis/client.ts` | `config.redis.url` | Строка подключения к Redis |
| `src/modules/calls/*` | `config.turn.*` | Генерация временных TURN-credentials (HMAC) |
| `src/modules/notifications/*` | `config.apns.*` | Инициализация APNs-провайдера |

> **Исключение — Prisma.** `src/prisma/client.ts` читает `process.env.DATABASE_URL`
> напрямую (чтобы дописать к строке параметры пула `connection_limit` и
> `pool_timeout`), а не через `config.database.url`. При изменении способа получения
> `DATABASE_URL` нужно помнить про оба места.

### Как использовать

**Прочитать настройку:**

```ts
import { config } from '../config';

httpServer.listen(config.port, () => { /* ... */ });
```

**Добавить новую настройку** (пошагово):

1. Добавить поле в объект `config` в `src/config/index.ts`, прочитав из `process.env`
   и задав дефолт/приведение типа:
   ```ts
   rateLimit: {
     maxOtpPerHour: Number(process.env.OTP_MAX_PER_HOUR) || 3,
   },
   ```
2. Добавить переменную в `.env.example` с комментарием — это контракт для деплоя.
3. При необходимости описать её в таблице переменных в `README.md`.
4. Использовать через `config.rateLimit.maxOtpPerHour`, **не** обращаясь к
   `process.env` в бизнес-коде.

### Замечания и подводные камни

- **Секрет по умолчанию небезопасен.** `config.jwt.secret` падает на
  `'dev-secret-change-in-production'`, если `JWT_SECRET` не задан. Это удобно локально,
  но на проде переменная **обязана** быть выставлена — иначе токены можно подделать.
- **Числа приводятся явно.** `PORT`, `TURN_TTL` оборачиваются в `Number(...)`, потому
  что `process.env.*` всегда строка. При добавлении числовых настроек делайте так же.
- **Пустая строка ≠ «не задано».** Дефолты для необязательных секций (APNs, TURN) —
  пустые строки. Модули-потребители должны сами проверять заполненность перед
  использованием (например, APNs не инициализируется без `keyPath`).
- **TTL в разных единицах.** `jwt.accessTtl` — строка в формате `jsonwebtoken`
  (`'15m'`), а `turn.ttl` — число секунд. Это не опечатка, а разные API-контракты.
