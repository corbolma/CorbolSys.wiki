# AI assistant

The assistant is **optional** and **off by default**. Set it up from **AI assistant...** in the menu: it is the same window as in CorbolIp. If CorbolIp already has the assistant configured, CorbolSys picks up its settings on first start.

## Services
| Service | What you need | Where the data goes |
|---|---|---|
| **Local assistant** (default) | no key: Qwen3.5 2B or 4B (1.2 or 2.6 GB depending on RAM) and llama.cpp are downloaded once. If CorbolIp or CorbolPad have already downloaded them, those are used | **stays on the PC** |
| **Claude** | an API key from [console.anthropic.com](https://console.anthropic.com/settings/keys) | Anthropic API |
| **Claude Code** | Claude Code installed and signed in with your Claude subscription (personal use only) | Anthropic, through Claude Code started without tools |
| **OpenAI compatible** | address, key and model (OpenAI, OpenRouter, Ollama, LM Studio...) | the configured service; Ollama and LM Studio on the PC send nothing outside |

*Test connection* checks that the service answers. API keys are encrypted for your Windows user (DPAPI).

The local assistant starts at the first request (the first time it can take up to a minute) and closes after 5 minutes without requests, freeing the memory. It uses the graphics card if there is one, otherwise the processor.

## In the analysis
- **Explain with AI**: what the results mean and what to do, most important first.
- **Ask**: type a question and press Enter (Shift+Enter for a new line). The conversation continues: you can ask for clarifications or go deeper. Examples:
  - *Why is the PC slow in the morning?*
  - *What is taking up space on drive C?*
  - *What is the XYZ process? Can I close it?*
  - *When did the blue screens start?*
- **New conversation** starts over.
- **What is sent** shows the exact text sent to the service, including the check results.

The assistant recommends Windows tools (Task Manager, Settings, Windows Security, Device Manager, Disk Cleanup), not "cleaner" programs; it does not suggest registry edits or turning off protections, and warns before any step that deletes data.

## The assistant's checks
With **Claude** and **OpenAI-compatible** services the assistant can run up to **8 checks per answer** by itself, all **read-only**, from a closed list. Each check appears in the panel while it runs (*» processes by memory ✓*).

| Check | What it does |
|---|---|
| `top_processes` | processes sorted by CPU, memory or read/write |
| `process_details` | path, publisher, description, version and start time of the processes with a given name |
| `event_log` | recent entries of the System or Application log, by severity and optionally by source |
| `resource_history` | resource history recorded by CorbolSys (up to 24 hours, or 7 days with the history file) |
| `largest_folders` | size of the subfolders of a local folder (20 seconds at most) |
| `stopped_services` | automatic Windows services that are not running |
| `installed_programs` | installed programs, optionally only those of the last N days |
| `startup_programs` | startup programs, enabled and disabled |

No system commands and no changes: requests go through WMI, the registry, the file system and .NET APIs, with checked arguments. The local assistant (a small model) and Claude Code do not use these checks and work only on the report.

## Privacy
- Data is sent **only when you press** *Explain with AI* or *Ask*.
- With **Hide PC name, domain, user name...** (on by default) this data becomes placeholders (`[PC]`, `[USER]`...), also inside paths such as `C:\Users\[USER]`. The answer is turned back into plain text only on the PC.
- The report contains the PC configuration, check results, names of programs and processes, and the resource history. The assistant's checks can add folder names, event log entries and installed programs.
