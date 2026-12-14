<div align="center">

<img src="logo.png" alt="Quaero by Tezhalabs Logo" width="110" />

# Quaero

---

**A Modern, Fast, Enterprise-Ready Desktop Database Client & SQL Workspace — by Tezhalabs**

[![Release](https://img.shields.io/github/v/release/murtezha/Quaero?style=flat&logo=github&label=Release&color=2563eb)](https://github.com/murtezha/Quaero/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-0f172a?style=flat&logo=windows)](https://github.com/murtezha/Quaero/releases)
[![Databases](https://img.shields.io/badge/Databases-PostgreSQL%20%7C%20Oracle%20%7C%20MySQL%20%7C%20MSSQL-0284c7?style=flat&logo=postgresql&logoColor=white)](#supported-databases)
[![Storage](https://img.shields.io/badge/Storage-SQLite%20%2B%20AES--256--GCM-059669?style=flat&logo=sqlite&logoColor=white)](#security--data-storage)
[![Auto Update](https://img.shields.io/badge/Auto--Update-Built--In-7c3aed?style=flat)](#download--installation)

[Download Latest Release](https://github.com/murtezha/Quaero/releases/latest) · [Key Features](#-key-features) · [Supported Databases](#️-supported-databases) · [Installation](#-download--installation)

</div>

---

## ✨ Key Features

- **🔐 Encrypted Connection Manager** — Save PostgreSQL, Oracle, MySQL, and SQL Server profiles locally in SQLite with **AES-256-GCM** credential encryption, Quick Fill from Connection URI, and 1-click **Test Connection**.
- **🗂️ Resizable Object Explorer** — Browse schemas, Tables, Views, Materialized Views, Functions, Procedures, Triggers, and Indexes with instant search filtering.
- **📊 Data Viewer & Inline Editor** — Server-side pagination, sorting, dynamic filtering, JSON/long-text cell inspector, plus **inline cell editing**, **Add Row**, and **Delete Row** inside safe transactions.
- **📝 Toad-Style SQL Editor & Autocomplete** — Multi-tab persisted SQL workspace with resizable Result Grid (*Compact / 50-50 / Maximize*), **SQL Autocomplete & Code Templates** (`Ctrl+Space`, custom Auto Replace triggers), SQL Formatter, and **`F4`** quick-inspect shortcut.
- **🔎 DDL / Source Viewer** — SQL & PL/SQL syntax highlighting, **Code Folding** (`DECLARE`, `BEGIN ... END`, `IF`, `LOOP`), and **Find in Code**.
- **⚖️ Cross-Connection Compare DB** — Diff schemas, routines, and table data across environments (Dev / Staging / Prod).
- **📦 Streaming Export, Flexible Import & Schema Backup** — Export to **CSV / JSON / NDJSON / SQL**, 4-step **Import Wizard** (**Append / Upsert / Truncate & Replace**), and FK-ordered **PostgreSQL Schema Backup & Restore**.
- **📈 Live DBA Monitoring** — **Session Browser** (active queries, locks, waits & kill sessions), **Tablespaces & Storage Usage**, and **Oracle Jobs** (`DBMS_SCHEDULER` / `DBMS_JOB`).
- **🎨 VS Code-Inspired Themes** — Light, Dark+, One Dark Pro, Dracula, Monokai, Nord, and more.
- **🔄 Built-In Auto-Update** — Automatic update checks with 1-click background download and seamless restart on Windows.

---

## 🗄️ Supported Databases

| Engine | Mode | Highlights |
| :--- | :--- | :--- |
| **PostgreSQL** | Native + Streaming | Schema Explorer, Streaming Export, FK-Ordered Backup & Restore |
| **Oracle Database** | **Thin Mode** | Zero Oracle Instant Client required, PL/SQL Compiler, Jobs & Sessions |
| **MySQL / MariaDB** | Native | Tables, Views, Routines, Inline Data Grid & SQL Runner |
| **Microsoft SQL Server** | Native | Schema & Object Explorer, Query Runner & Cross-DB Compare |

---

## 📥 Download & Installation

Download the latest installer from [**Releases**](https://github.com/murtezha/Quaero/releases/latest):

### Windows (`.exe`)
1. Download `Quaero-Setup-<version>-x64.exe`.
2. Run the installer and follow the setup wizard.
3. Future updates are delivered automatically inside **Quaero → About → Software Updates** (no manual reinstall required).

### macOS (`.dmg`)
1. Download `Quaero-<version>-arm64.dmg`.
2. Open the `.dmg` file and drag **Quaero** into **Applications**.
3. On first launch, right-click **Quaero → Open** (or allow via **System Settings → Privacy & Security**).

---

## 🔒 Security & Data Storage

All connection profiles and encrypted credentials stay **100% local** on your machine:
- **Windows:** `%APPDATA%\Quaero\data\`
- **macOS:** `~/Library/Application Support/Quaero/data/`

> Updating **Quaero** will never erase your saved connections, encrypted passwords, SQL tabs, or settings.

---

<div align="center">

Made with precision by **Tezhalabs** · Copyright © 2026 Tezhalabs

</div>
