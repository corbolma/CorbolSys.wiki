# Domande frequenti

### Windows dice "Windows ha protetto il PC"
È SmartScreen: compare perché l'installer **non è firmato digitalmente** (un certificato di firma ha un costo). Clicca **Ulteriori informazioni → Esegui comunque**.
Puoi verificare che il file sia quello originale confrontando l'hash SHA-256 riportato nelle note della [release](https://github.com/corbolma/CorbolSys/releases):
```powershell
Get-FileHash .\CorbolSys-Setup-X.Y.Z.exe -Algorithm SHA256
```

### Il widget è sparito
Probabilmente è stato nascosto. Fai **doppio clic** sull'icona di CorbolSys vicino all'orologio, oppure riavvia CorbolSys dal menu Start: se è già aperta, il widget ricompare.

### Non trovo l'icona vicino all'orologio
Su Windows 11 le icone nuove finiscono sotto la freccia **^**. Trascinala sulla barra, oppure *Impostazioni → Personalizzazione → Barra delle applicazioni → Altre icone della barra delle applicazioni → CorbolSys*.

### Il tasto destro sull'icona fissata non mostra le voci di CorbolSys
- CorbolSys non è in esecuzione: le voci esistono solo mentre è aperta.
- Oppure l'icona è stata fissata trascinando l'exe: toglila dalla barra e rifissala da **Start → CorbolSys → tasto destro → Aggiungi alla barra delle applicazioni**.

### La temperatura non compare
CorbolSys legge le **zone termiche ACPI** che Windows espone senza permessi di amministratore. Molti PC fissi non le espongono, e allora la riga TEMP non c'è e l'analisi dice *"questo PC non espone la temperatura a Windows"*. Su alcuni portatili il valore è quello della scheda madre e non proprio del processore: va preso come indicazione.

### La GPU non compare
I contatori della scheda video ci sono da Windows 10 1709 con driver recenti. Se mancano (driver vecchi, desktop remoto, macchine virtuali) la riga GPU non compare. Si può nascondere anche da *Dettagli da mostrare*.

### L'attività del disco sembra bassa anche se il disco lavora
La percentuale è la **media di tutti i dischi fisici**: con due dischi, uno al 100% e uno fermo, risulta 50%.

### Perché la salute dei dischi non mostra usura e temperatura?
Windows le fornisce solo ai programmi avviati **come amministratore**. Senza, CorbolSys mostra lo stato generale (buono, attenzione, guasto) che basta a scoprire i guasti. Per i dettagli: tasto destro su CorbolSys nel menu Start → *Esegui come amministratore*, poi apri l'analisi.

### La memoria di un processo è diversa da quella di Gestione attività
CorbolSys mostra la **memoria privata** (quella che il processo usa solo per sé), sommata per tutti i processi con lo stesso nome. Gestione attività mostra di solito il *working set*, che conta anche parti condivise. I due valori sono vicini ma non uguali.

### "Spegnimenti improvvisi": ma ho spento io il PC
L'evento Kernel-Power 41 viene registrato quando Windows non si chiude normalmente: blocco, mancanza di corrente, batteria esaurita, tasto di accensione tenuto premuto. Se l'hai fatto tu, ignoralo: con meno di 3 casi in 30 giorni è solo un'informazione.

### L'analisi dice di riavviare ma spengo il PC ogni sera
Con l'**avvio rapido** di Windows, *Arresta* non azzera il sistema: è più simile a un'ibernazione. Per un riavvio vero usa **Riavvia**.

### Quante risorse usa CorbolSys?
Un campione al secondo, con priorità bassa: di solito meno dell'1% di CPU e circa 40 MB di memoria. L'assistente locale, solo mentre risponde, usa 2-4 GB di RAM e il processore o la scheda video; si chiude dopo 5 minuti senza richieste.

### Come aggiorno CorbolSys?
Tasto destro → **Aggiornamenti → Controlla ora**. Vedi [[Installazione]].

### Avevo AppSys: dov'è finita?
Dalla versione 1.1.0 AppSys si chiama CorbolSys. Aggiornando AppSys si installa CorbolSys, con impostazioni e cronologia: vedi [[Passaggio da AppSys a CorbolSys|Installazione#passaggio-da-appsys-a-corbolsys]].

### L'assistente locale ha detto una cosa sbagliata
I modelli piccoli che girano sul PC a volte sbagliano o interpretano male i dati. Controlla sempre i dettagli del controllo nella finestra di analisi. Per risposte più accurate, e per i controlli aggiuntivi, usa Claude o un servizio compatibile OpenAI (vedi [[Assistente AI|Assistente-AI]]).

### Ho due abbonamenti Claude con utenze diverse: posso scegliere quale usare?
Sì: in **Assistente AI...**, sotto Claude Code, la riga **Account** sceglie il login. *Aggiungi...* crea un secondo account e apre Claude Code per il login; *Accedi di nuovo...* rifà il login dell'account scelto. L'email dell'account in uso si vede nell'elenco. Vedi [[Assistente AI|Assistente-AI#più-account-claude-code]].

### Dove sono le impostazioni e la cronologia?
In `%APPDATA%\CorbolSys`: `settings.txt` e `history.csv`. Vedi [[Distribuzione aziendale|Distribuzione-aziendale]].
