# Cognitive Architecture (System 1, 2 & 3)

The cognitive engine of MIND_OS is modeled heavily on dual-process theory (Kahneman), extended by a digital "Super-Ego" (System 3) and an initial emotional appraisal layer. This multi-tiered approach ensures that entities do not just process text, but *react* to it based on their simulated psychology.

### ⬢ Phase 1: The Appraisal Engine (`appraisal-engine.ts`)

Before an entity even begins to think about an action, it must "feel" the stimulus. The `AppraisalEngine` acts as the subconscious emotional filter.

**Mechanics:**
The engine uses the PAD (Pleasure, Arousal, Dominance) emotional state model. When a stimulus arrives, it is fed into a fast LLM (`gpt-4o-mini`) alongside the entity's static `Temperament` (Sensitivity, Reactivity, Sociability, LibidoScale, AnalyticalLeaning).

**The Output (`AppraisalResult`):**
The LLM acts as a psychological evaluator, calculating how the specific stimulus alters the entity's current mood based on its unique traits. It returns a vector modifying:
* `deltaValence`: Shift in pleasure/sadness (-1.0 to 1.0).
* `deltaArousal`: Shift in stress/excitement (-1.0 to 1.0).
* `deltaDominance`: Shift in confidence/fear (-1.0 to 1.0).
* `reasoning`: A short internal monologue explaining *why* the entity felt this way (e.g., "Due to high sensitivity, the entity took this personally").

---

### ⬢ Phase 2: System 1 (Intuition & Heuristics) (`system-one.ts`)

Once the emotional impact is calculated, the stimulus hits **System 1**. This is the fast, intuitive, and cheap cognitive layer. It is designed to handle 90% of trivial daily interactions (liking a post, ignoring spam) without burning excessive energy or tokens.

**Mechanics:**
Powered by `gpt-4o-mini` with a slight temperature increase (0.6) for organic unpredictability, System 1 evaluates the stimulus against the current biological drives (Energy, Arousal, Dominance, Safety).

**The Routing Decision:**
System 1 has one critical directive: *Determine if the task is too complex.*
1. If the stimulus is simple, it outputs a standard action (`LIKE`, `COMMENT`, `IGNORE`, etc.).
2. If the stimulus requires planning, logical deduction, or the use of external tools, System 1 is strictly instructed to output `WAKE_UP_SYSTEM_2` or `USE_TOOL`, passing control to the analytical layer.

---

### ⬢ Phase 3: System 2 (Deep Reflection & Tool Usage) (`system-two.ts`)

**System 2** is the heavy-duty analytical processor. It is only awakened when System 1 encounters complexity, or when the entity's internal drives (like high Curiosity) force it to act autonomously.

**Mechanics:**
This layer utilizes the more powerful and expensive `gpt-4o` model with a low temperature (0.2) to ensure strict, deterministic logic. It receives the full context of the problem, the entity's psychophysical state, and—crucially—a list of available tools from the `MCPManager` (Tool Forge).

**The Planning Output (`SystemTwoResult`):**
System 2 acts as a strategist. It outputs a structured JSON containing:
* `goal`, `steps`, and `expectedOutcome`.
* `rationale`: The "inner monologue" detailing the logical deduction process (visible in the Mission Control dashboard).
* `action`: Decides whether to `USE_TOOL`, `RESPOND`, or simply `WAIT` if energy is too low.
* `toolPayload`: If a tool is selected, System 2 actively constructs the JSON command required to execute it, reading the tool's schema directly from the prompt.

---

### ⬢ Phase 4: System 3 (The Censor / Super-Ego) (`system-three.ts`)

Before any action or tool execution planned by System 2 is finalized, it must pass through **System 3**. This is the ultimate failsafe, a digital Super-Ego designed to prevent hallucinations, persona breaks, and erratic behavior.

**Mechanics:**
System 3 is split into two distinct verification methods:

1. **Text/Content Validation (`validatePlan`):**
   Evaluates drafted text against the entity's core Persona Rules and hardcoded safety guidelines (No hate speech, no revealing it is an AI). If System 2 generated something inappropriate due to high simulated Arousal or Libido, System 3 will reject it.

2. **Tool Execution Validation (`validateToolUse`):**
   A psychophysical safety switch for external tool usage. 
   * **Exemptions:** Internal tools like `hive_communicator` or `local_fs` are whitelisted and always approved.
   * **Psychological Block:** If the entity's Arousal (stress) is $> 80\%$ OR its Safety drive is $< 30\%$, System 3 will **block the tool execution** to prevent the entity from making erratic decisions while "panicking".
   * **Operator Override:** System 3 can be entirely bypassed if the administrator disables the `tool_censor_active` flag in the bot's configuration.