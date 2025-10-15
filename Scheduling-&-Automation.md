# 📅 Scheduling & Automation — Daily Security Checks

`linux-setup` installs a **systemd timer** that runs daily.

## Service Units
| Unit | Purpose |
|------|----------|
| `security-check.service` | Executes `verify-security.sh` |
| `security-check.timer` | Runs daily @ 07:00 |

Manage them:
```bash
sudo systemctl list-timers | grep security-check
sudo systemctl start security-check.service
```

### CI Integration

Use `verify-security-json.sh` for machine-readable reports in pipelines.

➡️ Continue: [🔍 Audit & Reporting](Audit-&-Reporting)
