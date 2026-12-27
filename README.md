<div align="center">

<img src="assets/banner.svg" alt="SentinelVault: local-first file screening and IndexedDB storage" width="100%">

<br>

**Local-first secure file screening, SHA-256 integrity hashing, AI metadata inspection, and encrypted browser storage (`SentinelVault v1.0`).**

![SentinelVault](https://img.shields.io/badge/SentinelVault-v1.0_UI_Showcase-2563EB?style=for-the-badge)
![Storage](https://img.shields.io/badge/Storage-IndexedDB_Local--First-0F766E?style=for-the-badge)
![Hashing](https://img.shields.io/badge/Hashing-SHA--256-D97706?style=for-the-badge)
![Repo Status](https://img.shields.io/badge/Repo-Docs_%2B_UI_Preview-7C3AED?style=for-the-badge)

[**💡 Overview**](#-overview) &nbsp;•&nbsp; [**✨ Features**](#-features) &nbsp;•&nbsp; [**🖼️ UI Preview**](#-ui-preview) &nbsp;•&nbsp; [**🚀 Quick Start**](#-quick-start) &nbsp;•&nbsp; [**🧩 Architecture**](#-architecture)

</div>

---

## 💡 Overview

**SentinelVault** (`file-secure-check`) is a privacy-focused, local-first secure file storage and security analysis interface designed to validate uploads, inspect metadata anomalies, compute cryptographic hashes, and keep user files inside local browser storage (`IndexedDB`).

> [!NOTE]
> **Repository Scope:** This repository currently contains the `SentinelVault v1.0` documentation and live UI capture (`Screenshot 2026-08-12 001516.png` from the `mxcro.netlify.app` deployment preview). Frontend application source files (`src/`, `package.json`) are not yet committed to this repository.

---

## 🧭 File Security & Screening Flow

```mermaid
flowchart LR
    A(["📂 Choose / Drop File<br/>Max 10.00 MB"]) --> B(["🚧 Extension & Size Gate<br/>10 Blocked Types"])
    B -->|"Allowed"| C(["🔍 Real-Time Scanning<br/>Malware & Script Check"])
    B -->|"Rejected"| X(["🛑 Blocked & Logged<br/>Security Status"])
    C --> D(["🧠 AI Metadata Analysis<br/>Anomaly Inspection"])
    D --> E(["#️⃣ Hash Verification<br/>SHA-256 & Reputation"])
    E -->|"SAFE"| F(["🔐 Encrypted Tunnel<br/>Local IndexedDB Vault"])
    classDef blue fill:#2563eb,stroke:#93c5fd,color:#fff
    classDef amber fill:#d97706,stroke:#fcd34d,color:#fff
    classDef violet fill:#7c3aed,stroke:#c4b5fd,color:#fff
    classDef teal fill:#0f766e,stroke:#5eead4,color:#fff
    classDef red fill:#dc2626,stroke:#fca5a5,color:#fff
    class A,B blue
    class C amber
    class D,E violet
    class F teal
    class X red
```

---

## ✨ Features

### 🔒 Documented & Previewed Security Controls

<table>
<tr>
<td width="50%" valign="top">

#### 🛡️ Real-Time File Screening (`ACTIVE`)
Screens dropped or selected files for malware signatures and suspicious embedded scripts before admitting them into the Secured Files Dashboard.

</td>
<td width="50%" valign="top">

#### 🧠 AI Metadata Analysis (`ENABLED`)
Inspects file metadata for anomalous or suspicious characteristics and displays per-file verdicts (e.g., `SAFE` status cards) right in the vault dashboard.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### #️⃣ Cryptographic Hashing & Reputation (`ONLINE`)
Computes `SHA-256` file digests for integrity validation alongside hash reputation checks (and MD5 digest preview on stored file cards).

</td>
<td width="50%" valign="top">

#### 🚧 Extension & Size Enforcement
Enforces strict ingestion limits (`10` blocked dangerous file extension types and a `10.00 MB` maximum upload size cap).

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🔐 Local-First Encrypted Tunnel (`IndexedDB`)
Retains uploaded file data locally inside encrypted browser `IndexedDB` storage rather than persisting sensitive payloads on external servers.

</td>
<td width="50%" valign="top">

#### 📜 Centralized Dashboard & Security Logs
Provides repository search, security posture indicators (`System Secure` / `ALL SYSTEMS NOMINAL`), and an integrated **View Security Logs** audit drawer.

</td>
</tr>
</table>

### 📋 Module Reference

| Module | Documented Role | Observed Controls |
| :--- | :--- | :--- |
| **Upload Secured Files** | Controlled ingestion via button or `DROP & SCAN` zone | `Choose Files to Secure`, `10.00 MB` limit |
| **Threat Mitigation** | Pre-storage validation and risk filtering | `10` blocked extension types, malware/script scan |
| **Security Status** | Live telemetry panel for active protections | Real-time Scanning, AI Metadata Analysis, Hash Reputation |
| **Secured Files Dashboard** | Per-file cards with classification & digest summary | `SAFE` badges, AI Analysis summary, file size & date |
| **Encrypted Tunnel** | Local browser persistence & audit visibility | Browser `IndexedDB` storage + `VIEW SECURITY LOGS` |

---

## 🖼️ UI Preview

Captured from the `SentinelVault v1.0` deployment preview (`Screenshot 2026-08-12 001516.png`):

![SentinelVault v1.0 UI Preview](Screenshot%202026-08-12%20001516.png)

---

## 🚀 Quick Start

Since only documentation and the UI preview screenshot are currently stored in this repository, you can clone and inspect the assets locally:

```bash
git clone https://github.com/mxcro-exe/file-secure-check.git
cd file-secure-check
```

> [!TIP]
> Once the frontend source code (`src/` and `package.json`) is pushed to this repository, standard Node.js setup (`npm install` and `npm run dev`) will apply.

---

## 🧩 Architecture

```mermaid
flowchart LR
    U["👤 User<br/>Drag & Drop / File Picker"] --> UI["🖥️ SentinelVault UI<br/>Upload Zone & Dashboard"]
    UI --> GATE["🚧 File Security Layer<br/>10 Blocked Ext & 10 MB Cap"]
    GATE --> SCAN["🔎 Analysis Layer<br/>Malware Scan, AI Metadata & SHA-256"]
    SCAN -->|"SAFE"| DB["💾 Browser IndexedDB<br/>Local Encrypted Tunnel"]
    SCAN --> LOG["📜 Security Logs<br/>Threat Status & Audit Trail"]
    classDef blue fill:#2563eb,stroke:#93c5fd,color:#fff
    classDef amber fill:#d97706,stroke:#fcd34d,color:#fff
    classDef violet fill:#7c3aed,stroke:#c4b5fd,color:#fff
    classDef teal fill:#0f766e,stroke:#5eead4,color:#fff
    class U,UI blue
    class GATE amber
    class SCAN violet
    class DB,LOG teal
```

<details>
<summary><b>📁 Project Structure</b></summary>

<br>

```text
file-secure-check/
├── assets/
│   └── banner.svg                   # Custom 1200x360 SentinelVault SVG banner
├── Screenshot 2026-08-12 001516.png # SentinelVault v1.0 UI dashboard preview
└── README.md                        # Documentation, flow diagrams, and UI overview
```

</details>

---

<div align="center">

**SentinelVault — Security First • Privacy Focused • Local-First** 🔐

</div>
