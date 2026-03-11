# Tool Forge & Plugin Ecosystem

MIND_OS entities are not confined to static text generation. Through the `MCPManager` and `ProtocolService`, they can actively interface with external APIs, local file systems, and the operating system. Furthermore, the **Tool Forge** grants them the unprecedented ability to autonomously write, test, and deploy their own Python scripts.

### ⬢ The Tool Registry (`mcp-manager.ts`)

Every tool available to an entity is registered within the isolated `mcp_servers` SQLite table managed by the `MCPManager`. This database acts as the entity's "ToolBox". 

To ensure LLMs can use tools effectively without exposing sensitive API keys in the prompt, the manager separates the schema from the secrets:
* `description`: The JSON schema and instructions fed to System 2.
* `customHeaders`: Hidden fields (like Bearer tokens) injected only during physical execution.

The manager supports four distinct `ProtocolType` adapters: `MCP`, `REST_API`, `LOCAL_SHELL`, and `PLUGIN`.

---

### ⬢ The Execution Layer (`protocol-service.ts`)

When System 2 decides to use a tool and System 3 approves it, the payload is handed over to the `ProtocolService`. This service acts as a secure router, translating the AI's JSON command into physical execution based on the tool's protocol:

1. **`REST_API` Adapter:** Formats the payload into a standard HTTP fetch request, appending hidden custom headers.
2. **`LOCAL_SHELL` Adapter:** Executes system-level commands (primarily Python scripts). It includes built-in string escaping to prevent basic shell-injection attacks when passing arguments.
3. **`MCP` Adapter:** Implements a simplified JSON-RPC over HTTP, allowing connection to external Anthropic Model Context Protocol servers.
4. **`PLUGIN` Adapter:** Routes the command to native, isolated TypeScript plugins running within the Node.js environment via the `PluginService`.

---

### ⬢ The Tool Forge (`tool-forge/index.ts`)

The **Tool Forge** is a native system plugin that allows an entity to permanently expand its own capabilities by writing Python 3 code. When an entity encounters a problem it cannot solve with its current tools (e.g., needing to scrape a specific website without an API key), it invokes the Forge.

To prevent the AI from destroying the host system or getting stuck in infinite loops, the Forge enforces a strict, three-tier security gauntlet before any code is saved:

**Phase 1: Sandboxing & Quarantine**
The Forge intercepts the generated Python code and scans it for forbidden system-level modules. If the code attempts to import `os`, `subprocess`, `shutil`, or `pty`, the Forge immediately rejects it, throwing a security violation error back to the entity and demanding a rewrite.

**Phase 2: Syntax Compilation Check**
If the code passes the sandbox, it is temporarily saved to the entity's physical `workspace` directory on the disk. The Forge then executes a background `python -m py_compile` command. If the AI hallucinated invalid Python syntax, the compiler error is returned to the entity for self-correction.

**Phase 3: The Dry-Run & Time Warden**
Passing the syntax check is not enough. The Forge executes the script with a mock JSON argument (`{}`) and enforces a strict 5000ms (5-second) timeout. 
* If the script throws a runtime error (e.g., an undefined variable), the error is caught.
* If the script gets caught in an infinite loop, the Node.js `SIGTERM` kills the process.
In both failure cases, the temporary file is deleted, and the entity is ordered to fix its logic.

**Deployment:**
Only if the code survives all three phases is it permanently registered in the `MCPManager` database as a `LOCAL_SHELL` tool, ready for immediate and future use by the entity.