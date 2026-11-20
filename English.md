[Italiano](Home) · **English**

# CorbolSys

> **Formerly AppSys** (up to version 1.0.6). If you have AppSys installed, you get CorbolSys through the normal update, keeping settings, history and AI assistant: see [[Moving from AppSys to CorbolSys|Installation#moving-from-appsys-to-corbolsys]].

**CorbolSys** is a system monitor for Windows 10/11, in the style of *conky*: a widget on the desktop and an icon next to the clock. It is the sibling of [CorbolIp](https://github.com/corbolma/CorbolIp): same structure, same AI assistant. At a glance it shows:

- **CPU**, **RAM** and **GPU** usage, with a graph of the last 60 seconds
- **disks**: read/write, activity and free space of each volume
- **network**: download and upload
- **temperature** and **battery**
- the **heaviest processes**
- how long the PC has been on

And also:
- **alerts** when CPU, memory, temperature, disk space or battery stay at the limit, naming the program responsible
- **disk space**: folders and files sorted by size, browsable with a click
- **disk cleanup**: temporary files, caches and Recycle Bin, safely and without administrator rights
- minute-by-minute **history**, to understand *when* the PC was slow and *what caused it*
- **in-depth analysis**: 18 checks on the health of the PC (disks, blue screens, hardware errors, crashing programs, battery, updates, antivirus, drivers...) with a score, advice and a report for support
- **AI assistant** (optional): explains the analysis, answers questions about the PC and can run extra checks by itself, also with a local model that sends no data outside the PC
- update check from GitHub (optional)

Interface in **English and Italian**; more languages can be added with a text file.

**[⬇ Download the latest version](https://github.com/corbolma/CorbolSys/releases/latest)**

## Pages
- [[Installation]]: how to install, update and uninstall
- [[User guide|User-guide]]: the widget, the icon, alerts and the menu
- [[In-depth analysis|In-depth-analysis]]: the 18 checks, thresholds and score
- [[AI assistant|AI-assistant]]: services, privacy and the checks the assistant can run
- [[FAQ]]: SmartScreen, missing temperature, disk data, resource usage...
- [[Enterprise deployment|Enterprise-deployment]]: silent install, files, settings and network
- [[Languages and translations|Languages-and-translations]]: switching language and adding a translation
- [[Building and releasing|Building-and-releasing]]: for those who want to change the code

Found a problem or have an idea? [Open an issue](https://github.com/corbolma/CorbolSys/issues).
