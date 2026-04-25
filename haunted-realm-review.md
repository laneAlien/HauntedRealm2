# Ревью репозитория `laneAlien/HauntedRealm2`

> Fullstack TypeScript-приложение: TON NFT-платформа с deck-building механикой. Frontend: React 18 + Wouter + Tailwind. Backend: Express.js. БД: Drizzle ORM (PostgreSQL). Деплоится на Replit.

---

## 1. Сводка приоритетов

| Приоритет | Что | Где |
|---|---|---|
| 🔴 High | Используется `MemStorage` вместо реальной БД — все данные теряются при перезапуске | `server/storage.ts` |
| 🔴 High | Схема Drizzle определена для PostgreSQL, но не подключена к серверу | `shared/schema.ts`, `server/storage.ts` |
| 🔴 High | Отсутствует README — нет инструкций по запуску, переменным окружения, архитектуре | корень проекта |
| 🟠 Med | TON wallet-аутентификация: нет проверки подписи ton-connect — любой может подделать wallet address | `server/routes.ts` |
| 🟠 Med | `rarity`, `faction` хранятся как `text` без enum/constraint — возможны невалидные значения | `shared/schema.ts` |
| 🟠 Med | Нет миграций (`drizzle-kit generate` не запускался) — схема не применена к БД | `drizzle.config.ts` |
| 🟠 Med | `drizzle.config.ts` присутствует, но `DATABASE_URL` нигде не задан в примере `.env` | `drizzle.config.ts` |
| 🟡 Low | `replit.md` — документация для Replit AI, не для разработчиков | корень проекта |
| 🟡 Low | `attached_assets/` — директория с ресурсами закоммичена без `.gitignore` исключений | `attached_assets/` |
| 🟡 Low | Нет тестов ни для backend-маршрутов, ни для frontend-компонентов | проект |
| 🟡 Low | `components.json` (shadcn/ui) указывает пути, но Tailwind-плагин `animate` может отсутствовать | `components.json` |

---

## 2. Критические проблемы

### 2.1 In-memory хранилище вместо PostgreSQL

**Файл:** `server/storage.ts`

```typescript
export class MemStorage implements IStorage {
  private users: Map<string, User> = new Map();
  private nfts: Map<string, Nft> = new Map();
  private decks: Map<string, Deck> = new Map();
  ...
}
```

Весь слой персистентности — это `Map` в памяти. Все NFT, коллекции, турниры исчезают при каждом рестарте. При этом в `shared/schema.ts` уже определена полная Drizzle-схема для PostgreSQL. Нужно подключить реальную БД:

```typescript
// server/db.ts
import { drizzle } from "drizzle-orm/neon-http";
import { neon } from "@neondatabase/serverless";
import * as schema from "@shared/schema";

const sql = neon(process.env.DATABASE_URL!);
export const db = drizzle(sql, { schema });
```

### 2.2 Отсутствие миграций

`drizzle.config.ts` настроен, но `drizzle-kit generate` и `drizzle-kit push` никогда не запускались — таблицы в PostgreSQL не созданы. Добавить в `package.json`:

```json
"db:push": "drizzle-kit push",
"db:generate": "drizzle-kit generate",
"db:studio": "drizzle-kit studio"
```

### 2.3 Отсутствие проверки TON-подписи

TON Connect отправляет proof при подключении кошелька. Без верификации `ton_proof` любой пользователь может отправить произвольный `walletAddress` и войти от имени другого аккаунта. Необходима верификация подписи через `@ton/ton` SDK.

---

## 3. Серьёзные замечания

### 3.1 Отсутствие enum для rarity и faction

```typescript
rarity: text("rarity").notNull(), // "Common", "Rare", "Epic", "Legendary" — не ограничено
faction: text("faction"),          // "Shadow Realm", "Moonlight Court"...
```

Заменить на `pgEnum`:
```typescript
export const rarityEnum = pgEnum("rarity", ["Common", "Rare", "Epic", "Legendary"]);
```

### 3.2 Нет `.env.example`

Нет примера переменных окружения. Минимально необходимо:
```
DATABASE_URL=postgresql://...
NODE_ENV=development
```

---

## 4. Качество кода

### 4.1 `replit.md` вместо README.md

Файл `replit.md` описывает архитектуру для Replit AI, но не для разработчиков. Нужен отдельный `README.md` с инструкцией по локальному запуску.

### 4.2 `attached_assets/` в репозитории

Директория для артефактов Replit AI не должна быть в репозитории. Добавить в `.gitignore`:
```
attached_assets/
```

---

## 5. Положительные стороны

- Хорошо определена `IStorage` interface — легко переключиться на реальную БД
- Drizzle-схема детально проработана с правильными типами и связями
- Разделение `client/`, `server/`, `shared/` — правильная структура monorepo
- Использование Zod для валидации через `drizzle-zod` — хорошая практика

---

## 6. Чек-лист правок

- [ ] Подключить реальную PostgreSQL через Drizzle вместо MemStorage
- [ ] Запустить `drizzle-kit push` для создания таблиц
- [ ] Добавить верификацию TON proof при аутентификации
- [ ] Заменить `text` на `pgEnum` для rarity и faction
- [ ] Создать `.env.example` с необходимыми переменными
- [ ] Написать `README.md`
- [ ] Добавить `attached_assets/` в `.gitignore`
- [ ] Добавить скрипты `db:push`, `db:generate` в `package.json`
