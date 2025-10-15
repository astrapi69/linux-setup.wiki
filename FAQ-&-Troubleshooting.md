
You can keep your current version but add:

* **Systemd debugging**
    
    ```bash
    sudo journalctl -u security-check.service -b
    ```
    
* **D-Bus introspection**
    
    ```bash
    busctl introspect org.astrapi.LinuxSetup1 /org/astrapi/LinuxSetup1
    ```
    
## ❌ “latest.md not found” when opening the report

When you run

```bash
xdg-open ~/linux-setup-report/latest.md
```

and see an error like:

```
gio: file:///home/astrapi69/linux-setup-report/latest.md:
Fehler beim Holen der Informationen für Datei ...
Datei oder Verzeichnis nicht gefunden
```

it simply means the **first report hasn’t been generated yet**.

### ✅ Fix

1. **Run the initial provisioning or audit**

   ```bash
   cd ~/linux-setup
   sudo bash scripts/provision-security.sh
   ```

   This performs the first audit, installs required tools,
   and generates `~/linux-setup-report/latest.md`.

2. **Verify the file now exists**

   ```bash
   ls -l ~/linux-setup-report/
   ```

   You should see something like:

   ```
   latest.md
   security_check_2025-10-15.md
   ```

3. **If the directory is missing**, create it manually:

   ```bash
   mkdir -p ~/linux-setup-report
   ```

4. **Still empty?**
   Check the logs instead:

   ```bash
   ls -lt /var/log/linux-setup/ | head
   sudo tail -n 50 /var/log/linux-setup/security_check_*.log
   ```

### 💡 Tip

You can always force a standalone audit and create a new report manually:

```bash
sudo bash scripts/verify-security-json.sh
jq -r '.summary' /tmp/linux_setup_security_report.json > ~/linux-setup-report/latest.md
```

