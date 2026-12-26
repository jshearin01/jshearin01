# John Shearin

Building open-source AI agent infrastructure, capability-based authorization systems, and stateful model architectures.

[johnshearin.com](https://johnshearin.com/) · [LinkedIn](https://www.linkedin.com/in/john-shearin/) · [X (@jshearin01)](https://x.com/jshearin01) · [Hugging Face](https://huggingface.co/jshearin01)

---

## Organization Projects

### [Grantbound](https://github.com/Grantbound)
*Deny-by-default capability & permission protocol for agents, MCP servers, APIs, UIs, and enterprise AI coworkers.* · [grantbound.com](https://grantbound.com) · [Technical Paper](https://grantbound.com/paper/)

| Repository | Description | Links |
| :--- | :--- | :--- |
| [**`Grantbound/grantbound`**](https://github.com/Grantbound/grantbound) | Zero-dependency capability & permission protocol runtimes (`@grantbound/core` in TypeScript & `grantbound` in Python) with deny-by-default policy evaluation, field redaction, cryptographically bound confirmations, delegations, reversible hash-chained receipts, and MCP 2025 JSON-RPC mapping. | [Website](https://grantbound.com) · [Paper](https://grantbound.com/paper/) |
| [**`Grantbound/workforce`**](https://github.com/Grantbound/workforce) | Open-source, firewall-ready AI coworker platform with per-bot isolated computers, deterministic Priority-50 external-input guardrails, multiplayer rooms, and BYOM routing. | [Workforce](https://grantbound.com/workforce/) |
| [**`Grantbound/agent-harness`**](https://github.com/Grantbound/agent-harness) | Capability-governed coding agent CLI (`grantbound` / `gb`), Ink TUI, and Studio (PWA & Desktop) with hardened workspace jailing, encrypted secret vault, and cross-restart undo. | [Download](https://grantbound.com/download/) |

### [emaillme](https://github.com/emaillme)
*Email-native AI agent and serverless agent infrastructure.* · [emaillme.com](https://emaillme.com)

| Repository | Description | Links |
| :--- | :--- | :--- |
| [**`emaillme/harness`**](https://github.com/emaillme/harness) | Zero-idle-cost, multi-tenant serverless AI agent harness (AWS Lambda, DynamoDB, S3, KMS, Step Functions, EventBridge, plus a local backend) featuring deterministic multi-party `ActorMode` isolation, per-tenant AES-256-GCM encrypted workspaces, and a 4-layer KV-cache-friendly `ContextCompiler`. | [emaillme.com](https://emaillme.com) |
| [**`emaillme/botmail`**](https://github.com/emaillme/botmail) | Open-source CLI (`pip install botmail-cli`) giving AI agents their own email address on Amazon SES and S3, with `--json` output and a one-stack CloudFormation setup. | [PyPI](https://pypi.org/project/botmail-cli/) |

---

## Personal Projects

### Open Source

| Repository | Description | Links |
| :--- | :--- | :--- |
| [**`affective-llm`**](https://github.com/jshearin01/affective-llm) | **Limbic-Gated Fast-Weight Transformers (LG-FWT)** on Qwen3-4B / Qwen3.5-9B & 27B. A persistent 12-dimensional emotional manifold living outside the context window drives dynamic Basis-LoRA fast weights, attention sharpness, adaptive `<think>` budgets, and latent drift — shifted only through conversation. | [3D Voice Arena](https://huggingface.co/spaces/jshearin01/affective-llm-game) · [HF Weights](https://huggingface.co/jshearin01) · [Paper](https://github.com/jshearin01/affective-llm/blob/main/paper/affective_fast_weight_llm.md) |
| [**`jstack`**](https://github.com/jshearin01/jstack) | ADE-agnostic AI Software Factory skill stack — **22 progressive-disclosure Open Agent Skills (`SKILL.md`)**, 20 playbooks, and 30 principles covering Product Strategy Philosophy (PSP), vertical-slice specs, architecture, engineering, UX, security, Terraform cloud dev environments, multi-agent orchestration, verification, and zero-server HTML architecture/PR review briefs (`system-atlas`). Works across Antigravity, Claude Code, Cursor, Codex, OpenCode, Gemini CLI, and Windsurf. | [Skills](https://github.com/jshearin01/jstack/tree/main/skills) · [Playbooks](https://github.com/jshearin01/jstack/tree/main/skills/jstack-mode/playbooks) · [Factory Cockpit](https://github.com/jshearin01/jstack/blob/main/docs/factory-cockpit.html) |
| [**`agent-skills`**](https://github.com/jshearin01/agent-skills) | Collection of 12 reusable `SKILL.md` modules for AI coding agents — covering LLM agent architecture, product strategy philosophy, security auditing, ML engineering, SaaS UX, Task-as-Code, and AI slop detection. | [Browse Skills](https://github.com/jshearin01/agent-skills) |

### Live Products

| Product | Description |
| :--- | :--- |
| [**Staqc**](https://staqc.com) | Social health platform connecting supplements, diet, symptoms, workouts, and labs — pairing AI-structured personal logging with community-wide statistics to surface what actually works. |
| [**OpenMicced**](https://openmicced.com) | Stand-up comedy rehearsal tool with live audience reaction timing and session recordings, alongside [public open-mic listings](https://openmicced.com/open-mics). |
