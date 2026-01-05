### Restore a Linux bootable USB to a standard Windows USB (DiskPart)

Use this to erase Linux partitions and restore a standard Windows layout.

> ⚠️ **Warning:** Selecting the wrong disk will permanently erase it.

1. Open **Windows Terminal (Admin)** and start DiskPart:

```bat
diskpart
```

2. Identify the USB by **size** and select it:

```bat
list disk
select disk N
```

3. (Optional) Convert to a standard partition table:

```bat
convert mbr
```

* If `convert mbr` fails with "The specified disk is not convertible", skip this step.

4. Recreate a usable Windows partition:

```bat
clean
create partition primary
list volume
select volume M
format fs=exfat quick label=USB
assign
exit
```

### Notes

* If `clean` returns `Access is denied`, [Windows Defender ransomware protection may be blocking DiskPart](https://superuser.com/a/1681382). Temporarily disable **Windows Defender Controlled folder access**, then retry.

* For maximum compatibility, use **FAT32**:

```bat
format fs=fat32 quick label=USB
```

* Keep volume labels simple. Labels with spaces may fail.

### Validation

* Open **Disk Management** and confirm one primary partition with a drive letter.