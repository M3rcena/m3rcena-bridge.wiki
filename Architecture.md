# 🏗️ Architecture & Storage Adapters

This document details the internal design, session lifecycle, WebSocket protocol, and database storage adapters of **`@m3rcena/bridge`**.

---

## 🏛️ System Architecture

`@m3rcena/bridge` operates as a central gateway connecting Discord bot processes to web dashboards, REST APIs, and external microservices.

```text
 ┌─────────────────────────────────────────────────────────────┐
 │                      Discord Bot Server                     │
 │  ┌───────────────────────┐       ┌───────────────────────┐  │
 │  │     @m3rcena/weky     │       │     @m3rcena/eco      │  │
 │  └───────────┬───────────┘       └───────────┬───────────┘  │
 │              │ bridge.use()                  │ bridge.use() │
 │              ▼                               ▼              │
 │ ┌─────────────────────────────────────────────────────────┐ │
 │ │                      M3rcenaBridge                      │ │
 │ │   • Action Router   • Presence Scope   • Storage        │ │
 │ └────────────────────────────┬────────────────────────────┘ │
 │                              │                              │
 │ ┌────────────────────────────▼────────────────────────────┐ │
 │ │                       BridgeServer                      │ │
 │ │        HTTP REST Endpoints  |  WebSocket Gateway        │ │
 │ └────────────────────────────┬────────────────────────────┘ │
 └──────────────────────────────┼──────────────────────────────┘
                                │
                    WebSocket / REST Traffic
                                │
                                ▼
 ┌─────────────────────────────────────────────────────────────┐
 │                   Web Dashboard (Browser)                   │
 │                React / Next.js / Vue / Svelte               │
 │                   @m3rcena/bridge/client                    │
 └─────────────────────────────────────────────────────────────┘
```

---

## ⚙️ `BridgeOptions` Reference

```typescript
import { M3rcenaBridge } from "@m3rcena/bridge";

const bridge = new M3rcenaBridge({
  database: "sqlite",
  autoCleanEndedSessions: false,
  sessionTimeoutMs: 30 * 60 * 1000,
  requireOnlinePresenceForAudio: false,
  notifyUpdates: true,
});
```

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `database` | `BridgeDatabaseConfig` | `"memory"` | Database storage mode: `"sqlite"`, `"prisma"`, `"json"`, or configuration object. |
| `storage` | `BridgeStorageAdapter` | `MemoryStorageAdapter` | Custom storage adapter instance. |
| `autoCleanEndedSessions` | `boolean` | `false` | Automatically purge ended sessions (`isEnded: true`) from storage. |
| `sessionTimeoutMs` | `number` | `1800000` (30m) | Inactivity period before sessions are expired. |
| `requireOnlinePresenceForAudio` | `boolean` | `false` | Dispatches audio cues only to users who are online on the dashboard. |
| `notifyUpdates` | `boolean` | `true` | Log styled terminal update notification box on startup. |

---

## 💾 Database Handlers & Storage Architecture

`@m3rcena/bridge` supports in-memory, native SQLite, Prisma ORM, and JSON storage:

```typescript
export type BridgeDatabaseConfig =
  | "sqlite"
  | "memory"
  | "json"
  | { type: "sqlite"; path?: string }
  | { type: "prisma"; client: any; model?: string; autoMigrate?: boolean }
  | { type: "json"; path?: string }
  | { type: "memory" };
```

---

### 1. Built-in Native SQLite (`node:sqlite`) (Zero-Dependency)
Node.js 22+ native SQLite engine with WAL mode and indexing:

```typescript
import { M3rcenaBridge } from "@m3rcena/bridge";

const bridge = new M3rcenaBridge({
  database: "sqlite", // Automatically initializes ./bridge.sqlite
  // Or with custom path:
  database: {
    type: "sqlite",
    path: "./data/bridge.sqlite",
  },
});
```

---

### 2. Built-in Prisma ORM Integration (`PrismaBridgeStorage`)
Pass your existing `PrismaClient` instance. If your database hasn't compiled models yet, `@m3rcena/bridge` automatically creates the tables and executes queries seamlessly:

```typescript
import { PrismaClient } from "@prisma/client";
import { M3rcenaBridge, applyPrismaBridgeModel } from "@m3rcena/bridge";

const prisma = new PrismaClient();

// Optional: Programmatically append Bridge models to schema.prisma
applyPrismaBridgeModel();

const bridge = new M3rcenaBridge({
  database: {
    type: "prisma",
    client: prisma,
    autoMigrate: true, // Auto-creates tables if missing
  },
});
```

---

### 3. Manual Prisma Migration Tables

If you prefer to manage database schemas manually or with `npx prisma migrate dev`, use the schema snippet below:

#### Prisma Schema (`schema.prisma`):
```prisma
model BridgeSession {
  id        String   @id
  module    String?
  state     String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model BridgeKeyValue {
  key       String   @id
  value     String
  updatedAt DateTime @updatedAt
}
```

#### PostgreSQL DDL SQL:
```sql
CREATE TABLE IF NOT EXISTS "BridgeSession" (
  "id" VARCHAR(191) PRIMARY KEY,
  "module" VARCHAR(191),
  "state" TEXT NOT NULL,
  "createdAt" TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  "updatedAt" TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS "BridgeKeyValue" (
  "key" VARCHAR(191) PRIMARY KEY,
  "value" TEXT NOT NULL,
  "updatedAt" TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_bridge_sessions_module ON "BridgeSession" ("module");
```

#### MySQL DDL SQL:
```sql
CREATE TABLE IF NOT EXISTS `BridgeSession` (
  `id` VARCHAR(191) PRIMARY KEY,
  `module` VARCHAR(191),
  `state` LONGTEXT NOT NULL,
  `createdAt` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  INDEX idx_bridge_sessions_module (`module`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE IF NOT EXISTS `BridgeKeyValue` (
  `key` VARCHAR(191) PRIMARY KEY,
  `value` LONGTEXT NOT NULL,
  `updatedAt` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### SQLite DDL SQL:
```sql
CREATE TABLE IF NOT EXISTS bridge_sessions (
  id TEXT PRIMARY KEY,
  module TEXT,
  state TEXT NOT NULL,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);

CREATE TABLE IF NOT EXISTS bridge_data (
  key TEXT PRIMARY KEY,
  value TEXT NOT NULL,
  updated_at INTEGER NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_bridge_sessions_module ON bridge_sessions (module);
```

---

### 4. Built-in `JsonFileStorageAdapter`
```typescript
import { M3rcenaBridge } from "@m3rcena/bridge";

const bridge = new M3rcenaBridge({
  database: "json", // Defaults to ./bridge-data.json
  // Or:
  database: {
    type: "json",
    path: "./data/bridge.json",
  },
});
```

---

### 5. Custom Database Adapters (`BridgeStorageAdapter`)
Implement `BridgeStorageAdapter` for Redis or MongoDB:

```typescript
import { BridgeStorageAdapter, BridgeSession } from "@m3rcena/bridge";

export class RedisBridgeStorage implements BridgeStorageAdapter {
  constructor(private redis: any) {}

  async getSession(id: string): Promise<BridgeSession | null> {
    const raw = await this.redis.get(`bridge:session:${id}`);
    return raw ? JSON.parse(raw) : null;
  }

  async saveSession(session: BridgeSession): Promise<void> {
    await this.redis.set(`bridge:session:${session.id}`, JSON.stringify(session), "EX", 3600);
  }

  async removeSession(id: string): Promise<void> {
    await this.redis.del(`bridge:session:${id}`);
  }

  async getAllSessions(): Promise<BridgeSession[]> {
    return [];
  }

  async saveData(key: string, value: any): Promise<void> {
    await this.redis.set(`bridge:kv:${key}`, JSON.stringify(value));
  }

  async getData(key: string): Promise<any> {
    const raw = await this.redis.get(`bridge:kv:${key}`);
    return raw ? JSON.parse(raw) : null;
  }
}
```
