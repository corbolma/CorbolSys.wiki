# User guide

## The widget
The widget stays **stuck to the desktop**: it sits below open windows, stays visible when you press **Win+D** and does not appear in Alt+Tab.

- **Move it:** drag it with the mouse; the position is remembered.
- **Click a disk** (C:, D:...): opens the [disk space](#disk-space) window for that disk.
- **Double-click:** opens the [[in-depth analysis|In-depth-analysis]].
- **Menu:** right-click the widget.

### The rows
| Row | Content |
|---|---|
| Title | PC name and, on the right, how long it has been on (⏱) |
| Subtitle | processor model and total RAM |
| **CPU** | processor usage |
| **RAM** | memory in use, as a percentage and in GB (used / total) |
| **GPU** | graphics card usage, computed like Task Manager does (the busiest engine) |
| Graph | last 60 seconds: CPU (blue area), RAM (purple), GPU (dashed orange) |
| **DISK** | reads (R) and writes (W) per second and, on the right, the percentage of time the disks are busy |
| **C:**, **D:**... | used space of each volume, with the free space |
| **NET** | download ↓ and upload ↑ |
| **TEMP**, **BATT** | temperature (if the PC exposes it, see [[FAQ]]) and battery charge (⚡ charging, 🔌 plugged in) |
| **PROCESSES** | the 4 programs using the most CPU, with CPU and private memory. Processes with the same name are added up (e.g. *msedge ×24*) |

Bar and value colors: normal below 80%, **yellow** from 80%, **red** from 92%.

### Details to show
From the **Details to show** menu choose which rows to see: *Graphics card (GPU)*, *Disks*, *Network*, *Temperature and battery*, *Heaviest processes* (all on by default).

### Appearance
From the **Appearance** menu: automatic theme (follows Windows), dark or light; opacity from 50 to 100%; **compact mode** (only CPU, RAM, GPU, disks, network and temperature, without graph and processes).

## The icon next to the clock
- The icon shows **CPU bars** for the last few seconds: green, yellow from 70%, red from 90%. You can go back to the normal icon from *Monitoring → CPU usage in the tray icon*.
- **Mouse over:** CPU, RAM and free space of the first disk
- **Double-click:** shows/hides the widget
- **Right-click:** same menu as the widget

## The icon pinned to the taskbar
If you pinned CorbolSys to the taskbar from the Start menu (see [[Installation]]), right-clicking the icon shows, while CorbolSys is running:

| Item | What it does |
|---|---|
| **In-depth analysis** | opens the analysis |
| **Bring to front** | brings the widget above the windows until you click elsewhere |
| **Always on top (on/off)** | turns *Always on top* on or off |
| **Exit CorbolSys** | closes CorbolSys |

## Alerts
With **Monitoring → Alerts when something stays at the limit** (on by default) CorbolSys shows a notification when:

| Alert | When |
|---|---|
| Processor maxed out | the CPU stays above 90% (average of the last 30 seconds) for more than 2 minutes; names the heaviest program |
| Memory almost full | RAM stays above 92% for more than a minute; names the program using the most |
| PC very hot | the temperature stays above 90 °C for more than 30 seconds |
| Battery almost empty | 10% or less, not plugged in |
| Disk almost full | less than 5% or less than 2 GB free on a volume (checked every 5 minutes, repeated at most every 6 hours) |

Each alert repeats at most every 30 minutes. **Clicking the notification** opens the in-depth analysis.

## History
Every minute CorbolSys saves a summary: average and peak CPU, RAM, GPU, disk activity, maximum temperature, network, the process that used the most CPU and the one with the most memory.

- The last **24 hours** stay in memory while CorbolSys is running.
- With **Monitoring → Record history (7 days, on this PC only)** (on by default) the summaries also go to the file `%APPDATA%\CorbolSys\history.csv`, which keeps the last **7 days**. *Open history* opens it in Notepad.

The history stays on the PC. It is used by the analysis (load over the last hours) and by the AI assistant, to answer questions like *"why was the PC slow this morning?"*.

## Disk space
Shows what takes up space: folders and files sorted by size, with a bar showing their share.

- **Double-click** (or Enter) a folder to open it; **↑ Up**, Backspace or the mouse "back" button to go back.
- The menu at the top switches disk; **Open in File Explorer** opens the current folder.
- **Right-click** an item: *Open*, *Open in File Explorer* (for files, shows it selected), *Copy path*.
- Smaller files are summarized in one row *(N other files)*.
- The calculation runs in the background: sizes appear as they are computed (a whole disk may take a few minutes). CorbolSys remembers folders already computed: opening them is instant. **Refresh** recomputes the current folder.

The window deletes nothing: to delete use File Explorer (so files go to the Recycle Bin). It does not follow links (junctions, symbolic links) and does not count OneDrive files that are only in the cloud. Without administrator rights some system folders cannot be read: their sizes are then a minimum, and the bar at the bottom says so.

## Disk cleanup
Deletes files that are not needed or that Windows and programs recreate by themselves, **without administrator rights**:

| Category | What it deletes | Checked by default |
|---|---|---|
| User temporary files | files in the temporary folder not modified for at least 24 hours | yes |
| Thumbnail cache | File Explorer previews (those in use are kept) | yes |
| Shader cache | DirectX, NVIDIA, AMD | yes |
| Temporary Internet files | web cache of Windows and programs | yes |
| Windows error reports | crash reports, sent or queued | yes |
| Crash dumps | memory copies of crashed programs | yes |
| Browser cache | Edge, Chrome, Firefox, Brave: only the cache, **not passwords, history, cookies or favorites** | no |
| Recycle Bin | the files you deleted: they cannot be recovered afterwards | no |

1. The window measures how much each category takes; selecting one shows its description.
2. Check what to delete and press **Clean up**: a summary with the total asks for confirmation (with an extra warning if the Recycle Bin is included or a browser is open).
3. At the end you see the space freed and how many files were skipped because they were in use.

For **system files** (Windows updates, installation files...) the *Windows system file cleanup...* button opens the Windows Disk Cleanup; *Storage Sense* opens the Windows settings for automatic cleanup; *Disk space...* opens the window described above, to find the biggest folders.

**Safety:** CorbolSys only deletes in the user's temporary folder and in a closed list of cache folders inside `%LOCALAPPDATA%`, never anywhere else, and does not follow links (junctions, symbolic links) that would lead outside these folders.

## Open ports
*From version 1.3.0.* **Open ports...** in the menu (or a double-click on the *Open ports* check of the [[in-depth analysis|In-depth-analysis]]) shows the ports on which the PC accepts connections. It is not an antivirus: it shows **what the PC exposes to the network**, for example Remote Desktop turned on without knowing it or a test database open to the whole network.

| Column | What it says |
|---|---|
| **Port** | protocol (TCP or UDP) and number |
| **Program** | the program that opens it and, for Windows services, the service name |
| **Reachable** | *from this PC only* (harmless), *from the network of* a given address, *from all networks* |
| **Firewall** | whether the Windows firewall lets connections in from outside (reading of the rules, approximate) |
| **Assessment** | *normal*, *good to know*, *to check* or *suspicious*, with the reason |

What triggers the assessment:
- **suspicious**: program without a digital signature, in a user folder (Downloads, AppData, Temp...), that accepts connections from the network; ports typical of hidden remote-control programs (4444, 31337, 6667...);
- **to check**: remote-control programs (AnyDesk, TeamViewer, RustDesk, RMM agents...), Remote Desktop (3389), VNC, FTP and Telnet, development servers and databases open to the whole network, unsigned programs;
- **good to know**: file and printer sharing, SSH server, programs that cannot be identified without administrator rights.

If the firewall blocks the port, the assessment drops one level. Selecting a port shows path, signature and reason; **Open program folder** shows it in File Explorer, **Copy list** copies everything. By default only ports reachable from the network are shown; the box at the top also shows local-only ones. Temporary UDP ports (49152 and up) of client programs are not counted.

All read-only, without administrator rights and **without network traffic**: program signatures are verified without online checks. It only looks from the PC: it does not see, for example, ports that the router forwards to the PC.

## The menu
| Item | What it does |
|---|---|
| **In-depth analysis...** | opens the [[analysis|In-depth-analysis]] |
| **AI assistant...** | sets up the [[assistant|AI-assistant]] |
| **Disk space...** | opens [disk space](#disk-space) |
| **Disk cleanup...** | opens [disk cleanup](#disk-cleanup) |
| **Open ports...** | opens the list of [open ports](#open-ports) |
| **Task Manager** | opens the Windows Task Manager |
| **Copy current status** | copies CPU, RAM, GPU, disks, temperature, battery and uptime to the clipboard |
| **Show widget** | shows or hides the widget |
| **Details to show**, **Appearance** | see above |
| **Monitoring** | alerts, CPU in the icon, history |
| **Lingua / Language** | automatic (same as Windows), Italian or English |
| **Always on top** | the widget stays above the windows instead of on the desktop |
| **Start with Windows** | starts automatically when you sign in |
| **Updates** | *Check now* and *Check automatically (once a day)* |
| **Help** | opens this guide (in Italian when the app is in Italian, otherwise in English) |
| **Welcome tour...** | reopens the first-start tour (see below) |
| **About CorbolSys**, **Exit** | |

### Welcome tour and help
*From version 1.2.0.* On first start a 4-page tour appears: the widget, the right-click menu, *Is the PC slow?* (in-depth analysis) and *Disk full?* (disk space, cleanup and alerts). Move with **Next** / **Back** or the arrow keys, **Skip** or Esc closes it; it appears only once and can be reopened from **Welcome tour...** in the menu.

In the In-depth analysis, Disk space, Disk cleanup and AI assistant windows the **?** button (or the **F1** key) opens the page of this guide about that window.
