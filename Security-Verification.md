## 🔒 Security Verification & Falco Setup – Documentation for `linux-setup`

This guide explains how to **verify**, **install**, and **validate** the security stack in your `linux-setup` project—with a focus on **Falco**.

---

### 🧪 Step 1: Pre-Installation Check – What’s Missing?

Before installing anything, check what security components are already present:

```bash
# Run the verification script
bash scripts/verify-security-json.sh

# View the JSON report (requires jq)
cat ~/tmp/linux_setup_security_report.json | jq .
```

**What it checks:**
- Installed packages (`lynis`, `rkhunter`, `chkrootkit`, `ufw`, `fail2ban`, `falco`, `auditd`)
- Presence of binaries in `$PATH`
- Status of systemd services (`falco-modern-bpf.service`, `auditd.service`, etc.)
- Validity of your custom Falco rules (`/etc/falco/falco_rules.local.yaml`)

> 💡 The JSON report includes ready-to-run commands under `.commands` to install missing packages or enable services.

---

### ⚙️ Step 2: Install the Full Security Stack

Install all recommended security tools in one go:

```bash
bash scripts/install-security.sh
```

This script installs and configures:
- **Lynis** – system hardening auditor  
- **RKHunter & chkrootkit** – rootkit scanners  
- **Falco** – real-time behavioral monitoring  
- **auditd** – kernel-level audit logging  
- **UFW & Fail2ban** – network hardening  
- **Logrotate** for security reports  
- **Systemd timer** for weekly automated checks

> 📌 On Arch/Manjaro, `falco` and `chkrootkit` are installed from the AUR. On Debian/Ubuntu, official repos are used.

---

### 🔍 Step 3: Verify Falco Is Working Correctly

After installation, confirm Falco is active and your rules are valid.

#### 3.1 Check if Falco is running

```bash
systemctl status falco-modern-bpf.service falco-bpf.service falco.service --no-pager
```

✅ Expected: one of these units is **active (running)**.

#### 3.2 Validate your Falco rules

```bash
sudo falco --validate /etc/falco/falco_rules.local.yaml
```

✅ Expected output:  
```
falco_rules.local.yaml: Ok
```

> ❌ Common issues: unquoted strings, invalid macros, or missing event types. Use the provided rules as a reference.

#### 3.3 Test a rule (optional)

Trigger the “Write Executable in Temp Directory” rule:

```bash
echo '#!/bin/bash' > /tmp/test.sh && chmod +x /tmp/test.sh
/tmp/test.sh
```

Check if Falco detected it:

```bash
journalctl -u falco-modern-bpf.service -S -5m --no-pager | grep "Executable-looking file"
```

---

### 📊 Step 4: Generate a Security Report Manually

The weekly report runs via `security-check.timer`, but you can trigger it anytime:

```bash
sudo systemctl start security-check.service
ls -lt /var/log/linux-setup/security_check_*.log | head -n 1 | xargs cat
```

The report includes:
- Lynis audit findings  
- RKHunter warnings  
- Open network ports (`ss -tulpn`)  
- Active network processes (`lsof`)  
- Firewall status (`ufw status`)  
- Falco service health  

---

### 🔄 Step 5: Final Verification

After installation, run the verifier again to confirm everything is in place:

```bash
bash scripts/verify-security-json.sh
```

✅ The final report should show:
- All packages installed  
- All binaries in `$PATH`  
- All services **running**  
- Falco rule validation = **ok**

---

### 📁 Key Files & Paths

| Purpose | Path |
|--------|------|
| Custom Falco rules | `/etc/falco/falco_rules.local.yaml` |
| Auditd rules | `/etc/audit/rules.d/99-linux-setup.rules` |
| Fail2ban config | `/etc/fail2ban/jail.d/linux-setup.conf` |
| Weekly reports | `/var/log/linux-setup/security_check_*.log` |
| Report script | `/usr/local/bin/security_check.sh` |
| Systemd timer | `security-check.timer` |

---

With this workflow, you get a **reproducible, verifiable, and secure Linux baseline**—perfect for developers, homelabs, or production-ready systems. 🚀

> ✅ Tip: Combine `verify-security-json.sh` + `install-security.sh` in automation (e.g., CI, provisioning) for zero-touch secure deployments.