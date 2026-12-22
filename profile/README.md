# Kalki AI

**Private-first personal computing** — local encrypted custody, real-time voice, edge inference, cross-platform companion apps, and optional admin-gated quantitative research modules.

<p align="left">
  <a href="https://mykalkiai.com"><strong>Website</strong></a> ·
  <a href="https://mykalkiai.github.io"><strong>Overview Site</strong></a> ·
  <a href="mailto:anurag@mykalkiai.com"><strong>Contact &amp; Sponsorships</strong></a>
</p>

---

## Architecture at a Glance

```mermaid
flowchart LR
  U["Owner Devices<br/>(Desktop · Mobile · Watch · Glasses)"] --> V["Local Encrypted Vault<br/>(Zero-Egress Custody)"]
  U --> VA["Real-Time Voice<br/>(Streaming + Barge-In)"]
  V --> ER["Edge Runtime<br/>(orin-os + Local Models)"]
  V --> OPT["Optional Admin-Gated Modules<br/>(Paper Markets · Paper Sports Analytics)"]
```

## Core Pillars

| Pillar | Repository | Focus | Status |
|---|---|---|---|
| **Core Platform & Vault** | `kalki` (private) | Local encrypted storage, voice, dashboard, companion apps | Active (`v1.0.0-beta.2` staged) |
| **Edge OS & Runtime** | `orin-os` (private) | Hardened edge OS, OTA/boot safety, local model serving | Active |
| **Markets Research (Paper)** | `kalki-markets` (private) | Admin-gated virtual equity research & backtesting | Active (paper-only) |
| **Sports Analytics (Paper)** | `smart-betting-system` (private) | Admin-gated statistical forecasting & Kelly sizing | Active (paper-only) |

## Security & Engineering Standards

- **Local-First Custody:** Sensitive user state stays encrypted under owner control with strict outbound network boundaries.
- **Explicit Admin Gating:** Quantitative trading and sports analytics modules operate in virtual-money mode only and remain disabled until explicitly enabled by an organization admin.
- **Engineering Discipline:** Issue-first planning, isolated feature branches, Conventional Commits (`<type>(<component>): ...`), pinned CI workflows, and full-history secret scanning.
- **Private Vulnerability Disclosure:** Email `anurag@mykalkiai.com` — never open public issues for security reports.

---

Founded by **Anurag Manoj Pandey** · Verified domain: `mykalkiai.com`
