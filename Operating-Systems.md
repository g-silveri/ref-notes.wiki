# Windows

***

## Terminal

### Commands

Update all installed apps, accepting all necessary agreements:

```cmd
winget upgrade --all --include-unknown --accept-source-agreements --accept-package-agreements
```

Restore Windows system integrity without losing data (non-destructive repair commands):

1.  DISM repair (repairs corruption in the system image)

    ```cmd
    DISM /Online /Cleanup-Image /RestoreHealth
    ```

1.  SFC scan (verifies and fixes corrupted or missing system files)

    ```cmd
    sfc /scannow
    ```

1.  Re-register built-in apps (fixes broken UWP apps)

    ```powershell
    Get-AppxPackage -AllUsers | Where-Object {
        Test-Path "$($_.InstallLocation)\AppXManifest.xml"
    } | ForEach-Object {
        Add-AppxPackage -DisableDevelopmentMode -Register "$($_.InstallLocation)\AppXManifest.xml"
    }
    ```

1.  Component cleanup (frees space by removing old system update backups)
    ```cmd
    DISM /Online /Cleanup-Image /StartComponentCleanup /ResetBase
    ```