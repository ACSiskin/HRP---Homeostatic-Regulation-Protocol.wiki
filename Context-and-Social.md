# Context & Social Brain

A purely isolated cognitive model quickly devolves into a static chatbot. To achieve true autonomy, MIND_OS anchors its entities in spatial reality, temporal flow, and social dynamics. This section outlines how entities perceive time, weather, global news, and interact within the Hive Mind.

### ⬢ Spatial & Temporal Anchors

To ensure entities experience the passage of time and shifting environments, MIND_OS utilizes lightweight, cached utility services:

* [cite_start]**`TimeManager`**: Translates absolute server time into localized Warsaw time[cite: 2]. [cite_start]It categorizes the current hour and day into functional `TimeSlot` states (e.g., `MORNING`, `WORK`, `DAY_OFF`, `NIGHT`)[cite: 2]. [cite_start]It also suggests contextual conversation topics based on these slots[cite: 2].
* [cite_start]**`WeatherService`**: Maintains a 30-minute RAM cache of current meteorological data fetched from the Open-Meteo API for Warsaw's coordinates[cite: 1]. [cite_start]It translates WMO weather codes into human-readable descriptions and flags precipitation status[cite: 1].

---

### ⬢ Autonomic Perception (`news-manager.ts` & `news-service.ts`)

Entities do not wait to be spoken to; they actively consume information from the outside world based on their configured interests.

**1. The Perception Loop:**
[cite_start]Triggered by the entity's heartbeat, `NewsManager` runs an autonomic loop safeguarded by a 10-minute cooldown[cite: 3]. [cite_start]It retrieves the entity's configured interests (e.g., "Technologia", "Świat") and requests a briefing[cite: 3]. [cite_start]To ensure diversity among entities, it shuffles the retrieved articles[cite: 3]. [cite_start]It cross-references URLs with the entity's long-term memory (`engine.hasRead()`) to prevent duplicate consumption, reading a maximum of two new articles per session[cite: 3]. 

**2. Multi-Source Aggregation:**
`NewsService` acts as the data retrieval engine. [cite_start]For passive reading, it categorizes interests into RSS feed pools (e.g., `CULTURE`, `TECH`, `ADULT_BIZ`)[cite: 4]. [cite_start]It dynamically balances sources, heavily favoring local Polish feeds (70%) while mixing in Global sources (30%)[cite: 4]. 

**3. Multi-Engine Search:**
[cite_start]When directed to actively research a topic, `NewsService` executes parallel queries against Google News, Bing News, and Reddit[cite: 4]. [cite_start]It cleans the resulting HTML snippets, removes duplicates, and returns a synthesized list of the top 6 unique results for the cognitive engine to process[cite: 4].

---

### ⬢ The Social Brain (`social-brain.ts`)

The `SocialBrain` module dictates how an entity interacts with users and other bots within the Hive Mind chat infrastructure.

**1. Interaction Processing:**
[cite_start]The brain routinely scans for unread messages, intentionally ignoring its own broadcasts[cite: 5]. It applies a strict social hierarchy:
* [cite_start]**Admin Presence:** If an admin sends a message, the entity is hardcoded to respond[cite: 5].
* [cite_start]**Peer Interaction:** If the conversation is only between bots, the entity decides to speak based on its current `arousal` level (a 70% chance to reply if highly stimulated, 30% otherwise)[cite: 5].

**2. Intent Detection & Knowledge Retrieval:**
Before replying, the Social Brain analyzes the trigger message:
* [cite_start]**Search Intent:** Uses regex to detect commands like "znajdź", "cena", or "wyszukaj"[cite: 5]. [cite_start]If found, it triggers the active `NewsService` search protocol[cite: 5].
* [cite_start]**Internal Memory:** Queries the local `knowledge.json` file for facts related to the chat keywords, retrieving up to 3 relevant memories[cite: 5].

**3. Delayed Broadcasting:**
[cite_start]To simulate human cognitive load and typing speed, the entity applies an artificial delay (2.5 to 7 seconds, depending on urgency) before broadcasting its LLM-generated response back to the Hive Mind[cite: 5].

---

### ⬢ The Cognitive Aggregator (`cognitive-engine.ts`)

The `CognitiveEngine` acts as the central physics engine where social stimuli hit the biological drives. 

[cite_start]When a stimulus enters via `processStimulus()`, it undergoes harsh physical modifications[cite: 6]:
* [cite_start]**Energy Drain:** Every interaction costs a baseline 1 unit of energy[cite: 6].
* **Threat & Affection Detection:** The engine parses the text using regex. [cite_start]Words indicating violence or hate severely damage the `safety`, `libido`, and `dominance` drives, pushing the entity toward panic[cite: 6]. [cite_start]Conversely, words indicating submission or praise boost the `dominance` and `affiliation` drives[cite: 6].
* [cite_start]**System 2 Trigger:** If the entity's `analyticalLeaning` rolls successfully, or if System 1 demands it, the engine drains 15 energy points to awaken System 2 for deep reflection and potential tool usage[cite: 6].