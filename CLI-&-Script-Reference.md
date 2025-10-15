
### 🧰 `CLI-&-Script-Reference.md`

> _For power users automating or debugging._

```markdown
# 🧰 CLI & Script Reference — Command Overview

| Script | Function | Type |
|--------|-----------|------|
| `provision-security.sh` | Full system hardening (idempotent) | Core |
| `verify-security-json.sh` | Audit only → JSON output | Verification |
| `install-security.sh` | Install required packages | Setup |
| `linux-setup-ui.sh` | Text-based menu (TUI) | Interface |
| `install-falco.sh` | Falco runtime setup | Optional |

## Modes
```bash
sudo bash scripts/provision-security.sh audit --profile desktop --quick
sudo bash scripts/provision-security.sh harden --profile server
```

JSON Output
-----------

Located in `/var/log/linux-setup/provision-security_*.json`

➡️ For GUI usage, see [🖥️ GUI Dashboard (Qt)](GUI-Dashboard-(Qt))

```

---

### 🖥️ `GUI-Dashboard-(Qt).md`

> *Complements your new `gui/app.py` & `main_window.py`.*

```markdown
# 🖥️ GUI Dashboard (Qt) — Visual Security Control

## 📦 Setup
```bash
python3 -m venv ~/.venvs/linux-setup-gui
source ~/.venvs/linux-setup-gui/bin/activate
pip install PySide6 dbus-next qasync
```

▶️ Launch
---------

```bash
python gui/app.py
```

### Features

* 🔍 List audit findings
    
* 🛠️ Apply fixes (async)
    
* 📄 Open `latest.md` report
    
* 🕓 Auto-refresh on audit complete
    

The GUI communicates with the backend via **D-Bus** (`org.astrapi.LinuxSetup1`).
