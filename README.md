<div align="center">

<img src="assets/banner.svg" alt="SentinelVault file-secure-check forensic laser scanner banner" width="100%">

<br><br>

`SentinelVault v1.0` &nbsp;·&nbsp; `Local-First Screening` &nbsp;·&nbsp; `Max 10.00 MB` &nbsp;·&nbsp; `10 Blocked Ext` &nbsp;·&nbsp; `SHA-256` &nbsp;·&nbsp; `IndexedDB`

</div>

---

## Live UI Preview (`SentinelVault v1.0`)

<div align="center">
  <br>
  <a href="Screenshot%202026-08-12%20001516.png">
    <img src="Screenshot%202026-08-12%20001516.png" alt="SentinelVault v1.0 UI screenshot showing Upload Secured Files, DROP & SCAN, Security Status, Secured Files Dashboard, and Encrypted Tunnel" width="92%">
  </a>
  <p><sub>Captured from the <code>mxcro.netlify.app</code> deployment preview (<a href="Screenshot%202026-08-12%20001516.png"><code>Screenshot 2026-08-12 001516.png</code></a>): <b>Upload Secured Files</b>, <b>DROP and SCAN</b> dropzone, <b>Security Status</b> telemetry, <b>Secured Files Dashboard</b> (<code>ii.pine</code> &amp; <code>smc_bot.log</code> marked <code>SAFE</code>), and local <b>Encrypted Tunnel</b> (<code>IndexedDB</code>).</sub></p>
</div>

> [!NOTE]
> **Repository Scope:** This repository currently holds the **specifications and live UI screenshot preview** for `SentinelVault v1.0` (`README.md`, `assets/banner.svg`, and `Screenshot 2026-08-12 001516.png`). Frontend application source files (`src/`, `package.json`) have not been pushed here yet.

---

## Five-Gate Screening Pipeline

```mermaid
flowchart TD
    G1["Gate 1: File Drop — Choose Files or DROP and SCAN"] --> G2{"Gate 2: Size up to 10.00 MB?"}
    G2 -->|"Over Limit"| R1["Rejected — Exceeds 10.00 MB Cap"]
    G2 -->|"Within Cap"| G3{"Gate 3: Extension Blocklist — 10 Blocked Types?"}
    G3 -->|"Blocked Type"| R2["Rejected — Dangerous Extension Blocked"]
    G3 -->|"Allowed Type"| G4["Gate 4: SHA-256 + Metadata — Hash Reputation + AI Inspection"]
    G4 -->|"Anomaly Found"| R3["Flagged — Logged to Security Logs"]
    G4 -->|"SAFE Verdict"| G5["Gate 5: Encrypted IndexedDB — Local Browser Tunnel"]

    style G1 fill:#0F172A,stroke:#818CF8,color:#E0E7FF
    style G2 fill:#111827,stroke:#6366F1,color:#C7D2FE
    style G3 fill:#111827,stroke:#22D3EE,color:#CFFAFE
    style G4 fill:#0B1B26,stroke:#38BDF8,color:#E0F2FE
    style G5 fill:#064E3B,stroke:#10B981,color:#ECFDF5
    style R1 fill:#4C0519,stroke:#F43F5E,color:#FFE4E6
    style R2 fill:#4C0519,stroke:#F43F5E,color:#FFE4E6
    style R3 fill:#451A03,stroke:#F59E0B,color:#FEF3C7
```

---

## Observed UI Telemetry & Guardrails

| Interface Panel | Observed State / Controls | Enforced Constraint |
| :--- | :--- | :--- |
| **Upload Secured Files** | `Choose Files to Secure` button &amp; `DROP and SCAN` dropzone | Automated malware, script &amp; AI anomaly scan |
| **Security Status** | `Real-time Scanning` (`ACTIVE`), `AI Metadata Analysis` (`ENABLED`), `Hash Reputation Check` (`ONLINE`) | Live top-bar `System Secure` indicator |
| **Threat Mitigation** | Pre-admission ruleset panel | `10 types` blocked extensions · `10.00 MB` max size · `SHA-256` hashing |
| **Secured Files Dashboard** | Card grid with `SAFE` badges, AI Analysis summary, file size &amp; MD5 preview | Searchable via `Search secure repository...` |
| **Encrypted Tunnel** | Local browser storage panel + `VIEW SECURITY LOGS` trigger | Persisted in `IndexedDB` (anonymous metadata only leaves device) |

---

## Committed Repository Files

```text
file-secure-check/
├── assets/
│   └── banner.svg                    # 1200x360 forensic scanner SVG header
├── Screenshot 2026-08-12 001516.png  # SentinelVault v1.0 UI capture
└── README.md
```
