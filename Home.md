# Welcome to the bbh_ai Wiki! 🎯

**bbh_ai** is an advanced, multi‑agent AI‑orchestrated security testing engine designed for bug bounty hunters and penetration testers. It automates the entire reconnaissance and vulnerability discovery process by coordinating specialized AI agents, running tools in isolated sandboxes, and generating actionable reports—ready for CI/CD pipelines.

---

## 🚀 Project Overview

bbh_ai transforms the way security assessments are performed:

*   **🤖 Multi‑Agent AI Orchestration** – Planner, Recon, Exploit, and Reporter agents collaborate to plan attacks, execute tools, and validate findings.
*   **🧠 LLM Integration** – Works with OpenAI, Anthropic, Google Gemini, and DeepSeek models to reduce false positives and guide testing.
*   **🔒 Sandboxed Execution** – All risky operations run in ephemeral Docker containers, ensuring host safety.
*   **🔍 Rich Attack Surface Detection** – Automatically discovers subdomains, live hosts, technology stacks, JavaScript endpoints, and more.
*   **🔁 CI/CD Ready** – Exit codes (0/1/2), Slack notifications, and GitHub Issue creation make it easy to integrate into your automation pipelines.
*   **🔌 Modular & Extensible** – A tool registry lets you add new security tools with minimal effort.

---

## 🏗️ Architecture & Flow

### High-Level Architecture
```mermaid
graph TB
    CLI["🖥️ main.py\n(CLI Entry Point)"]
    ENV["📄 .env\n(API Keys)"]
    CFG["⚙️ config.yaml\n(Settings)"]

    CLI --> ENV
    CLI --> CFG
    CLI --> ORCH

    subgraph ORCH["🎛️ Orchestrator"]
        direction TB
        VAL_ENV["validate_env()"]
        PREP["_prepare_target()"]
        RUN["agent_controller.run()"]
        REPORT["ReportGenerator"]
        NOTIFY["CINotifier"]
    end

    PREP --> TOOLS
    RUN --> AGENTS

    subgraph TOOLS["🧰 Tool Registry"]
        direction LR
        SF["subfinder"]
        HX["httpx"]
        GAU["gau"]
        NC["nuclei"]
        DF["dalfox"]
    end

    subgraph AGENTS["🤖 CrewAI Pipeline"]
        direction LR
        PL["🧭 Planner"]
        RC["🔍 Recon"]
        EX["💥 Exploit"]
        RP["📝 Reporter"]
        PL --> RC --> EX --> RP
    end
```

### Scan Flow Sequence
```mermaid
sequenceDiagram
    actor User
    participant CLI as main.py
    participant Orch as Orchestrator
    participant Crew as AI Agents
    participant Sandbox as Docker Sandbox

    User->>CLI: Start Scan
    CLI->>Orch: Initialize
    Orch->>Orch: Prep Attack Surface (11 Tools)
    Orch->>Crew: Handover to AI Agents
    Crew->>Sandbox: Execute Specialized Tests
    Sandbox-->>Crew: Results
    Crew->>Orch: Verified Findings
    Orch->>User: Final Report (MD/JSON/CSV)
```

---

## 📚 Key Documentation

| Section | Description |
| :--- | :--- |
| [🚀 Installation](https://github.com/gl1tch0x1/bbh_ai/wiki/Installation) | Step‑by‑step guide to set up bbh_ai on your system. |
| [⚙️ Configuration](https://github.com/gl1tch0x1/bbh_ai/wiki/Configuration) | How to edit [config.yaml](file:///c:/Users/Acer/Downloads/bbh-ai/config.yaml) and set up [.env](file:///c:/Users/Acer/Downloads/bbh-ai/.env) API keys. |
| [🖥️ Usage](https://github.com/gl1tch0x1/bbh_ai/wiki/Usage) | Command‑line options, modes (quick/deep/stealth), and CI integration. |
| [🛠️ Adding New Tools](https://github.com/gl1tch0x1/bbh_ai/wiki/Adding-New-Tools) | Instructions for extending the tool registry with your own wrappers. |
| [📐 Architecture](https://github.com/gl1tch0x1/bbh_ai/wiki/Architecture) | Detailed design of agents, sandbox, and data flow. |

---

## 🗺️ Roadmap

*   **Q2 2025** – Hierarchical agent coordination, distributed scanning, and a web dashboard.
*   **Q3 2025** – Mobile app testing (Android/iOS), cloud security integrations (AWS/Azure/GCP).
*   **Q4 2025** – Plugin system, JIRA/Slack integrations, and executive report summaries.

---

## 📈 Current Status

*   **Version**: 1.0.0 (Alpha - Production Ready)
*   **Last Update**: March 2026
*   **Status**: Fully optimized codebase with fixed critical bugs, [.env](file:///c:/Users/Acer/Downloads/bbh-ai/.env) support, and expanded tool wrappers.

---

## 🤝 How to Contribute

bbh_ai is an open‑source project and we’d love your help!

*   **Code Contributions** – Check out our [Contributing Guidelines](https://github.com/gl1tch0x1/bbh_ai/blob/main/CONTRIBUTING.md).
*   **Ideas & Feedback** – Start a discussion in [Discussions](https://github.com/gl1tch0x1/bbh_ai/discussions).
*   **Documentation** – Help us improve this wiki or write tutorials.

**Ready to dive in?** [Install bbh_ai](https://github.com/gl1tch0x1/bbh_ai/wiki/Installation) and start your first scan!

*Happy Hunting!* 🎯
