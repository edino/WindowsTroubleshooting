# WindowsTroubleshooting

Small scripts and notes for Windows problems, mostly from 2018 to 2022, for Windows 7 and 10.

**Read a script before you run it.** Many need administrator rights, some delete files or settings, and several hold paths or addresses of my own computers.

> **Do not run `Fix_Drives_Show_Twice.cmd`.** It does not fix anything: it starts a hidden command stored in the registry, as malware does.
> The file for that problem is `Fix_Drives_Show_Twice.bat`.

## Windows Update and system files

| File | What it does |
|---|---|
| `FixUpdate.bat`, `WUReset.bat` | reset Windows Update |
| `Dism_RestoreHealth.cmd`, `SFC-DismRestoreHealth.cmd` | check and repair Windows. The first expects the Windows disc in `V:` |
| `Update.cmd` | installs a list of Windows 7 updates from my own folders |
| `Performance.cmd` | clean-up, disk check, defragmentation and system file check of C:, D: and E: |
| `ResetPolicies_Windows10.bat` | **deletes all policies** from the registry |

## Explorer, taskbar, search and start

| File | What it does |
|---|---|
| `Fix_Drives_Show_Twice.bat` | drives shown twice in Explorer |
| `Rebuild_Icon_Cache.bat`, `ResetIconCache.cmd` | rebuild the icons. **The second restarts the computer at once** |
| `Show_badges_on_taskbar_buttons.bat`, `Hide_badges_on_taskbar_buttons.bat` | badges on the taskbar |
| `Reset_Windows_Index.bat`, `defrag_windows_search.bat` | reset or shrink the search index |
| `Turn_On_Fast_Startup.bat`, `Turn_Off_Fast_Startup.bat`, `Turn_On_or_Off_Fast_Startup.bat` | Fast Startup |
| `Device_Manager.cmd` | opens Device Manager, meant to show hidden devices too |

## Cloud drives and files

| File | What it does |
|---|---|
| `Add_Google_Drive_to_Navigation_Pane.bat` | Google Drive in Explorer's side panel |
| `OneDrive.cmd`, `Reset_OneDrive.cmd` | start or reset OneDrive |
| `OneDrive_Uninstall.cmd` | removes OneDrive **and deletes the OneDrive folder on the computer** |
| `WebClientyFileSizeLimitInBytes.cmd` | allows files up to 4 GB over WebDAV |
| `Del.cmd` | **deletes the folder you type, without asking again** |
| `DelGdrive.cmd` | for one of my own folders only |

## Network

| File | What it does |
|---|---|
| `SetIPStaticANDDNSGoogle.cmd`, `SetIPStaticANDDNSEdino.cmd` | fixed address and DNS; change the addresses to yours |
| `SetDNSGoogle.cmd`, `SetDNSDHCP.cmd`, `SetIPANDDNSDHCP.cmd` | DNS or automatic address. They hold curly quotes, which `netsh` does not take as quotes: correct them first |

## Security

| File | What it does |
|---|---|
| `windows_defender_enable.bat` | turns Microsoft Defender back on |
| `Enable_Windows_Security_notification_icon_for_all_users.cmd` | the Windows Security icon |

## Unfinished drafts

`SupportAccess.py`, `SupportAccess2.py`, `SupportAccess3.py`, `SupportAccess4.py`, `SupportAccess5.py`, `SupportAccess6.py` and `2SupportAccessID.sh`: menus for the support access of a Sophos Firewall.
They change nothing. `test.sh` is a menu example.

Scripts by others name their author in the first lines.

## License

GPL-3.0, see [LICENSE](LICENSE).
