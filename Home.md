> ⚠️ **This wiki has moved.** All documentation now lives in the main repository under [`docs/wiki/`](https://github.com/astrapi69/linux-setup/tree/develop/docs/wiki). This wiki is no longer maintained; please use the in-repo docs and update them via pull requests.

# 🛡️ Linux Setup – Secure by Default

> **Mission:** Bring enterprise-grade Linux security to every desktop, with one command.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Built with Python](https://img.shields.io/badge/Python-3.11+-yellow)](#)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](Contributing)

`linux-setup` is a **modular security-hardening tool** for Linux desktops and servers.  
It automates configuration, auditing, and reporting for key defensive tools.

### ✳️ Features
- 🔒 **Hardens**: UFW, Fail2ban, Lynis, auditd, Falco  
- 🧠 **Analyzes** system with actionable guidance  
- 🖥️ **GUI Dashboard** for live findings and fixes  
- 📅 **Scheduled audits** + rollback protection  
- 🧰 **CLI/TUI tools** for offline or headless systems  

---

## 🧭 Navigation
➡️ Start here: [⚡ Quick Start](Quick-Start)  
Then explore:

- [🔒 Security Verification, Falco & TUI](https://github.com/astrapi69/linux-setup/wiki/Security-Verification)
- [🖥️ GUI Dashboard (Qt)](https://github.com/astrapi69/linux-setup/wiki/GUI-Dashboard-(Qt))
- [🛡️ Hardening Guide](https://github.com/astrapi69/linux-setup/wiki/Hardening-Guide)
- [🧰 CLI & Script Reference](https://github.com/astrapi69/linux-setup/wiki/CLI-&-Script-Reference)
- [❓ FAQ & Troubleshooting](FAQ-&-Troubleshooting)
- [💡 Contributing](Contributing)

```mermaid
flowchart TD
    subgraph User
    CLI --> Backend
    GUI --> Backend
    end
    Backend -->|D-Bus| Daemon
    Daemon --> SystemTools[UFW / Fail2ban / Lynis / auditd]
```