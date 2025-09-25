# Windows

***

## Terminal

### Commands

Update all installed apps, accepting all necessary agreements:

```cmd
winget upgrade --all --include-unknown --accept-source-agreements --accept-package-agreements
```

Restore Windows system integrity without losing data:

1.  Repair system image

    ```cmd
    DISM /Online /Cleanup-Image /RestoreHealth
    ```

1.  Fix corrupted system files

    ```cmd
    sfc /scannow
    ```

1.  Re-register broken UWP apps

    ```powershell
    Get-AppxPackage -AllUsers | Where-Object {
        $_.SignatureKind -eq 'Store' -and
        $_.Publisher -like '*Microsoft*' -and
        (Test-Path "$($_.InstallLocation)\AppXManifest.xml")
    } | ForEach-Object {
        Try {
            Add-AppxPackage -DisableDevelopmentMode -Register "$($_.InstallLocation)\AppXManifest.xml" -ErrorAction Stop
        } Catch {
            # Silently ignore all registration errors
        }
    }
    ```

1.  Free space by removing old system update backups
    ```cmd
    DISM /Online /Cleanup-Image /StartComponentCleanup /ResetBase
    ```

You can't completely disable the C:\Users\Public folder — it's a core Windows feature — but you can lock it down so that:

No one (including you) can accidentally write to it.

Apps can't place files there.

It remains in place (required), but becomes functionally inert.

✅ Recommended: Make Public Read-Only and Hidden
1. Set it to Read-Only

Run this in Command Prompt (Admin):
    ```cmd
    attrib +r +s +h "C:\Users\Public"
    ```

+r: read-only

+s: system file

+h: hidden

This hides it from normal view and prevents casual edits.