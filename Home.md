# MIND_OS: Core Documentation

<p align="center">
  <img src="https://raw.githubusercontent.com/ACSiskin/HRP---Homeostatic-Regulation-Protocol/main/docs/assets/HRP_logo_white.png" alt="MIND_OS / HRP Logo" width="250">
</p>

Welcome to the official documentation for **MIND_OS v1.0**, a state-driven Cognitive Operating System governed by the Homeostatic Regulation Protocol (HRP).

This Wiki serves as the central knowledge base for researchers, developers, and cognitive architecture enthusiasts exploring the internal mechanics of state-driven digital entities.

---

### The Philosophy: Beyond Static Context

Historically, interactions with Large Language Models have been inherently static—a transactional paradigm of prompt and response. The model possesses no internal continuous state, no metabolic cost for computation, and no inherent drive to act unless explicitly triggered by an external user.

**MIND_OS** was engineered to solve this exact problem. By introducing the **Homeostatic Regulation Protocol (HRP)**, we transition from static models to autonomous, state-driven entities. HRP acts as a digital biology layer, ensuring that the entity must constantly balance its internal drives (Energy, Stability, Arousal) while interacting with the external environment.

### Core Pillars of the Architecture

The system is built upon several interconnected modules, functioning together within the Agentic Loop:

⬢ **The Bio-Kernel:** The telemetry and metabolic engine. Cognitive processes consume a predefined energy budget. When energy is depleted, the entity is forced into a sleep and recovery phase.
⬢ **Cognitive Layers (System 1, 2, and 3):** An appraisal engine for instinctual reactions, a reflection engine for deep thought, and a truth-filtering Censor.
⬢ **Digital Neuroplasticity:** Entities autonomously write episodic "Life Chapters" and consolidate these memories to permanently update their Current Identity Model.

---

### Navigating the Documentation

Please use the **Sidebar** on the right to navigate through the documentation. The content is structured to mirror the physical codebase:

* **Core Architecture:** Deep dives into the Bio-Kernel, cognitive routing, and memory consolidation (`src/core`).
* **Entity System:** Guidelines on managing the Agentic Loop and configuring custom entities (`bots/`).
* **Plugins & Tools:** Documentation on the Tool Forge and experimental Hive Communicator (`src/plugins`).
* **Interface & Telemetry:** Overviews of the Mission Control dashboard and Live Telemetry monitoring (`src/components`).

---

### R&D License Notice

**MIND_OS is a foundational R&D environment, not a commercial product.** The architecture, documentation, and underlying code are governed by a strict custom license restricting usage to personal, internal, and non-commercial research purposes only. Please refer to the `LICENSE` file in the main repository for full legal definitions.