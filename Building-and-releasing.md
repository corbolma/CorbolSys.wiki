# Building and releasing

No Visual Studio or .NET SDK needed: it uses the .NET Framework 4.x C# compiler included in Windows (`csc.exe`). The code is therefore **C# 5** (no `$"..."`, `?.`, `=>` members, `nameof`).

## Files
| File | Content |
|---|---|
| `CorbolSys.cs` | the app: widget, tray, alerts, menu, settings, updates |
| `SysMonitor.cs` | data collection once per second (CPU, RAM, GPU, disks, network, temperature, battery, processes) and history |
| `Analysis.cs` | the 17 analysis checks, the conclusion and the report |
| `AnalysisForm.cs` | the analysis window and the conversation with the assistant |
| `DiskSpaceForm.cs` | the Disk space window (sizes computed in the background) |
| `CleanupForm.cs` | Disk cleanup: categories, measuring, deletion with the list of allowed folders |
| `SysTools.cs` | the read-only checks the assistant can request |
| `Ai.cs`, `AiLocal.cs`, `ClaudeCode.cs`, `AiSettingsForm.cs`, `Anon.cs` | AI assistant, taken from CorbolIp: services, local assistant, settings, anonymization |
| `Setup.cs` | the installer, which contains `CorbolSys.exe` as a resource |
| `Version.cs` | version shared by app and installer |
| `OldApp.cs` | move from the former name (AppSys): moves the data and removes the old installation |
| `Lang.cs` | interface language (`L.T`, `L.F`), shared by app and installer |
| `lang\*.txt` | translations into other languages, embedded automatically by the build; see [[Languages and translations|Languages-and-translations]] |
| `lang-check.ps1` | regenerates `lang\_template.txt` and checks the translations |
| `make-icon.ps1` | generates `corbolsys.ico` and `icon-preview.png` |
| `build.bat` | builds `CorbolSys.exe` |
| `build-installer.bat` | builds app + installer into `dist\CorbolSys-Setup-X.Y.Z.exe` and prints its SHA-256 |
| `bump-version.ps1` | updates the version in `Version.cs` |

## Build
```bat
build.bat
build-installer.bat
```
Close CorbolSys before building (`CorbolSys.exe /exit`), otherwise the exe is locked.

Every visible text must be written in full with `L.T("italiano", "english")` (or `L.F(...)` with `{0}` placeholders); after adding or changing texts, run `lang-check.ps1`. See [[Languages and translations|Languages-and-translations]].

## New version
```bat
build-installer.bat patch     :: 1.0.0 -> 1.0.1
build-installer.bat minor     :: 1.0.1 -> 1.1.0
build-installer.bat 2.0.0     :: explicit version
```

## Publishing a release
```bat
git commit -am "1.0.1: ..."
git push
gh release create v1.0.1 dist\CorbolSys-Setup-1.0.1.exe --title "CorbolSys 1.0.1" --notes-file notes.md
```
In the notes write the line `SHA-256: <hash>` printed by `build-installer.bat` (it is also in `dist\CorbolSys-Setup-X.Y.Z.sha256.txt`): the in-app update only downloads the installer from the repository's releases and only runs it if the hash matches.

## Development commands
| Argument | Effect |
|---|---|
| `/report <file>` | full analysis saved to a file, without a window |
| `/snapshot <file>` | PNG image of the widget after a few seconds, then exits (no tray, settings not saved) |
| `/snapshot <file> analysis` | image of the analysis window once the checks are done |
| `/snapshot <file> space [folder]` | image of the Disk space window once the calculation is done |
| `/snapshot <file> cleanup` | image of Disk cleanup once measured (deletes nothing) |
| `/snapshot <file> ai` | as above, after *Explain with AI* with the assistant configured; the answer text goes to `<file>.txt` |
