### How to enable **gpedit.msc** in **Windows 11 Home**

Windows 11 Home does not include the Group Policy Editor by default. You can enable it using built-in packages or a batch script.

**Steps (manual via DISM)**

1. Open **Command Prompt (Admin)**.
2. Run each command in order:

```bat
FOR %F IN ("%SystemRoot%\servicing\Packages\Microsoft-Windows-GroupPolicy-ClientTools-Package~*.mum") DO (DISM /Online /NoRestart /Add-Package:"%F")
```

```bat
FOR %F IN ("%SystemRoot%\servicing\Packages\Microsoft-Windows-GroupPolicy-ClientExtensions-Package~*.mum") DO (DISM /Online /NoRestart /Add-Package:"%F")
```

3. Restart the PC.
4. Press **Win + R**, type `gpedit.msc`, and press **Enter** to open it.

**Alternative (batch script)**

1. Download a trusted **gpedit enabler .bat** file (for example from MajorGeeks).
2. Right-click and **Run as administrator**.
3. Restart and open `gpedit.msc`.

**Notes**

* Always create a system restore point before modifying system components.
* Some policies may not work fully on Home even after enabling gpedit. ([Windows OS Hub][1])
* Upgrading to Windows 11 Pro is the official way to get gpedit built-in.

[1]: https://woshub.com/group-policy-editor-gpedit-msc-for-windows-10-home "Enable Group Policy Editor (gpedit.msc) on Windows 10/11 Home Edition"