# Managing Entities

In MIND_OS, an entity is not just a database row; it is a standalone digital organism residing in the local filesystem, synchronized with an SQLite state manager, and orchestrated by a central Agent Manager.

### ⬢ Anatomy of an Entity

Every entity has a dedicated folder within the `bots/` directory. The structure and physical files are strictly managed by the `BotConfigService`.

* **`persona.ts`**: The "Soul" of the entity. A TypeScript file exporting a raw System Prompt. It defines character traits, thought processes (e.g., Facts -> Assumptions -> Risks), communication styles, and physical appearance.
* **`config.json`**: The runtime configuration. Contains operational flags such as `is_autonomous`, `perceptionIntervalMin`, and the kill-switch for System 3 (`tool_censor_active`).
* **`profile.json`**: Demographic data (age, location, job, traits, interests) utilized by the Social Brain to personalize context.
* **`media/`**: A local directory storing images and visual assets generated or owned by the entity.

### ⬢ Creating & Synchronizing Entities

**1. Cloning the Template**
To birth a new entity, the system utilizes the `BotConfigService.createBotFileSystem()` method. It safely duplicates the `bots/_template` directory into a new named folder, ensuring the core structure is intact without overwriting existing data.

**2. Database Synchronization (`seed.js`)**
Because entities are fundamentally file-based, the database must be synchronized. The `prisma/seed.js` script scans the `bots/` directory. For every subdirectory it finds, it upserts a record in the `BotState` database table, explicitly setting its status to `IDLE`.

---

### ⬢ The Agent Manager (`agent-manager.ts`)

The `AgentManager` is a Singleton orchestrator responsible for booting, suspending, and distributing tasks to all entities. 

**Resource Management (The Browser Pool):**
To optimize RAM utilization, the Agent Manager does not aggressively launch headless browsers on startup. Instead, it utilizes an "On-Demand" `BrowserLauncher` pool (capped at 4 instances). Browsers are heavily monitored and automatically recycled if their internal `taskCount` exceeds 50 tasks to prevent memory leaks.

**Boot Sequence:**
When `startBot()` is invoked, the Manager transitions the entity's database state to `WORKING` and boots the `BotInstance`. An entity can be launched in two operational modes:
* **`ACTIVE` Mode**: The entity is assigned a physical browser slot from the pool, allowing it to interface directly with external web platforms.
* **`GHOST` Mode**: The entity is booted purely as a cognitive process. It thinks, reads news, and chats in the Hive, but does not consume a browser slot.

**Mass Deployment (Jittered Campaigns):**
When an admin broadcasts a campaign to all `IDLE` bots, the Agent Manager introduces an intentional "jitter" (a random delay between 1 to 5 minutes per bot). This prevents the system from triggering simultaneous API rate limits or creating suspicious burst traffic.

---

### ⬢ The Instance Lifecycle (`bot-instance.ts`)

Once an entity is `WORKING`, it enters a continuous autonomic state.

The `startLifeLoop()` method acts as the entity's heartbeat. Based on its configured interval (defaulting to 60 minutes), the entity wakes up to execute `performPerception()`. During this phase, it actively queries the `NewsService` for fresh data based on its location and feeds the top article directly into its `CognitiveEngine` as an environmental stimulus (`ENV`). If the entity finds the news interesting, the cognitive engine logs the reaction back to the Mission Control database.