# Compilare e rilasciare

Non serve Visual Studio né l'SDK .NET: si usa il compilatore C# di .NET Framework 4.x incluso in Windows (`csc.exe`). Il codice è quindi in **C# 5** (niente `$"..."`, `?.`, `=>` nei membri, `nameof`).

## File
| File | Contenuto |
|---|---|
| `CorbolSys.cs` | l'app: widget, tray, avvisi, menu, impostazioni, aggiornamenti |
| `SysMonitor.cs` | raccolta dei dati una volta al secondo (CPU, RAM, GPU, dischi, rete, temperatura, batteria, processi) e cronologia |
| `Analysis.cs` | i 17 controlli dell'analisi, la conclusione e il report |
| `AnalysisForm.cs` | la finestra dell'analisi e la conversazione con l'assistente |
| `DiskSpaceForm.cs` | la finestra Spazio su disco (calcolo delle dimensioni in background) |
| `CleanupForm.cs` | la Pulizia disco: categorie, misura, eliminazione con l'elenco delle cartelle consentite |
| `SysTools.cs` | i controlli in sola lettura che l'assistente può chiedere |
| `Ai.cs`, `AiLocal.cs`, `ClaudeCode.cs`, `AiSettingsForm.cs`, `Anon.cs` | assistente AI, ripreso da CorbolIp: servizi, assistente locale, impostazioni, anonimizzazione |
| `Setup.cs` | l'installer, che contiene `CorbolSys.exe` come risorsa |
| `Version.cs` | versione condivisa da app e installer |
| `OldApp.cs` | passaggio dal nome precedente (AppSys): sposta i dati e toglie la vecchia installazione |
| `Lang.cs` | lingua dell'interfaccia (`L.T`, `L.F`), condiviso da app e installer |
| `lang\*.txt` | traduzioni in altre lingue, incorporate automaticamente dalla build; vedi [[Lingue e traduzioni|Lingue-e-traduzioni]] |
| `lang-check.ps1` | rigenera `lang\_template.txt` e controlla le traduzioni |
| `make-icon.ps1` | genera `corbolsys.ico` e `icon-preview.png` |
| `build.bat` | compila `CorbolSys.exe` |
| `build-installer.bat` | compila app + installer in `dist\CorbolSys-Setup-X.Y.Z.exe` e ne stampa lo SHA-256 |
| `bump-version.ps1` | aggiorna la versione in `Version.cs` |

## Compilare
```bat
build.bat
build-installer.bat
```
Chiudi CorbolSys prima di compilare (`CorbolSys.exe /exit`), altrimenti l'exe è bloccato.

Ogni testo visibile va scritto per esteso con `L.T("italiano", "english")` (o `L.F(...)` con segnaposto `{0}`); dopo aver aggiunto o cambiato testi, lancia `lang-check.ps1`. Vedi [[Lingue e traduzioni|Lingue-e-traduzioni]].

## Nuova versione
```bat
build-installer.bat patch     :: 1.0.0 -> 1.0.1
build-installer.bat minor     :: 1.0.1 -> 1.1.0
build-installer.bat 2.0.0     :: versione esplicita
```

## Pubblicare una release
```bat
git commit -am "1.0.1: ..."
git push
gh release create v1.0.1 dist\CorbolSys-Setup-1.0.1.exe --title "CorbolSys 1.0.1" --notes-file note.md
```
Nelle note scrivi la riga `SHA-256: <hash>` stampata da `build-installer.bat` (è anche in `dist\CorbolSys-Setup-X.Y.Z.sha256.txt`): l'aggiornamento dall'app scarica l'installer solo dalle release del repository e lo avvia solo se l'hash coincide.

## Comandi per lo sviluppo
| Argomento | Effetto |
|---|---|
| `/report <file>` | analisi completa salvata su file, senza interfaccia |
| `/snapshot <file>` | immagine PNG del widget dopo qualche secondo, poi esce (niente tray, impostazioni non salvate) |
| `/snapshot <file> analysis` | immagine della finestra di analisi a controlli finiti |
| `/snapshot <file> space [cartella]` | immagine della finestra Spazio su disco a calcolo finito |
| `/snapshot <file> cleanup` | immagine della Pulizia disco a misura finita (non elimina nulla) |
| `/snapshot <file> ai` | come sopra, dopo *Spiega con l'AI* con l'assistente configurato; il testo della risposta va in `<file>.txt` |
