# Lingue e traduzioni

*English summary at the bottom.*

AppSys è disponibile in **italiano** e **inglese**, e altre lingue si possono aggiungere con un semplice file di testo, come in [AppIP](https://github.com/corbolma/AppIP/wiki/Lingue-e-traduzioni).

## Cambiare lingua
Tasto destro sul widget o sull'icona vicino all'orologio → **Lingua / Language**:

| Voce | Effetto |
|---|---|
| *Automatica (come Windows)* | predefinita: usa la lingua di Windows se AppSys la conosce, altrimenti l'inglese |
| *Italiano*, *English*, ... | forza una lingua, indipendentemente da Windows |

Il cambio vale subito per il menu e il widget. Le finestre già aperte (analisi, assistente AI) vanno chiuse e riaperte. La voce *Lingua / Language* ha sempre il nome in entrambe le lingue, così si trova anche se l'interfaccia è in una lingua che non si capisce.

Anche l'**assistente AI** risponde nella lingua scelta. I report dell'analisi, invece, sono scritti nella lingua attiva al momento dell'analisi.

La scelta è salvata in `%APPDATA%\AppSys\settings.txt` (`lang=auto`, `lang=it`, `lang=en`, ...). Anche **l'installer e la disinstallazione** usano la lingua scelta nell'app; alla prima installazione usano quella di Windows.

I numeri (es. `1,6 MB/s`) seguono le impostazioni internazionali di Windows, non la lingua scelta.

## Aggiungere una lingua
AppSys è open source (licenza MIT): le traduzioni sono benvenute, **non serve saper programmare**.

1. Nel repository, copia [`lang/_template.txt`](https://github.com/corbolma/AppSys/blob/main/lang/_template.txt) in `lang/<codice>.txt`, con il codice di lingua di Windows: `de.txt` (tedesco), `fr.txt` (francese), `es.txt` (spagnolo), `pt-BR.txt` (portoghese brasiliano)...
2. Nella prima riga scrivi il nome della lingua nella lingua stessa: `language = Deutsch`
3. Scrivi ogni traduzione dopo ` = `:
   ```
   Show widget = Widget anzeigen
   {0} free = {0} frei
   Temperature {0:0} °C. = Temperatur {0:0} °C.
   ```
4. Controlla con `lang-check.ps1`, compila con `build.bat` e prova dal menu *Lingua / Language*.
5. Apri una **pull request** con il nuovo file.

Regole:
- il testo a sinistra (inglese) è la chiave e **non va modificato**;
- mantieni i segnaposto `{0}`, `{1}` e quelli con formato come `{0:0}` o `{0:0.0}`, e gli a capo scritti come `\n`;
- una riga vuota o mancante viene mostrata in inglese;
- le righe che iniziano con `#` sono commenti; salva il file in **UTF-8**;
- i testi del widget devono restare brevi (es. `DISK` e `NET` sono etichette di riga);
- i nomi tecnici (CPU, RAM, GPU, SSD, NVMe, WHEA) di solito restano uguali.

Il modello contiene circa 430 frasi: menu, widget, avvisi, i 17 controlli dell'analisi con i loro consigli, la finestra dell'assistente AI, *Spazio su disco*, *Pulizia disco* e l'installer. Si può tradurre a più riprese: le frasi mancanti restano in inglese.

## Mantenere aggiornate le traduzioni
Quando nel codice si aggiungono o cambiano testi, `lang-check.ps1`:
- rigenera `lang/_template.txt` con tutte le frasi da tradurre, cercandole in tutti i file `.cs` del progetto;
- per ogni lingua elenca le frasi **mancanti** (`missing`), quelle **obsolete** non più usate (`obsolete`) e i **segnaposto** sbagliati (`placeholder`, in questo caso esce con errore).

```bat
powershell -ExecutionPolicy Bypass -File lang-check.ps1
```

Per chi modifica il codice: ogni nuovo testo visibile va scritto per esteso con `L.T("italiano", "english")`, oppure `L.F("{0} liberi", "{0} free", v)` se contiene parti variabili (anche nelle voci di menu: `Mi(...)`, `Toggle(...)`). Lo script trova solo i testi scritti così:
- mai costruire frasi a pezzi (`"Restano " + v + " liberi"`): non sarebbero traducibili;
- mai passare testi presi da tabelle o variabili (`L.T(nomi[i], names[i])`): non finirebbero nel modello.

---

## English
AppSys speaks **English and Italian**: it follows the Windows display language, and you can switch from the tray/widget menu **Lingua / Language**. The AI assistant answers in the same language.
**Want AppSys in your language?** Copy `lang/_template.txt` to `lang/<code>.txt` (e.g. `de.txt`), fill in the translations after ` = `, check them with `lang-check.ps1` and open a pull request — no coding required.
Full instructions: [lang/README.md](https://github.com/corbolma/AppSys/blob/main/lang/README.md).
