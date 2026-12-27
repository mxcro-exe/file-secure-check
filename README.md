<div align="center">

<img src="assets/banner.svg" alt="SentinelVault file-secure-check forensic laser scanner banner" width="100%">

<br><br>

**Local-First File Integrity & Malware Screening Vault** — `SHA-256 Fingerprinting` · `10 Blocked Dangerous Extensions` · `10.00 MB Gate` · `Encrypted IndexedDB Tunnel`

[![SentinelVault](https://img.shields.io/badge/SentinelVault-v1.0_Preview-070B12?style=for-the-badge&logoColor=22D3EE)](#-live-ui-preview-sentinelvault-v10)
[![Integrity](https://img.shields.io/badge/Hashing-SHA--256_%2B_MD5-070B12?style=for-the-badge&logoColor=34D399)](#-five-gate-screening-pipeline)
[![Storage](https://img.shields.io/badge/Vault-Encrypted_IndexedDB-070B12?style=for-the-badge&logoColor=818CF8)](#-observed-ui-telemetry--tools)
[![Guardrail](https://img.shields.io/badge/Guardrail-10_Blocked_Ext_%7C_10MB_Cap-070B12?style=for-the-badge&logoColor=F43F5E)](#-five-gate-screening-pipeline)

[**🖼️ Live UI Capture**](#-live-ui-preview-sentinelvault-v10) &nbsp;•&nbsp; [**🔬 5-Gate Pipeline**](#-five-gate-screening-pipeline) &nbsp;•&nbsp; [**🧰 Tools & Telemetry**](#-observed-ui-telemetry--tools) &nbsp;•&nbsp; [**📁 Repo Files**](#-committed-repository-files)

</div>

---

## 🖼️ Live UI Preview (`SentinelVault v1.0`)

<div align="center">
  <br>
  <a href="Screenshot%202026-08-12%20001516.png">
    <img src="Screenshot%202026-08-12%20001516.png" alt="SentinelVault v1.0 UI screenshot showing Upload Secured Files, DROP & SCAN, Security Status, Secured Files Dashboard, and Encrypted Tunnel" width="92%">
  </a>
  <p><sub>📸 Captured from the <code>mxcro.netlify.app</code> preview (<a href="Screenshot%202026-08-12%20001516.png"><code>Screenshot 2026-08-12 001516.png</code></a>): <b>Upload Secured Files</b>, <b>DROP &amp; SCAN</b> dropzone, <b>Security Status</b> telemetry, <b>Secured Files Dashboard</b> (<code>ii.pine</code> &amp; <code>smc_bot.log</code> marked <code>SAFE</code>), and local <b>Encrypted Tunnel</b> (<code>IndexedDB</code>).</sub></p>
</div>

> [!NOTE]
> **Repository Scope:** This repository preserves the **`SentinelVault v1.0` specification and live UI capture** (`README.md`, `assets/banner.svg`, `Screenshot 2026-08-12 001516.png`). Frontend application source modules (`src/`, `package.json`) have not been committed to this repository yet.

---

## 🔬 Five-Gate Screening Pipeline

```mermaid
flowchart TD
    G1["📥 Gate 1: File Drop<br/>Choose Files or DROP and SCAN"] --> G2{"📏 Gate 2: Size up to 10.00 MB?"}
    G2 -->|"Over Limit"| R1["🛑 Rejected — Exceeds 10.00 MB Cap"]
    G2 -->|"Within Cap"| G3{"🚫 Gate 3: 10 Blocked Extensions?"}
    G3 -->|"Blocked Type"| R2["🛑 Rejected — Dangerous Extension"]
    G3 -->|"Allowed Type"| G4["🧬 Gate 4: SHA-256 + AI Metadata<br/>Hash Reputation + Payload Inspection"]
    G4 -->|"Anomaly Found"| R3["⚠️ Flagged — Written to Security Logs"]
    G4 -->|"SAFE Verdict"| G5["🔐 Gate 5: Encrypted IndexedDB<br/>Zero-Server Browser Tunnel"]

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

## 🧰 Observed UI Telemetry & Tools

| 🖥️ Panel / Tool | ⚙️ Observed Capabilities (`Screenshot 2026-08-12 001516.png`) | 🔐 Security Property |
| --- | --- | --- |
| **📤 Upload Secured Files** | Drag-and-drop **`DROP and SCAN`** zone + file picker | `<= 10.00 MB` limit · pre-flight screening before storage |
| **📊 Security Status** | `Real-time Scanning: ACTIVE` · `AI Metadata Analysis: ENABLED` · `Hash Reputation Check: ONLINE` | Live `System Secure` header posture monitor |
| **🛡️ Threat Mitigation** | Pre-admission ruleset panel | Blocks `10` high-risk executable/script extensions · computes `SHA-256` checksums |
| **📁 Secured Files Dashboard** | Searchable card list (`Search secure repository...`) with `SAFE` badges, AI Analysis summary, size & hash preview | Clear risk verdict badge per uploaded artifact |
| **🔐 Encrypted Tunnel** | Local persistence (`IndexedDB`) + `VIEW SECURITY LOGS` trigger | Browser-isolated storage; zero raw file bytes sent externally |

---

## 📁 Committed Repository Files

```text
file-secure-check/
├── assets/
│   └── banner.svg                    # 🔬 Forensic laser scan SVG banner
├── Screenshot 2026-08-12 001516.png  # 🖼️ Live SentinelVault v1.0 UI screenshot
└── README.md
```
