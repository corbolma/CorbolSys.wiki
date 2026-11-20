# Enterprise deployment

CorbolSys installs **per user**, without administrator rights. It must therefore run in the user's context (logon script, Intune "User context", etc.), not as SYSTEM.

## Commands
| Operation | Command | Exit code |
|---|---|---|
| Silent install / update | `CorbolSys-Setup-X.Y.Z.exe /silent` | 0 = ok, 3 = skipped (a newer version is installed), 2 = error |
| Force a downgrade | `CorbolSys-Setup-X.Y.Z.exe /silent /force` | 0 = ok |
| Silent uninstall | `"%LOCALAPPDATA%\Programs\CorbolSys\Uninstall.exe" /uninstall /silent` | 0 = ok |

In silent mode:
- start with Windows is turned on at first install and kept as it is on updates;
- CorbolSys is started at the end;
- no desktop shortcut is created, but on updates an existing one is kept;
- if **AppSys** (the former name, up to 1.0.6) is installed, it is replaced by CorbolSys, keeping data and choices: see [[Installation|Installation#moving-from-appsys-to-corbolsys]].

## App commands
| Argument | Effect |
|---|---|
| *(none)* / `/front` | starts, or brings the widget to the front if already running |
| `/analysis` | opens the in-depth analysis (in the running instance, if any) |
| `/topmost` | turns *Always on top* on/off |
| `/exit` | closes the running instance |
| `/report <file>` | full analysis saved to a file, without a window; does not disturb the running instance |

Example to collect a user's report with a script:
```powershell
$out = "$env:TEMP\CorbolSys-$env:COMPUTERNAME.txt"
Start-Process "$env:LOCALAPPDATA\Programs\CorbolSys\CorbolSys.exe" -ArgumentList "/report", "`"$out`"" -Wait
```

## What is written
| Item | Path |
|---|---|
| Program | `%LOCALAPPDATA%\Programs\CorbolSys\CorbolSys.exe`, `Uninstall.exe` |
| Start menu | `%APPDATA%\Microsoft\Windows\Start Menu\Programs\CorbolSys.lnk` (AppUserModelID `AppSys.Widget`, kept from the former name) |
| Startup | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\CorbolSys` |
| Installed apps | `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\CorbolSys` |
| Settings | `%APPDATA%\CorbolSys\settings.txt` |
| History | `%APPDATA%\CorbolSys\history.csv` (last 7 days) |
| Local assistant | `%LOCALAPPDATA%\CorbolSys\ai` (only if downloaded by CorbolSys; reuses `%LOCALAPPDATA%\CorbolIp\ai` and `%LOCALAPPDATA%\CorbolPad\ai`) |

## Settings
They can be preset in `%APPDATA%\CorbolSys\settings.txt` (one `key=value` line, `1` on, `0` off):

| Key | Meaning | Default |
|---|---|---|
| `lang` | `auto`, `it`, `en` | `auto` |
| `theme` | `auto`, `dark`, `light` | `auto` |
| `opacity` | from 30 to 100 | `90` |
| `compact`, `topmost`, `visible` | compact mode, always on top, widget visible | `0`, `0`, `1` |
| `show.gpu`, `show.disks`, `show.net`, `show.temp`, `show.procs` | widget rows | `1` |
| `tray.cpu` | CPU usage in the tray icon | `1` |
| `alerts` | alerts | `1` |
| `history` | history file | `1` |
| `updates` | automatic update check | `0` |
| `ai.enabled`, `ai.provider`, `ai.anon` | AI assistant: `0/1`; `local`, `claude`, `claudecode`, `openai`; anonymization `0/1` | `0`, `local`, `1` |
| `ai.claudecode.config` | Claude Code account: configuration folder (`CLAUDE_CONFIG_DIR`), empty = default account | empty |
| `ai.local.model`, `ai.local.variant` | `qwen3.5-2b`, `qwen3.5-4b`; `auto` (GPU with processor fallback), `cpu`, `vulkan` | depends on RAM, `auto` |
| `ai.openai.url`, `ai.openai.model` | OpenAI-compatible service | |

API keys are encrypted for the user and must be entered from the interface. If all `ai.*` settings are missing, on first start CorbolSys imports them from `%APPDATA%\CorbolIp\settings.txt`.

### History format
`history.csv` (UTF-8 with BOM, opens directly in Excel) has a header row, in the interface language, then one row per minute, separated by `;`: date and time, average CPU, maximum CPU, RAM %, GPU %, disk activity %, maximum temperature, disk read and write (KB/s), download and upload (KB/s), process with the most CPU, process with the most memory. Values are integers; `-1` = data not available. Files from versions 1.0.0 and 1.0.1, without a header, are converted on first start.

## Network
- **Monitoring, alerts, history and analysis: no connection.** Data comes from Windows APIs and counters, WMI and the event log.
- Updates (only on request or with the automatic check on): HTTPS to `api.github.com`; the installer comes from `github.com` / `objects.githubusercontent.com`.
- AI assistant (off by default): the local assistant downloads the model once from `huggingface.co` and llama.cpp from `github.com` (only when the user presses *Download*), then works offline with `llama-server.exe` listening only on `127.0.0.1`. With Claude or an OpenAI-compatible service: HTTPS to `api.anthropic.com` or the configured address, only when the user presses *Explain with AI* or *Ask*. Claude Code uses its own connection.

To manage updates centrally leave the automatic check off (the default) and deploy new versions with `/silent`.

## Language
CorbolSys and the installer follow the Windows language (Italian, English or another included language; otherwise English). To force a language write `lang=it` or `lang=en` in `%APPDATA%\CorbolSys\settings.txt` before installing: both the installer and the app use it. See [[Languages and translations|Languages-and-translations]].
