# FAQ

### Windows says "Windows protected your PC"
That is SmartScreen: it appears because the installer is **not digitally signed** (a code-signing certificate costs money). Click **More info → Run anyway**.
You can check that the file is the original one by comparing its SHA-256 hash with the one in the [release](https://github.com/corbolma/CorbolSys/releases) notes:
```powershell
Get-FileHash .\CorbolSys-Setup-X.Y.Z.exe -Algorithm SHA256
```

### The widget disappeared
It was probably hidden. **Double-click** the CorbolSys icon next to the clock, or start CorbolSys again from the Start menu: if it is already running, the widget comes back.

### I can't find the icon next to the clock
On Windows 11 new icons end up under the **^** arrow. Drag it onto the taskbar, or go to *Settings → Personalization → Taskbar → Other system tray icons → CorbolSys*.

### Right-clicking the pinned icon does not show the CorbolSys items
- CorbolSys is not running: the items only exist while it is running.
- Or the icon was pinned by dragging the exe: unpin it and pin it again from **Start → CorbolSys → right-click → Pin to taskbar**.

### The temperature does not appear
CorbolSys reads the **ACPI thermal zones** that Windows exposes without administrator rights. Many desktop PCs do not expose them: then the TEMP row is missing and the analysis says *"this PC does not expose its temperature to Windows"*. On some laptops the value is that of the motherboard rather than the processor itself: take it as an indication.

### The GPU does not appear
Graphics card counters exist from Windows 10 1709 with recent drivers. If they are missing (old drivers, remote desktop, virtual machines) the GPU row does not appear. You can also hide it from *Details to show*.

### Disk activity looks low even though the disk is working
The percentage is the **average of all physical disks**: with two disks, one at 100% and one idle, it shows 50%.

### Why does disk health not show wear and temperature?
Windows only provides them to programs running **as administrator**. Without that, CorbolSys shows the general status (healthy, warning, failed), which is enough to spot failures. For the details: right-click CorbolSys in the Start menu → *Run as administrator*, then open the analysis.

### A process's memory differs from Task Manager
CorbolSys shows **private memory** (what the process uses for itself only), added up over all processes with the same name. Task Manager usually shows the *working set*, which also counts shared parts. The two values are close but not equal.

### "Unexpected shutdowns": but I turned the PC off myself
The Kernel-Power 41 event is logged when Windows does not shut down normally: a hang, a power cut, an empty battery, the power button held down. If you did it yourself, ignore it: with fewer than 3 cases in 30 days it is only information.

### The analysis says to restart but I shut the PC down every evening
With Windows **Fast startup**, *Shut down* does not reset the system: it is closer to hibernation. For a real restart use **Restart**.

### How many resources does CorbolSys use?
One sample per second, at low priority: usually less than 1% CPU and about 40 MB of memory. The local assistant, only while it answers, uses 2-4 GB of RAM and the processor or graphics card; it closes after 5 minutes without requests.

### How do I update CorbolSys?
Right-click → **Updates → Check now**. See [[Installation]].

### I used to have AppSys: where did it go?
AppSys was renamed CorbolSys in version 1.1.0. Updating AppSys installs CorbolSys and moves settings and history: see [[Moving from AppSys to CorbolSys|Installation#moving-from-appsys-to-corbolsys]].

### The local assistant said something wrong
The small models that run on the PC sometimes make mistakes or misread the data. Always check the details of the check in the analysis window. For more accurate answers, and for the extra checks, use Claude or an OpenAI-compatible service (see [[AI assistant|AI-assistant]]).

### I have two Claude subscriptions on different accounts: can I choose which one to use?
Yes: in **AI assistant...**, under Claude Code, the **Account** row chooses the login. *Add...* creates a second account and opens Claude Code to log in; *Log in again...* redoes the login of the chosen account. The email of the account in use is shown in the list. See [[AI assistant|AI-assistant#several-claude-code-accounts]].

### Where are the settings and the history?
In `%APPDATA%\CorbolSys`: `settings.txt` and `history.csv`. See [[Enterprise deployment|Enterprise-deployment]].
