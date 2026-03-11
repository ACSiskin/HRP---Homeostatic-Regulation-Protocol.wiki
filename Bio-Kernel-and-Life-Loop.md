# Core Services Execution Logic

This section provides a detailed technical breakdown of the primary services driving the MIND_OS architecture. It is intended for developers modifying the entity execution flow or database interactions.

### ⬢ `src/core/services/life-loop.ts`

The `LifeLoopService` acts as the central daemon for entity execution. It manages the asynchronous `setInterval` loops that dictate when an entity perceives its environment and takes action.

**Key Methods:**
* **`startLoop(botName: string)`**: Initializes the biological clock. It retrieves the `perception_interval` (defaulting to 60 minutes) from the bot's runtime configuration. It immediately invokes `executeTick` and establishes the ongoing interval loop, storing the reference in `activeLoops` memory.
* **`executeTick(botName: string)`**: The core execution pipeline. 
    1. **Configuration Checks:** Validates if `is_autonomous` is true. If `humanized_hours` is active, it halts execution if the server time is between 23:00 and 07:00.
    2. **State Retrieval:** Loads the entity's `MentalState` via `MonitoringService` and current `Drives` via `DrivesManager`.
    3. **Bio-Guard Interception:** If energy is $< 15$, it broadcasts a critical memory consolidation message to the Hive, triggers `BioRhythmService.executeSleepCycle()`, forces energy back to $100$, saves the state, and aborts the rest of the tick.
    4. **Action Routing:** If Curiosity $> 0.5$ and Energy $> 20$, the tick instantiates `SystemTwo`. It generates a mocked `SystemOneDecision` to stimulate an internal drive for exploration, prompting System 2 to plan an action.
    5. **Tool Execution Engine:** Reads the `toolPayload` from System 2. It utilizes `MCPManager` to load the requested tool. Currently, only the `REST_API` protocol is supported. It parses `customHeaders`, executes a `POST` request, and broadcasts the result (or error) to the Hive Mind.
    6. **Metabolic Drain:** Subtracts the `energyCost` of the used tool from the entity's energy pool and updates the database.

### ⬢ `src/core/services/bio-rhythm-service.ts`

This service handles large-scale state transformations, primarily digital sleep and persona evolution. It dynamically selects the AI provider (Grok or OpenAI) based on the bot's configuration.

**Key Methods:**
* **`executeSleepCycle(botName: string)`**: A sequence of asynchronous memory operations triggered during extreme fatigue. It strictly executes:
    1. `KnowledgeManager.consolidate()`: Extracts facts from short-term memory.
    2. `NarrativeEngine.generateDailyChapter()`: Compresses episodic data into a narrative chapter.
    3. `evolvePersona()`: Updates the core prompt.
    4. State Reset: Sets energy and attention to $100$ and flushes `shortTermMemory`.
* **`evolvePersona(botName: string, brain: CognitiveEngine)`**: Reads the current `bots/{botName}/persona.ts` file. It feeds the existing prompt and recent short-term memories into the LLM, instructing it to act as a "Soul Engineer" to rewrite the system prompt based on new experiences. It physically overwrites the `.ts` file on the disk.
* **`seedEgo(botName: string)`**: Used during initial entity creation. It parses a raw persona text prompt through the LLM, expecting a JSON response containing initial parameters for `drives`, `mood`, and `temperament`.

### ⬢ `src/core/brain/drives-manager.ts`

A direct SQLite interface for managing the raw biological vectors. It isolates the psychological state from the general bot configuration.

**Key Mechanics:**
* **Database Initialization:** Creates two distinct tables (`drives` and `temperament`) ensuring only a single row (`id = 1`) exists per entity database.
* **Normalization (`updateDrives`)**: Protects the mathematical bounds of the cognitive engine. When updating vectors, it actively clamps values to ensure they do not break the architecture logic:
    * Standard drives (Curiosity, Safety, Affiliation, Dominance, Libido) are strictly clamped between $0.0$ and $1.0$.
    * Energy is strictly clamped between $0.0$ and $100.0$.
* **Temperament Persistence**: Stores static multipliers (Sensitivity, Reactivity, Sociability, LibidoScale, AnalyticalLeaning) that are used by other systems to calculate the volatility of the dynamic drives.