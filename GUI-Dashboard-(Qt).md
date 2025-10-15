### 🖥️ GUI-Dashboard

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

➡️ See also [⚙️ Configuration & Profiles](Configuration-&-Profiles)
