# Distribuzione aziendale

CorbolSys si installa **per utente**, senza permessi di amministratore. Va quindi eseguita nel contesto dell'utente (script di logon, Intune "User context", ecc.), non come SYSTEM.

## Comandi
| Operazione | Comando | Exit code |
|---|---|---|
| Installazione / aggiornamento silenzioso | `CorbolSys-Setup-X.Y.Z.exe /silent` | 0 = ok, 3 = saltata (installata una versione più recente), 2 = errore |
| Forzare un downgrade | `CorbolSys-Setup-X.Y.Z.exe /silent /force` | 0 = ok |
| Disinstallazione silenziosa | `"%LOCALAPPDATA%\Programs\CorbolSys\Uninstall.exe" /uninstall /silent` | 0 = ok |

In modalità silenziosa:
- l'avvio con Windows viene attivato alla prima installazione e mantenuto com'è negli aggiornamenti;
- CorbolSys viene avviata al termine;
- il collegamento sul desktop non viene creato, ma negli aggiornamenti resta se c'era già;
- se è installata **AppSys** (il nome precedente, fino alla 1.0.6) viene sostituita da CorbolSys, mantenendo dati e scelte: vedi [[Installazione|Installazione#passaggio-da-appsys-a-corbolsys]].

## Comandi dell'app
| Argomento | Effetto |
|---|---|
| *(nessuno)* / `/front` | avvia, o porta in primo piano il widget se già aperta |
| `/analysis` | apre l'analisi approfondita (nell'istanza aperta, se c'è) |
| `/topmost` | attiva/disattiva *Sempre in primo piano* |
| `/exit` | chiude l'istanza aperta |
| `/report <file>` | analisi completa salvata su file, senza interfaccia; non disturba l'istanza aperta |

Esempio per raccogliere il report di un utente con uno script:
```powershell
$out = "$env:TEMP\CorbolSys-$env:COMPUTERNAME.txt"
Start-Process "$env:LOCALAPPDATA\Programs\CorbolSys\CorbolSys.exe" -ArgumentList "/report", "`"$out`"" -Wait
```

## Cosa viene scritto
| Elemento | Percorso |
|---|---|
| Programma | `%LOCALAPPDATA%\Programs\CorbolSys\CorbolSys.exe`, `Uninstall.exe` |
| Menu Start | `%APPDATA%\Microsoft\Windows\Start Menu\Programs\CorbolSys.lnk` (AppUserModelID `AppSys.Widget`, rimasto dal nome precedente) |
| Avvio automatico | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\CorbolSys` |
| App installate | `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\CorbolSys` |
| Impostazioni | `%APPDATA%\CorbolSys\settings.txt` |
| Cronologia | `%APPDATA%\CorbolSys\history.csv` (ultimi 7 giorni) |
| Assistente locale | `%LOCALAPPDATA%\CorbolSys\ai` (solo se scaricato da CorbolSys; riusa `%LOCALAPPDATA%\CorbolIp\ai` e `%LOCALAPPDATA%\CorbolPad\ai`) |

## Impostazioni
Si possono preimpostare in `%APPDATA%\CorbolSys\settings.txt` (una riga `chiave=valore`, `1` acceso, `0` spento):

| Chiave | Significato | Default |
|---|---|---|
| `lang` | `auto`, `it`, `en` | `auto` |
| `theme` | `auto`, `dark`, `light` | `auto` |
| `opacity` | da 30 a 100 | `90` |
| `compact`, `topmost`, `visible` | modalità compatta, sempre in primo piano, widget visibile | `0`, `0`, `1` |
| `show.gpu`, `show.disks`, `show.net`, `show.temp`, `show.procs` | righe del widget | `1` |
| `tray.cpu` | uso della CPU nell'icona della tray | `1` |
| `alerts` | avvisi | `1` |
| `history` | cronologia su file | `1` |
| `updates` | controllo automatico degli aggiornamenti | `0` |
| `ai.enabled`, `ai.provider`, `ai.anon` | assistente AI: `0/1`; `local`, `claude`, `claudecode`, `openai`; anonimizzazione `0/1` | `0`, `local`, `1` |
| `ai.claudecode.config` | account di Claude Code: cartella di configurazione (`CLAUDE_CONFIG_DIR`), vuoto = account predefinito | vuoto |
| `ai.local.model`, `ai.local.variant` | `qwen3.5-2b`, `qwen3.5-4b`; `auto` (GPU con riserva sul processore), `cpu`, `vulkan` | secondo la RAM, `auto` |
| `ai.openai.url`, `ai.openai.model` | servizio compatibile OpenAI | |

Le chiavi API sono cifrate per l'utente e vanno inserite dall'interfaccia. Se mancano tutte le impostazioni `ai.*`, al primo avvio CorbolSys le importa da `%APPDATA%\CorbolIp\settings.txt`.

### Formato della cronologia
`history.csv` (UTF-8 con BOM, si apre direttamente in Excel) ha una riga di intestazione, nella lingua dell'interfaccia, e poi una riga al minuto, separata da `;`: data e ora, CPU media, CPU massima, RAM %, GPU %, attività dischi %, temperatura massima, lettura e scrittura dischi (KB/s), download e upload (KB/s), processo con più CPU, processo con più memoria. I valori sono numeri interi; `-1` = dato non disponibile. I file delle versioni 1.0.0 e 1.0.1, senza intestazione, vengono convertiti al primo avvio.

## Rete
- **Monitoraggio, avvisi, cronologia e analisi: nessuna connessione.** I dati vengono da API e contatori di Windows, WMI e registro eventi.
- Aggiornamenti (solo su richiesta o con il controllo automatico attivo): HTTPS verso `api.github.com`; l'installer arriva da `github.com` / `objects.githubusercontent.com`.
- Assistente AI (spento di default): l'assistente locale scarica una volta il modello da `huggingface.co` e llama.cpp da `github.com` (solo quando l'utente preme *Scarica*), poi lavora senza rete con `llama-server.exe` in ascolto solo su `127.0.0.1`. Con Claude o un servizio compatibile OpenAI: HTTPS verso `api.anthropic.com` o l'indirizzo configurato, solo quando l'utente preme *Spiega con l'AI* o *Chiedi*. Claude Code usa la propria connessione.

Per gestire gli aggiornamenti centralmente lascia spento il controllo automatico (è il default) e distribuisci le nuove versioni con `/silent`.

## Lingua
CorbolSys e l'installer seguono la lingua di Windows (italiano, inglese o un'altra lingua inclusa; altrimenti inglese). Per imporre una lingua scrivi `lang=it` o `lang=en` in `%APPDATA%\CorbolSys\settings.txt` prima dell'installazione: la usano sia l'installer sia l'app. Vedi [[Lingue e traduzioni|Lingue-e-traduzioni]].
