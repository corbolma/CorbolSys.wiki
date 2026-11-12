# Languages and translations

CorbolSys is available in **English** and **Italian**, and more languages can be added with a simple text file, as in [CorbolIp](https://github.com/corbolma/CorbolIp/wiki/Languages-and-translations).

## Switching language
Right-click the widget or the icon next to the clock → **Lingua / Language**:

| Item | Effect |
|---|---|
| *Automatic (same as Windows)* | default: uses the Windows language if CorbolSys knows it, otherwise English |
| *Italiano*, *English*, ... | forces a language, regardless of Windows |

The change applies immediately to the menu and the widget. Windows already open (analysis, AI assistant) must be closed and reopened. The *Lingua / Language* item always shows its name in both languages, so you can find it even if the interface is in a language you don't understand.

The **AI assistant** also answers in the chosen language. Analysis reports, on the other hand, are written in the language active at the time of the analysis.

The choice is saved in `%APPDATA%\CorbolSys\settings.txt` (`lang=auto`, `lang=it`, `lang=en`, ...). **The installer and the uninstaller** also use the language chosen in the app; on first install they use the Windows one.

Numbers (e.g. `1.6 MB/s`) follow the Windows regional settings, not the chosen language.

## Adding a language
CorbolSys is open source (MIT license): translations are welcome, **no programming needed**.

1. In the repository, copy [`lang/_template.txt`](https://github.com/corbolma/CorbolSys/blob/main/lang/_template.txt) to `lang/<code>.txt`, with the Windows language code: `de.txt` (German), `fr.txt` (French), `es.txt` (Spanish), `pt-BR.txt` (Brazilian Portuguese)...
2. On the first line write the name of the language in the language itself: `language = Deutsch`
3. Write each translation after ` = `:
   ```
   Show widget = Widget anzeigen
   {0} free = {0} frei
   Temperature {0:0} °C. = Temperatur {0:0} °C.
   ```
4. Check with `lang-check.ps1`, build with `build.bat` and try it from the *Lingua / Language* menu.
5. Open a **pull request** with the new file.

Rules:
- the text on the left (English) is the key and **must not be changed**;
- keep the placeholders `{0}`, `{1}` and formatted ones like `{0:0}` or `{0:0.0}`, and line breaks written as `\n`;
- an empty or missing line is shown in English;
- lines starting with `#` are comments; save the file as **UTF-8**;
- widget texts must stay short (e.g. `DISK` and `NET` are row labels);
- technical names (CPU, RAM, GPU, SSD, NVMe, WHEA) usually stay the same.

The template contains about 430 phrases: menu, widget, alerts, the 17 analysis checks with their advice, the AI assistant window, *Disk space*, *Disk cleanup* and the installer. You can translate in several sessions: missing phrases stay in English.

## Keeping translations up to date
When texts are added or changed in the code, `lang-check.ps1`:
- regenerates `lang/_template.txt` with all phrases to translate, finding them in all the project's `.cs` files;
- for each language lists the **missing** phrases (`missing`), the **obsolete** ones no longer used (`obsolete`) and wrong **placeholders** (`placeholder`, in which case it exits with an error).

```bat
powershell -ExecutionPolicy Bypass -File lang-check.ps1
```

For those changing the code: every new visible text must be written in full with `L.T("italiano", "english")`, or `L.F("{0} liberi", "{0} free", v)` if it has variable parts (also in menu items: `Mi(...)`, `Toggle(...)`). The script only finds texts written this way:
- never build sentences from pieces (`"Restano " + v + " liberi"`): they could not be translated;
- never pass texts taken from tables or variables (`L.T(nomi[i], names[i])`): they would not end up in the template.
