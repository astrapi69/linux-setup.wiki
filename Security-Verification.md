# 🔒 Security Verification, Falco Setup & TUI – *linux-setup* Guide

This guide explains how to **verify**, **install**, and **validate** the security stack in your `linux-setup` project — now with a **text-based UI (TUI)** to orchestrate everything interactively.

---

## 🖥️ New: Linux-Setup TUI (Interactive “GUI”)

The **TUI launcher** lets you run checks, install components, apply fixes, manage services, and view logs — all from a menu.

### Prerequisites

```bash
# Debian/Ubuntu
sudo apt-get install -y whiptail jq

# Manjaro/Arch
sudo pacman -S --needed dialog jq   # 'dialog' is an acceptable fallback

# Fedora/RHEL
sudo dnf install -y newt jq         # 'newt' provides whiptail

# openSUSE
sudo zypper install -y dialog jq
```

### Start the TUI

```bash
bash scripts/linux-setup-ui.sh
```

### What you can do in the TUI

* **Verify** – runs `verify-security-json.sh` and writes a machine-readable JSON report
* **Summary** – shows a compact status (✅/⚠/❌) from the last JSON
* **Apply** – runs the suggested package install and enables/starts services
* **Install** – installs the full security stack (`install-security.sh`, includes `jq` auto-install)
* **Single** – install one component (ufw, fail2ban, chkrootkit, rkhunter, lynis, falco, auditd, jq…)
* **Services** – status/start/stop/enable/disable systemd units
* **Logs** – quick viewers for Falco/Fail2ban/Auditd logs and the weekly security report
* **Falco-Val** – validates your local Falco rules file

> The TUI is SSH-friendly, safe for headless servers, and requires no web stack.

---

## 🧪 Step 1: Pre-Installation Check — What’s Missing?

Run the verification to see missing packages/services **before** installing anything:

```bash
bash scripts/verify-security-json.sh
cat ~/tmp/linux_setup_security_report.json | jq .
```

**It checks:**

* Installed packages: `lynis`, `rkhunter`, `chkrootkit`, `ufw`, `fail2ban`, `falco`, `auditd`
* Binaries present in `$PATH`
* Systemd services status (e.g. `falco-modern-bpf.service`, `auditd.service`, `fail2ban.service`, …)
* Falco rules validation (`/etc/falco/falco_rules.local.yaml`)

💡 The JSON report includes ready-to-run commands under `.commands` (install missing packages, enable/start services).

---

## ⚙️ Step 2: Install the Full Security Stack

Install all recommended tools in one go (the script auto-installs `jq` if missing):

```bash
bash scripts/install-security.sh
```

**This sets up:**

* **Lynis** – system hardening auditor
* **RKHunter & chkrootkit** – rootkit scanners
* **Falco** – runtime behavioral detection (with custom local rules)
* **auditd** – kernel-level audit logging
* **UFW & Fail2ban** – firewall + brute-force protection
* **Logrotate** – keeps reports manageable
* **Weekly systemd timer** – automated security reports

📌 On Arch/Manjaro, **Falco** and **chkrootkit** may come from AUR (handled automatically). On Debian/Ubuntu, official repos are used.

---

## 🔍 Step 3: Verify Falco Is Working

**3.1 Check active service**

```bash
systemctl status falco-modern-bpf.service falco-bpf.service falco.service --no-pager
```

✅ Expect **one** of these units to be `active (running)`.

**3.2 Validate custom rules**

```bash
sudo falco --validate /etc/falco/falco_rules.local.yaml
```

✅ Expected: `Ok`
❌ Common issues: unquoted strings, missing event types, undefined macros.

**3.3 Quick rule test (optional)**

```bash
echo '#!/bin/bash' > /tmp/test.sh && chmod +x /tmp/test.sh
/tmp/test.sh
journalctl -u falco-modern-bpf.service -S -5m --no-pager | grep "Executable-looking file"
```

---

## 📊 Step 4: Generate a Security Report Manually

The weekly report is automated by `security-check.timer`, but you can trigger it anytime:

```bash
sudo systemctl start security-check.service
ls -lt /var/log/linux-setup/security_check_*.log | head -n 1 | xargs cat
```

**Report includes:**

* Lynis audit findings
* RKHunter/chkrootkit warnings
* Open ports (`ss -tulpn`) and active network processes (`lsof`)
* Firewall status (`ufw status`)
* Falco service health

---

## 🔄 Step 5: Post-Install Verification

Run the verifier again to confirm the target state:

```bash
bash scripts/verify-security-json.sh
cat ~/tmp/linux_setup_security_report.json | jq .
```

✅ Expect:

* All packages installed
* All binaries present
* All services running
* `falco_rules_validation = "ok"`

---

## 🧩 One-Off Installers (CLI)

If you prefer discrete steps (also available via TUI → **Single**):

```bash
# Security tools
bash scripts/install-ufw.sh
bash scripts/install-fail2ban.sh
bash scripts/install-chkrootkit.sh
bash scripts/install-rootkit-rkhunter.sh
bash scripts/install-lynis.sh
bash scripts/install-falco.sh
bash scripts/install-auditd.sh

# Helper for JSON workflows
bash scripts/install-jq.sh
```

---

## 🧰 Non-Interactive Automation (CI/Provisioning)

Typical zero-touch sequence:

```bash
# 1) Verify and capture JSON
bash scripts/verify-security-json.sh --json-out /tmp/security_report.json

# 2) Apply fixes from JSON (example)
jq -r '.commands.install_packages // empty' /tmp/security_report.json | xargs -r -I{} bash -lc "{}"
jq -r '.commands.enable_services[]? '        /tmp/security_report.json | xargs -r -I{} bash -lc "{}"
jq -r '.commands.start_services[]? '         /tmp/security_report.json | xargs -r -I{} bash -lc "{}"

# 3) Install full stack (idempotent)
bash scripts/install-security.sh
```

---

## 🧭 Troubleshooting

* **Falco validation fails** → Check for typos in `falco_rules.local.yaml` (strings must be quoted; ensure event types like `evt.type = connect` are present).
* **chkrootkit fails to build on Arch** → The installer applies a patch on build failure; ensure `yay` can build AUR packages (base-devel present).
* **No weekly reports yet** → Timer just enabled? Trigger once: `sudo systemctl start security-check.service`.
* **JSON empty/invalid** → Ensure `python3` is present (used by the verifier to write valid JSON), and `jq` is installed to pretty-print.

---

## 📁 Key Files & Paths

| Purpose               | Path                                        |
| --------------------- | ------------------------------------------- |
| **TUI launcher**      | `scripts/linux-setup-ui.sh`                 |
| Falco rules (local)   | `/etc/falco/falco_rules.local.yaml`         |
| Auditd rules          | `/etc/audit/rules.d/99-linux-setup.rules`   |
| Fail2ban jail         | `/etc/fail2ban/jail.d/linux-setup.conf`     |
| Weekly reports        | `/var/log/linux-setup/security_check_*.log` |
| Report script         | `/usr/local/bin/security_check.sh`          |
| Systemd timer         | `security-check.timer`                      |
| JSON report (default) | `~/tmp/linux_setup_security_report.json`    |

---

With this workflow — **TUI or CLI** — you get a **reproducible, verifiable, and secure Linux baseline**, ideal for developers, homelabs, and production hosts. 🚀

✅ *Tip:* Use **`verify-security-json.sh` + `install-security.sh`** in CI/provisioning to achieve **zero-touch** secure deployments.
