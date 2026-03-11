# Getting Started

This guide outlines the process of initializing the **MIND_OS v1.0** environment. The system includes an automated installation script (`setup.py`) designed to seamlessly configure the operational environment, dependencies, and database states.

### ⬢ Prerequisites
Before proceeding, ensure your system has the following installed:
* **Python 3.8+** (Required to execute the setup script)
* **Git** (Required for cloning the repository)
* *Note: Node.js and NPM are required, but the setup script will attempt to install them automatically if they are missing on your OS.*

---

### ⬢ Step 1: Clone the Repository
Download the core architecture to your local machine using Git:

```bash
git clone [https://github.com/ACSiskin/HRP---Homeostatic-Regulation-Protocol.git](https://github.com/ACSiskin/HRP---Homeostatic-Regulation-Protocol.git)
cd HRP---Homeostatic-Regulation-Protocol
```

### ⬢ Step 2: Execute the Setup Sequence
Initialize the automated configuration by running the Python setup script. 

```bash
python setup.py
```

**What this script does under the hood:**
1. **License Verification:** Prompts for acknowledgment of the strict R&D non-commercial license.
2. **Dependency Check:** Verifies existing Node.js/NPM installations or attempts an automated OS-level installation.
3. **Package Installation:** Executes `npm install` to build the Next.js environment.
4. **Environment Variables:** Generates a local `.env` file and securely prompts for your API keys (OpenAI / Grok).
5. **Database Initialization:** Generates the Prisma Client and pushes the SQLite schema to create `dev.db`.
6. **Entity Synchronization:** Executes the `prisma/seed.js` script to load default entities from the local filesystem into the database.

### ⬢ Step 3: Awaken the System
Once the installation sequence completes successfully, you can boot the local Agent Manager and the Mission Control dashboard:

```bash
npm run dev
```

The system will output a confirmation log indicating that the backend is ready and standing by. You can now access the Control Interface by navigating to the following address in your web browser:

**`http://localhost:3000`**

---
**Next Steps:** Proceed to the [Bio-Kernel & Life Loop](Bio-Kernel-and-Life-Loop) section to understand the telemetry mechanics, how entities consume cognitive energy, and the rules of digital sleep.