
You can keep your current version but add:

* **Systemd debugging**
    
    ```bash
    sudo journalctl -u security-check.service -b
    ```
    
* **D-Bus introspection**
    
    ```bash
    busctl introspect org.astrapi.LinuxSetup1 /org/astrapi/LinuxSetup1
    ```
    
