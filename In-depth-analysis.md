# In-depth analysis

Open it from the menu (**In-depth analysis...**), by **double-clicking the widget** or by clicking an alert. It runs 17 checks in **10-40 seconds**, all read-only and **without administrator rights**: it changes nothing on the PC.

## The window
- On the left, the list of checks with their result: 🟢 all good, 🟠 warning, 🔴 problem, ⚪ information (or data not available).
- **Selecting a check** shows the details and what to do below. At the end the first problem is selected automatically.
- At the bottom, the **conclusion** with the score and the three most important pieces of advice.
- **Disk space...** and **Disk cleanup...** open the windows to find what takes up space and free it (see [[User guide|User-guide]]).
- **Run again** repeats the analysis; **Copy report** and **Save report...** produce the full text for support (including the AI assistant conversation, if any).
- With the [[AI assistant|AI-assistant]] on, the panel on the right is for *Explain with AI* and questions.

> CPU and memory load are based on what CorbolSys has observed. Right after starting it only sees the last minute; if you leave it running the analysis also considers the last hour and the last 24 hours.

## Checks and thresholds
| Check | What it looks at | 🟠 Warning | 🔴 Problem |
|---|---|---|---|
| **System** | Windows version, model, CPU, RAM, graphics card and driver date, installation date, uptime, processes/threads/handles | on for 14 days or more without a restart | |
| **Processor** | current usage, average and peak of the last hour, minutes above 80% in 24 hours, heaviest processes | last-hour average ≥ 60% or now ≥ 80% | average ≥ 85% or now ≥ 95% |
| **Memory** | RAM used, committed memory (RAM + page file), page file, average and peak over 24 hours, heaviest processes | RAM ≥ 85% | RAM ≥ 95% or committed memory ≥ 92% |
| **Disk space** | free space on each volume | < 12% free, or < 15 GB on the system disk | < 5% free, or < 5 GB on the system disk |
| **Disk health** | status of the physical disks (SSD, HDD, NVMe, SATA, USB). As administrator also wear, temperature, power-on hours and uncorrected errors | "warning" status, wear ≥ 90% or uncorrected errors | "failed" status or imminent failure (SMART) |
| **Disk errors** | System log, last 14 days: bad blocks, I/O errors, controller resets, NTFS errors | any error | bad blocks or read errors (disk 7, 11, 51) |
| **Crashes** | last 30 days: blue screens (BugCheck 1001) and unexpected shutdowns (Kernel-Power 41) | 3 or more unexpected shutdowns | at least one blue screen |
| **Hardware errors** | WHEA reports of the last 30 days (processor, memory, PCIe) | corrected errors | fatal errors |
| **Crashing programs** | programs that crashed or stopped responding in the last 7 days, with the faulting module | 10 or more crashes | |
| **Temperature** | current temperature and 24-hour maximum | ≥ 80 °C | ≥ 90 °C |
| **Battery** | charge, current capacity compared with the design capacity, charge cycles | health < 70% | health < 50% |
| **Startup programs** | programs that start with Windows (registry and Startup folder), including disabled ones | more than 15 enabled | |
| **Windows Update** | last update installed, pending restart | last update more than 60 days ago, or restart pending | |
| **Antivirus** | antivirus products registered in Windows Security, enabled and up to date | out-of-date definitions | no active antivirus |
| **Open ports** | ports reachable from the network, the programs that open them, firewall (see [[Open ports|User-guide#open-ports]]; double-click for the list) | ports to check or firewall off | suspicious ports |
| **Devices and drivers** | devices with errors in Device Manager (excluding disabled or disconnected ones) | at least one | |
| **Temporary files** | the user's temporary folder and the Recycle Bin | more than 10 GB recoverable | |
| **Reliability index** | Windows stability index (Reliability Monitor), from 1 to 10 | < 6 | < 3 |

## The score
It starts from **100**: each 🔴 problem takes off 18 points, each 🟠 warning takes off 7. The conclusion says:
- **The PC is in good health**: no problems and no warnings
- **The PC works, with a few things to fix**: warnings only
- **There are problems to fix**: at least one problem

## Report without a window
For support or for a script:
```bat
"%LOCALAPPDATA%\Programs\CorbolSys\CorbolSys.exe" /report C:\path\report.txt
```
It collects data for a few seconds, runs the full analysis and saves the report (UTF-8), without opening windows and without disturbing CorbolSys if it is already running.
