# How-to-create-an-Inbound-Firewall-Rule-for-Port-1433-in-Windows-Server-2019-2022-2025-


This tell us about the Following things:

* How to create an Inbound Firewall Rule for Port 1433 in Windows Server 2019, 2022, 2025?
* Creating an Inbound Firewall Rule for Port 1433
* How to enable Port 1433 in the Windows Server? 

---

### Method 1: Windows Firewall GUI

1. Open **Windows Defender Firewall with Advanced Security**
2. Select **Inbound Rules → New Rule**
3. Choose **Port**
4. Select **TCP** and specify **1433**
5. Allow the connection
6. Apply appropriate profiles
7. Name the rule:

   ```
   SQL Server TCP 1433
   ```

---

### Method 2: PowerShell (Recommended)

```powershell
New-NetFirewallRule `
  -DisplayName "SQL Server TCP 1433" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 1433 `
  -Action Allow
```

---

### Method 3: Command Prompt (netsh)

```cmd
netsh advfirewall firewall add rule name="SQL Server TCP 1433" dir=in action=allow protocol=TCP localport=1433
```

---




