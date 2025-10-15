# 🛡️ Linux Setup – Secure by Default

`linux-setup` is a **one-command security hardening tool** for Linux desktops and servers. It:

- Installs and configures essential security tools (UFW, Fail2ban, Lynis, auditd, Falco)
- Generates clear, human-readable reports with **next-step guidance**
- Offers a **GUI dashboard** to view findings and apply fixes safely
- Supports **scheduled audits** and **rollback-safe changes**

## 🚀 Quick Start
```bash
git clone https://github.com/astrapi69/linux-setup.git
cd linux-setup
sudo bash scripts/provision-security.sh