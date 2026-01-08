# SENTINEL 🛡️ v4.0 (Sovereign Edition)

### The Context Control Framework for AI Agents

**"Stop Vibecoding. Start Orchestrating."**

Sentinel is a **Spec Compiler** and **Context Control Framework** designed to cure "Context Collapse" in AI-native development. It transforms chaotic Agent loops into a disciplined, safe, and economically viable engineering workflow.

---

## 💎 The Core Philosophy

Most AI coding assistants fail at scale because they treat your project like a **stream of consciousness**. They read everything, get confused, burn expensive tokens, and hallucinate requirements.

**Sentinel is different.** It treats AI memory like a **Secure File System**, not a chat log.

### 1. The "Spec Compiler" Architecture

We do not ask the AI to "write a PRD." We run a strict compilation pipeline:

* **The Librarian** (Extracts Facts) → **The Compiler** (Builds Spec) → **The Auditor** (Verifies Traceability).
* **Result:** Zero Hallucination. Every requirement in the Golden PRD is traced to a source snippet in your raw docs.

### 2. The "Clean Room" Environment

* **The Airlock:** Raw docs live in `docs/raw/`. The Builder Agent **never sees them**.
* **The Distillation:** The Builder only sees the `docs/specs/GOLDEN_PRD.md`—a compressed, verified truth.
* **The Result:** Developing a complex app costs 90% fewer tokens because we don't re-read the PDF 50 times.

### 3. Sovereign Protocol

* **Trust but Verify:** The **Auditor** agent blocks the build if requirements are missing.
* **Human Authority:** You are the Sovereign. The **Facilitator** agent asks you choices (A/B/C), and the **`/override`** command gives you absolute power.

---

## 🏗️ System Architecture

Sentinel replaces the single "Manager Agent" with a specialized **4-Agent Swarm**:

| Agent | Role | Responsibility |
| --- | --- | --- |
| **📚 The Librarian** | **Ingestion** | Reads raw docs/chats. Extracts atomic facts into `ledger.json`. **Never invents.** |
| **🏗️ The Compiler** | **Architect** | Assembles the `GOLDEN_PRD.md` from the Ledger. Highlights gaps. |
| **⚖️ The Auditor** | **Safety** | The "Red Team." Blocks the build if the Spec is untraceable or risky. |
| **🗣️ The Facilitator** | **Interface** | The only agent that talks to you. Presents clickable UI decisions. |

**The Nervous System (Middleware):**

* **Token Gate:** Prevents context overflows before they happen.
* **Smart Cache:** Hashes inputs to skip re-reading unchanged files (saves $$$).
* **Cost Estimator:** Displays real-time unit economics on your dashboard.

---

## 🚀 Installation

Sentinel runs as a **Python Overlay** inside your existing project.

### Prerequisites

* Python 3.8+
* An OpenAI/Gemini/Anthropic API Key (env var).

### Quick Start

1. **Clone the Sentinel Dev Kit:**
```bash
git clone https://github.com/dimasyankauskas/Sentinel.git
cd sentinel
```

2. **Build the Installer:**
```bash
python tools/build.py
```

3. **Install into Your Project:**
Navigate to your target project folder and run:
```bash
python /path/to/sentinel/release/install_sentinel.py
```

4. **Ignition:**
Start the Sovereign Dashboard:
```bash
python -m sentinel_engine.main
```

---

## 🎮 The Sovereign Protocol (7 Commands)

Sentinel enforces a strict **State Machine**. You interact via these 7 Slash Commands in your chat interface.

| Command | Persona | Function |
| --- | --- | --- |
| **`/plan`** | **The Compiler** | **Ingestion Mode.** Runs the Swarm (Librarian → Compiler → Auditor). Converts raw ideas into a locked `GOLDEN_PRD.md`. |
| **`/audit`** | **The Red Team** | **Safety Mode.** Forces a re-check of the Spec against the Code. Finds drift and "Gold Plating." |
| **`/build`** | **The Engineer** | **Execution Mode.** Reads the Spec. Runs the TDD Loop: *Write Test → Fail → Write Code → Pass.* |
| **`/verify`** | **The Doctor** | **QA Mode.** Runs `qa.py`. Compares implemented code against the Spec and Standards. |
| **`/flush`** | **The Cleaner** | **Memory Mode.** Archives completed tasks to `docs/archive/`. Clears the context window to save tokens. |
| **`/pivot`** | **The Rescuer** | **Correction Mode.** Pauses execution when requirements change. Calculates the "Impact Radius" of the pivot. |
| **`/override`** | **The Sovereign** | **Executive Mode.** Force-approves a task blocked by the Auditor. *Use responsibly.* |

---

## 🛤️ User Journey: From Idea to Code

### Phase 1: Ingestion (The "No Hallucination" Zone)

1. **Dump Ideas:** Drop PDFs, images, or brain dumps into chat.
2. **Run `/plan`:**
* **Librarian** scans inputs and creates `ledger.json`.
* **Compiler** drafts a PRD.
* **Auditor** flags missing "Problem Statement."

3. **Decision Loop:** The **Facilitator** presents clickable options:
> "I need a Problem Statement. Select one:
> [A] Efficiency Tool
> [B] Security Tool"

4. **Lock:** Once the Auditor passes, the `GOLDEN_PRD.md` is locked.

### Phase 2: Execution (The TDD Loop)

1. **Run `/build`:** The Engineer picks the first "P0 Requirement."
2. **Test First:** It writes `tests/test_feature.py` (Red).
3. **Code Second:** It writes `src/feature.py` (Green).
4. **Refactor:** It cleans up.

### Phase 3: Maintenance (The Sovereign Loop)

1. **Run `/verify`:** Ensure no regression.
2. **Run `/flush`:** Move finished tasks to archive. Reset memory.
3. **Repeat:** Pick the next P0 item.

---

## 🛡️ Best Practices & Guardrails

### 1. The "Interactive" Rule

Sentinel v4.0 agents are trained to **never** ask open-ended questions. They must provide **Clickable Options**:

* ❌ "What database do you want?"
* ✅ "Select Database: [PostgreSQL](https://www.google.com/search?q=command:...) or [SQLite](https://www.google.com/search?q=command:...)"

### 2. The "Solid State" Rule

**Never trust the Chat History.**
The Chat is a temporary buffer. The **Source of Truth** is always on disk:

* State: `docs/00_PROJECT_STATE.md`
* Spec: `docs/specs/GOLDEN_PRD.md`
* Decisions: `docs/specs/decision_log.json`

### 3. The "Manual Override"

If the Auditor gets stuck in a loop (blocking you for minor issues), use **`/override`**. You are the Sovereign; the Agent works for you.

---

## 📂 Directory Structure (Generated)

```text
.
├── .agent/                  # The Brain (Locked Rules)
│   ├── experts/             # Swarm Personas (Librarian, Compiler, etc.)
│   └── workflows/           # Sovereign Protocol (/plan, /build, etc.)
├── docs/                    # The Spec Vault
│   ├── 00_PROJECT_STATE.md  # The Global State Machine
│   ├── BLUEPRINT.md         # The Master Plan
│   ├── specs/               # The Compiler Output
│   │   ├── ledger.json      # Extracted Facts
│   │   └── GOLDEN_PRD.md    # The Source of Truth
│   └── archive/             # Dead Context (Saved Tokens)
├── src/                     # Your Source Code
├── tests/                   # Your Test Suite
└── GEMINI.md                # System Prompt Injection
```

---

## License

MIT License. **Sovereignty is free.**
