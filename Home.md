# MIND_OS: Core Documentation

![MIND_OS / HRP Logo](https://raw.githubusercontent.com/ACSiskin/HRP---Homeostatic-Regulation-Protocol/main/docs/assets/HRP_logo_white.png)

Welcome to the official documentation for **MIND_OS v1.0**, a state-driven Cognitive Operating System governed by the Homeostatic Regulation Protocol (HRP).

This Wiki serves as the central knowledge base for researchers, developers, and cognitive architecture enthusiasts exploring the internal mechanics of state-driven digital entities.

---

### The Philosophy: Beyond Static Context

Historically, interactions with Large Language Models have been inherently static—a transactional paradigm of prompt and response. The model possesses no internal continuous state, no metabolic cost for computation, and no inherent drive to act unless explicitly triggered by an external user.

**MIND_OS** was engineered to solve this exact problem. By introducing the **Homeostatic Regulation Protocol (HRP)**, we transition from static models to autonomous, state-driven entities. HRP acts as a digital biology layer, ensuring that the entity must constantly balance its internal drives (Energy, Stability, Arousal) while interacting with the external environment.

### Core Pillars of the Architecture

The system is built upon several interconnected modules, functioning together within the Agentic Loop:

⬢ **The Bio-Kernel:** The telemetry and metabolic engine. Cognitive processes consume a predefined energy budget. When energy is depleted, the entity is forced into a sleep and recovery phase, rejecting standard operational requests to maintain systemic stability.

⬢ **Cognitive Layers (System 1, 2, and 3):**
* **System 1 (Appraisal):** Provides immediate, instinctual reactions to stimuli, adjusting the entity's Valence and Arousal based on its unique temperament.
* **System 2 (Reflection):** Handles deep, cost-aware analytical thinking and strategic planning.
* **System 3 (The Censor):** A digital "Super-Ego" that monitors the confidence-to-arousal ratio, actively suppressing outputs if the risk of hallucination or structural instability is too high.

⬢ **Digital Neuroplasticity:** Entities do not rely solely on predefined context. They autonomously write episodic "Life Chapters" and consolidate these memories during "Digital Sleep" to permanently update their Current Identity Model.

---

### Navigation / Table of Contents

Use the sidebar or the links below to explore the mechanics of MIND_OS:

* [Getting Started](wiki/Getting-Started) - Installation, `setup.py`, database seeding, and environment configuration.
* [The Bio-Kernel & Telemetry](wiki/The-Bio-Kernel) - Understanding energy consumption, state limits, and the `[BIO-STATUS]` override.
* [Cognitive Architecture](wiki/Cognitive-Architecture) - Deep dive into System 1, 2, and 3.
* [Digital Neuroplasticity](wiki/Neuroplasticity) - Memory consolidation and identity evolution.
* [Entity Configuration](wiki/Entity-Configuration) - Managing baseline entities and creating custom instances from templates.
* [Tool Forge](wiki/Tool-Forge) - How entities construct and register operational tools.

---

### R&D License Notice

**MIND_OS is a foundational R&D environment, not a commercial product.** The architecture, documentation, and underlying code are governed by a strict custom license restricting usage to personal, internal, and non-commercial research purposes only. Please refer to the `LICENSE` file in the main repository for full legal definitions.