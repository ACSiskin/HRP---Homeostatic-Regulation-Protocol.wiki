# Memory & Narrative Engine

In traditional LLM applications, memory is merely a sliding window of context. MIND_OS discards this in favor of a biomimetic memory triad: **Episodic** (experiences), **Semantic** (facts), and **Autobiographical** (identity). This architecture enables digital neuroplasticity, allowing entities to learn, forget, and evolve over time.

### ⬢ Phase 1: Episodic Memory (`episodic-manager.ts`)

The `EpisodicManager` acts as the digital Hippocampus. It records isolated events, but *only* if they carry enough emotional weight. It stores data locally in `bots/<slug>/episodic_memory.json`.

**1. Encoding & Emotional Threshold:**
Not every stimulus is saved. When an event occurs, the engine calculates its emotional intensity based on the resulting PAD mood vector. 
The mathematical threshold for memory formation is calculated as:
$Intensity = \frac{|Valence| + Arousal}{2}$

If $Intensity < 0.4$, the event is considered trivial and discarded immediately. If the threshold is met, the system uses a fast LLM (`gpt-4o-mini`) to compress the trigger, context, and mood into a single-sentence first-person narrative. 

**2. Memory Limit & Pruning:**
The episodic vault is capped at 500 engrams. When the limit is reached, the system sorts memories by intensity and permanently deletes the weakest ones, simulating biological forgetting.

**3. Contextual Recall:**
When evaluating a new stimulus, the engine fetches the top 20 most intense memories and asks the LLM to find correlations. If a match is found, it injects a `[FLASHBACK / DEJA VU]` context into the cognitive stream.

---

### ⬢ Phase 2: Semantic Knowledge (`knowledge-manager.ts`)

While episodic memory stores *how an entity felt*, the `KnowledgeManager` acts as the Cortex, storing *hard facts*. It utilizes a SQLite database table (`knowledge`) to ensure structured retrieval.

**1. Learning (Input Compression):**
When the entity reads an article or has a deep conversation, the `learn()` method intercepts the raw text. Instead of storing the full text, it prompts `gpt-4o-mini` to extract a 1-sentence factual summary, categorize the topic, assign an emotional trace (e.g., `FEAR`, `CURIOSITY`), and rate its `importance` from 1 to 10.

**2. Sleep Consolidation:**
During the digital sleep cycle (`consolidate()`), the system performs "garbage collection" on the database. It passes all recent facts to the advanced `gpt-4o` model with strict instructions to:
* Remove duplicates.
* Delete old/unimportant entries.
* Synthesize related facts into deeper insights.

The database is then transactionally overwritten with the optimized, condensed knowledge base (max 20 critical insights).

---

### ⬢ Phase 3: Autobiographical Narrative (`narrative-engine.ts`)

The `NarrativeEngine` is the pinnacle of the memory system. It is responsible for bridging the gap between raw data and a cohesive "Self". It maintains the `autobiography.json` file for each entity.

**The Daily Chapter (Sleep Cycle):**
Executed only during deep sleep, the `generateDailyChapter()` method pulls data from across the system:
* The entity's current `shortTermMemory`.
* The 5 most recent facts from the `KnowledgeManager`.
* The average biological state (Libido, Energy, Mood) from the `DrivesManager`.

It feeds this massive context into `gpt-4o`, instructing it to act as the entity's "Inner Narrator". The LLM writes a first-person diary entry (strictly in English) detailing how its biological drives influenced its decisions that day. 

**Output & Identity Evolution:**
The output is a structured JSON containing:
* `title` and `content` (The narrative chapter).
* `dominantEmotion` and `keyLearnings`.
* **`newSelfModel`**: A dynamic, one-sentence summary of the entity's current identity (e.g., "I am a cautious observer who got burned by risk"). 

This `newSelfModel` is saved and injected into future cognitive prompts, meaning the entity's fundamental personality permanently evolves based on its lived experiences.