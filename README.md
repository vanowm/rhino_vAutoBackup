# vAutoBackup  ·  v26.7.23.1911

vAutoBackup is a Rhino 8 and Rhino 9 plug-in for verified periodic and one-shot backups of the active document.

## Features

- Starts periodic backups automatically when configured.
- Supports immediate one-shot backups and runtime start/stop controls.
- Skips unchanged documents when requested.
- Writes each backup to a temporary archive, verifies that Rhino can reopen it, and only then promotes it to the final `.3dm` file.
- Preserves source-relative folders for saved documents and gives unsaved documents timestamped names.
- Optionally removes older matching backups while retaining the configured count.

## Commands

| Command | Purpose |
| --- | --- |
| `vAutoBackup` | Open the command-line menu for OneShot, Start, Stop, Status, and Options. |
| `vAutoBackupOneShot` | Create a verified backup immediately. |
| `vAutoBackupStart` | Start the periodic monitor. |
| `vAutoBackupStop` | Stop the periodic monitor. |
| `vAutoBackupStatus` | Report monitor state and the next scheduled backup. |
| `vAutoBackupOptions` | Edit and immediately save backup settings. |

## Configuration

`vAutoBackup.config.json` is stored beside the plug-in DLL. Default values are included in the repository:

```json
{
  "backupRoot": "D:\\Backup\\Rhino",
  "intervalMinutes": 10.0,
  "enableCleanup": true,
  "keepLast": 100,
  "skipIfUnchanged": true,
  "logLevel": "Info",
  "autoStart": true
}
```

Available log levels are `Errors`, `Info`, and `Verbose`. Settings changed through `vAutoBackupOptions` are saved immediately.

During every build, missing default properties are merged into the existing config in each framework output. Existing values and configured entries are never replaced.

## Build

From the repository folder:

```powershell
.\build.ps1
```

The default Release build targets Rhino 8 / .NET 10 and never commits or pushes. Maintainers can use `.\build.ps1 -Publish` to build all three variants, sign and push the release commit when needed, and publish their GitHub release packages.

## Installation

The Release plug-ins are:

- `bin/Release/Rhino8/net7.0-windows/vAutoBackup.dll` for Rhino 8
- `bin/Release/Rhino9/net10.0-windows/vAutoBackup.dll` for Rhino 9

Load it with Rhino's Plug-in Manager and keep `vAutoBackup.config.json` beside the DLL when deploying custom defaults.

Runtime diagnostics are written to `vAutoBackup.log` beside the loaded DLL. The file is cleared at startup and begins with the Rhino and plug-in versions.

## Versioning

Build versions use `yy.m.d.hmm`, derived from the newest C# source file rather than the compile time.

## License

Released under the [MIT License](LICENSE).
## Host-Isolated Installation

The installed DLLs, settings, logs and companion files live directly in bin/Release/Rhino8/net7.0-windows, bin/Release/Rhino8/net10.0-windows and bin/Release/Rhino9/net10.0-windows. Rhino 8 variants reference the Rhino 8 SDK; Rhino 9 references Rhino 9. There is no separate deployment directory or post-build copying step. Debug outputs and compiler caches remain separate by host/runtime.

For existing installations, Register.ps1 -Register validates all three DLLs, restores the per-user startup registration request, and updates plug-in/toolbar paths silently. Use -IncludeMachine as an administrator to repair existing machine-wide entries too. Previous values are backed up under backups/registration. Run registration from ordinary Windows PowerShell or from Rhino, not a Codex Windows sandbox: its registry view can differ from Rhino, so sandbox writes are refused. Confirm discovery after a normal Rhino restart; an in-process test does not verify desktop startup. Subsequent builds update the same registered files. Existing configuration values are preserved while missing defaults are added; existing toolbars are never overwritten. Close Rhino before updating a locked Release DLL, run build.ps1 once, then reopen Rhino. Use Debug for verification while Release is in use. The global material database and Rhino-native settings remain in their existing stores.

`build.ps1` builds and validates only Rhino 8 / .NET 10, without Git operations. Local Debug builds also target only Rhino 8 / .NET 10. Use `-Publish` for all three release variants: Rhino 8 / .NET 10, Rhino 8 / .NET 7, and Rhino 9 / .NET 10. The build checks locks and versions only for the selected outputs; `-Rebuild` forces recompilation when their C#-derived versions are unchanged. Publishing current outputs runs the metadata-only targets. GitHub release packages contain the three validated DLLs and separate Rhino 8/9 ZIPs with repository defaults, help, toolbars and notices, never installed profiles or logs.

The build script highlights each completed Rhino and .NET variant in green as it finishes. Skipped variants do not show completion lines.
