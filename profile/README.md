# Kalki AI

**Private-first personal computing** — a personal assistant that stores your data on the computer you run it on, with streaming voice, local models and companion apps. An edge OS for NVIDIA Jetson is planned.

<p align="left">
  <a href="https://mykalkiai.com"><strong>Website</strong></a> ·
  <a href="https://mykalkiai.github.io"><strong>Overview Site</strong></a> ·
  <a href="mailto:anurag@mykalkiai.com"><strong>Contact &amp; Sponsorships</strong></a>
</p>

---

## Architecture at a Glance

```mermaid
flowchart LR
  U["Owner Devices<br/>(Desktop · Mobile · Watch; Glasses Planned)"] --> V["Kalki on Your Computer<br/>(Data Stored There)"]
  U --> VA["Streaming Voice<br/>(Local Speech + Barge-In)"]
  V --> LM["Local Models<br/>(Ollama)"]
  V -.-> ER["Edge OS for Jetson<br/>(orin-os, Planned)"]
  OPT["Separate Research Projects<br/>(Paper Markets · Paper Sports Analytics)"]
```

## Core Pillars

| Pillar | Repository | Focus | Status |
|---|---|---|---|
| **Core Platform** | `kalki` (private) | Local storage, voice, dashboard, companion apps | Active (beta) |
| **Edge OS** | `orin-os` (private) | Plan and research for a Jetson edge OS: updates, rollback, local model serving | Planned |
| **Markets Research (Paper)** | `kalki-markets` (private) | Paper-trading simulator for Indian and US shares | Active (paper-only) |
| **Sports Analytics (Paper)** | `smart-betting-system` (private) | Football forecasting & Kelly sizing with virtual stakes | Active (paper-only) |

## Security & Engineering Standards

- **Local-First Storage:** Run Kalki on your own computer and your data is stored there. Health, bank, password and email records are also encrypted (AES-256-GCM); notes, diary and money entries are not yet. Answers come from a local model, or from Claude or another hosted model when one is set up on that computer; your words then go to that provider.
- **Virtual Money Only:** The markets and sports projects place no real orders or bets. They are separate from the Kalki app.
- **Engineering Discipline:** Issue-first planning, isolated feature branches, and Conventional Commits (`<type>(<component>): ...`). CI in the four repositories above uses actions pinned to a commit and scans the full history for secrets; some other repositories do not have this yet.
- **Private Vulnerability Disclosure:** Email `anurag@mykalkiai.com` — never open public issues for security reports.

---

Founded by **Anurag Manoj Pandey** · Verified domain: `mykalkiai.com`
