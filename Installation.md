# Installation

## Requirements
- Windows 10 or Windows 11, 64-bit
- .NET Framework 4.x (already included in Windows)
- **No administrator rights needed**

## Install
1. Download `CorbolSys-Setup-X.Y.Z.exe` from the [Releases](https://github.com/corbolma/CorbolSys/releases/latest) page.
2. Run it. If Windows shows *"Windows protected your PC"*, click **More info → Run anyway** (see [[FAQ]]).
3. Choose the options:
   - **Start CorbolSys when Windows starts** (recommended: this way the history covers the whole day)
   - **Create a desktop shortcut**
   - **Launch CorbolSys when finished**
4. Click **Install**.

CorbolSys is installed in `%LOCALAPPDATA%\Programs\CorbolSys` and appears in the Start menu.

If you already use **CorbolIp** with the AI assistant configured, CorbolSys picks up its settings on first start (service, model, API keys). If CorbolIp or CorbolPad have already downloaded the local assistant, CorbolSys uses those files without downloading them again.

## Pin it to the taskbar
Windows does not let installers do this automatically:

1. Open **Start** and search for **CorbolSys**
2. Right-click → **Pin to taskbar**

> Pin it **from the Start menu**, not by dragging the exe from File Explorer: only then does right-clicking the icon show *In-depth analysis*, *Bring to front*, *Always on top (on/off)* and *Exit CorbolSys*.

## Update
- From the CorbolSys menu: **Updates → Check now**. If there is a new version, CorbolSys downloads the installer from the [Releases](https://github.com/corbolma/CorbolSys/releases) page, checks that its SHA-256 matches the one published in the release notes, and runs it.
- With **Updates → Check automatically (once a day)** the check runs daily (off by default): a notification tells you when there is something new, and *Update to CorbolSys X.Y.Z...* appears at the top of the menu.
- Or download and run the latest installer by hand.

The installer button tells you what will happen:

| Button | Meaning |
|---|---|
| **Install** | CorbolSys is not installed |
| **Update** | an older version is installed |
| **Reinstall** | the same version is already installed |
| **Install anyway** | a **newer** version is installed: careful, you will go back |

The installer closes CorbolSys if it is running, replaces the files and **keeps settings and history**.

## Moving from AppSys to CorbolSys
Up to version 1.0.6 the app was called **AppSys**. To move to the new name just update as usual: in AppSys **Updates → Check now**, or run the CorbolSys installer. The installer:
- closes AppSys and moves settings, history and local assistant files to the new folders (`%APPDATA%\CorbolSys`, `%LOCALAPPDATA%\CorbolSys`);
- removes the old installation: program folder, shortcuts, entry in *Installed apps*;
- keeps your choices: start with Windows and desktop shortcut;
- makes the icon pinned to the taskbar open CorbolSys.

The assistant's API keys stay valid. If the pinned icon still shows the name AppSys, unpin it and pin CorbolSys again from the Start menu.

## Uninstall
**Settings → Apps → Installed apps → CorbolSys → Uninstall**.

This removes the program, shortcuts, startup entry, settings, history and the local assistant files downloaded by CorbolSys (`%LOCALAPPDATA%\CorbolSys`). Assistant files downloaded by CorbolIp or CorbolPad are kept.
