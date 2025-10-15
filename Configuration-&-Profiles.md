# ⚙️ Configuration & Profiles — Customize Hardening

## Profiles
| Name | Description |
|------|--------------|
| `desktop` | Balanced defaults for workstations |
| `server` | Stricter SSH, minimal services |
| `minimal` | Only logging & auditd |

## File Locations
- `/etc/default/linux-setup` — global vars (`LS_REPO`, `LOG_DIR`)
- `security/profiles/` — per-profile JSON/YAML definitions
- `/var/backups/linux-setup/` — config backups

➡️ Next: [📅 Scheduling & Automation](Scheduling-&-Automation)
