# 🤖 DIO Agent & Persistent Context Architecture (Google Antigravity)

Practical implementation of the official **DIO Agent** (`digitalinnovationone/dio-agent`) integrated into **Google Antigravity** on **Linux Mint**, including a local persistent memory setup to maintain long-term study context across sessions.

---

## 🏗️ How the Agent Architecture Works
Modern workspace agents operate through natural-language instructions rather than traditional hardcoded logic:
- **Harness (`Google Antigravity`):** The local runtime environment that provides file system access, terminal execution, and workspace awareness.
- **Agent Definition (`AGENTS.md` & `agent/`):** Markdown files that define the mentor persona, teaching style (step-by-step guidance without giving away ready-made answers), and DIO platform knowledge.
- **Modular Skills (`skills/*/SKILL.md`):** Specialized workflows automatically triggered by context (study planning, challenge troubleshooting, concept explanations, and GitHub portfolio reviews).

---

## ⚙️ Local Setup on Linux Mint

1. **Cloned the official repository** into the local bootcamp workspace:
   ```bash
   cd ~/aws-bootcamp-repos && git clone https://github.com
   ```
2. **Connected to Google Antigravity:** Opened the `dio-agent` directory as a project workspace so the harness automatically loads `AGENTS.md` and the `skills/` directory.
3. **Mapped the Full Bootcamp Curriculum:** Fed the complete 7-module, 31-activity syllabus of the **AWS - Cybersecurity Bootcamp** (from AI & Linux to AWS Security, Ethical Hacking, Vulnerability Exploitation, and the final `GuardAI` project) into the agent's context.

---

## 🧠 Persistent Memory Configuration (`GEMINI.md` + `.git/info/exclude`)
Because local agent chats reset context when a new conversation starts, a dedicated local memory file was configured:
- **Local Context File (`GEMINI.md`):** Created in the root of `dio-agent` (automatically read by Google Antigravity at the start of every new session) storing:
  - Student profile (1st-semester Computer Science student focused on Cybersecurity & AWS Cloud on Linux Mint).
  - Study schedule, routine constraints, and Git/Conventional Commits standards.
  - Full 7-module syllabus mapping to `jubilloso/aws-cybersecurity-journey`.
  - Personal security and long-term asset custody goals (air-gapped cold storage best practices).
- **Conflict-Free Git Updates (`.git/info/exclude`):** Added `GEMINI.md` to `.git/info/exclude` so personal data stays strictly private on the local machine and never causes merge conflicts when running `git pull` to update the upstream `dio-agent` repository.

---

## 💭 Key Takeaways
- Configuring an agent requires clear, structured Markdown rules rather than complex programming—turning prompt engineering directly into system behavior.
- Separating upstream repository files (`AGENTS.md`) from local ignored context files (`GEMINI.md` via `.git/info/exclude`) keeps personal data private while preserving clean `git pull` updates.
