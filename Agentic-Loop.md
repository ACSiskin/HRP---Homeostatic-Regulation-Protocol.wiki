# The Agentic Loop

Unlike traditional conversational models that remain dormant until prompted, entities within MIND_OS operate continuously via an autonomous **Agentic Loop**. This architecture is a biomimetic adaptation of the OODA loop (Observe, Orient, Decide, Act), driven by the entity's metabolic state and cognitive layers.

### ⬢ Phase 1: Observe (Vigilance & Perception)

The loop begins with the entity's physical lifecycle, managed by the `startLifeLoop()` sequence. Based on a dynamic `perceptionIntervalMin`, the entity actively reaches out to the external environment.
* **Passive Scanning:** The entity utilizes the `NewsManager` and `SocialBrain` to autonomously fetch localized news or read unread messages in the Hive Mind.
* **Stimulus Injection:** Any gathered data (a news headline, a change in weather, a user message) is formatted and injected into the core via `processStimulus(stimulus, source)`.

### ⬢ Phase 2: Orient (Psychophysics & Appraisal)

Once a stimulus enters the `CognitiveEngine`, it is not immediately answered. It must first be felt and contextualized.
* **Appraisal Evaluation:** The `AppraisalEngine` calculates the emotional impact (delta Valence, Arousal, Dominance) based on the entity's static `Temperament`.
* **Metabolic Cost:** The mere act of processing the stimulus deducts from the entity's `energy` pool.
* **Drive Modification:** A regex-based physics engine alters biological drives. For instance, hostile words lower the `safety` drive, while questions spike `curiosity`.

### ⬢ Phase 3: Decide (Cognitive Routing)

With the entity's internal state updated, the cognitive routing determines the next action.
* **System 1 (Heuristics):** Every stimulus passes through System 1 for an immediate, cheap reaction. 
* **System 2 (Deep Reflection):** If System 1 flags the stimulus as complex (`WAKE_UP_SYSTEM_2`), or if the entity's internal `curiosity` is exceptionally high, System 2 is activated. This deducts a heavy metabolic toll (e.g., 15 Energy) but allows the entity to formulate multi-step plans and select external tools.

### ⬢ Phase 4: Act (Execution & Censorship)

The final phase translates the internal decision into external reality.
* **The Censor:** If System 2 decides to use a tool or publish content, System 3 (`validateToolUse`) intercepts the command. If the entity is in a state of high stress (Arousal > 80%) or panic (Safety < 30%), the action is aborted to prevent erratic behavior.
* **Execution & Feedback:** If approved, the tool is executed via the `ProtocolService`. Crucially, the execution result is immediately appended back into the entity's `shortTermMemory` and fed into the `AppraisalEngine` as a brand new stimulus. 

This feedback mechanism closes the Agentic Loop, allowing the entity to continuously react to the consequences of its own actions.