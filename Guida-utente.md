# Guida utente

## Il widget
Il widget resta **incollato al desktop**: sta sotto le finestre aperte, rimane visibile quando premi **Win+D** e non compare in Alt+Tab.

- **Spostarlo:** trascinalo col mouse; la posizione viene ricordata.
- **Clic su un disco** (C:, D:...): apre lo [spazio su disco](#spazio-su-disco) di quel disco.
- **Doppio clic:** apre l'[[analisi approfondita|Analisi-approfondita]].
- **Menu:** tasto destro sul widget.

### Le righe
| Riga | Contenuto |
|---|---|
| Titolo | nome del PC e, a destra, da quanto è acceso (⏱) |
| Sottotitolo | modello del processore e RAM totale |
| **CPU** | uso del processore |
| **RAM** | memoria in uso, in percentuale e in GB (usata / totale) |
| **GPU** | uso della scheda video, calcolato come in Gestione attività (il motore più impegnato) |
| Grafico | ultimi 60 secondi: CPU (area blu), RAM (viola), GPU (arancione tratteggiato) |
| **DISCO** (in inglese **DISK**) | lettura (R) e scrittura (W) al secondo e, a destra, percentuale di tempo in cui i dischi sono attivi |
| **C:**, **D:**... | spazio occupato di ogni volume, con lo spazio libero |
| **RETE** (in inglese **NET**) | download ↓ e upload ↑ |
| **TEMP**, **BATT** | temperatura (se il PC la espone, vedi [[Domande frequenti|Domande-frequenti]]) e carica della batteria (⚡ in carica, 🔌 collegato) |
| **PROCESSI** | i 4 programmi che usano più CPU, con CPU e memoria privata. I processi con lo stesso nome sono sommati (es. *msedge ×24*) |

Colori delle barre e dei valori: normali sotto l'80%, **gialli** dall'80%, **rossi** dal 92%.

### Dettagli da mostrare
Dal menu **Dettagli da mostrare** scegli quali righe vedere: *Scheda video (GPU)*, *Dischi*, *Rete*, *Temperatura e batteria*, *Processi più pesanti* (tutti accesi di default).

### Aspetto
Dal menu **Aspetto**: tema automatico (segue Windows), scuro o chiaro; opacità dal 50 al 100%; **modalità compatta** (solo CPU, RAM, GPU, dischi, rete e temperatura, senza grafico e processi).

## L'icona vicino all'orologio
- L'icona mostra le **barre della CPU** degli ultimi secondi: verde, gialla dal 70%, rossa dal 90%. Si può tornare all'icona normale da *Monitoraggio → Uso della CPU nell'icona della tray*.
- **Passaggio del mouse:** CPU, RAM e spazio libero del primo disco
- **Doppio clic:** mostra/nasconde il widget
- **Tasto destro:** stesso menu del widget

## L'icona fissata sulla barra delle applicazioni
Se hai fissato CorbolSys alla barra dal menu Start (vedi [[Installazione]]), il tasto destro sull'icona mostra, mentre CorbolSys è aperta:

| Voce | Cosa fa |
|---|---|
| **Analisi approfondita** | apre l'analisi |
| **Mostra in primo piano** | porta il widget sopra le finestre finché non clicchi altrove |
| **Sempre in primo piano (sì/no)** | attiva o disattiva *Sempre in primo piano* |
| **Esci da CorbolSys** | chiude CorbolSys |

## Avvisi
Con **Monitoraggio → Avvisi quando qualcosa resta al limite** (acceso di default) CorbolSys mostra una notifica quando:

| Avviso | Quando |
|---|---|
| Processore al massimo | la CPU resta sopra il 90% (media degli ultimi 30 secondi) per più di 2 minuti; indica il programma più pesante |
| Memoria quasi esaurita | la RAM resta sopra il 92% per più di un minuto; indica il programma che ne usa di più |
| PC molto caldo | la temperatura resta sopra 90 °C per più di 30 secondi |
| Batteria quasi scarica | 10% o meno, senza alimentatore |
| Disco quasi pieno | meno del 5% o meno di 2 GB liberi su un volume (controllato ogni 5 minuti, ripetuto al massimo ogni 6 ore) |

Ogni avviso si ripete al massimo ogni 30 minuti. **Clic sulla notifica** apre l'analisi approfondita.

## Cronologia
Ogni minuto CorbolSys salva un riassunto: media e picco della CPU, RAM, GPU, attività dei dischi, temperatura massima, rete, il processo che ha usato più CPU e quello con più memoria.

- Le ultime **24 ore** restano in memoria finché CorbolSys è aperta.
- Con **Monitoraggio → Registra la cronologia** (acceso di default) i riassunti vanno anche nel file `%APPDATA%\CorbolSys\history.csv`, che tiene gli ultimi **7 giorni**. *Apri la cronologia* lo apre nel Blocco note.

La cronologia resta sul PC. La usano l'analisi (carico delle ultime ore) e l'assistente AI, per rispondere a domande come *"perché stamattina il PC era lento?"*.

## Spazio su disco
Mostra cosa occupa spazio: cartelle e file ordinati per dimensione, con una barra che indica quanta parte occupano.

- **Doppio clic** (o Invio) su una cartella per entrarci; **↑ Su**, il tasto Backspace o il tasto "indietro" del mouse per tornare indietro.
- Il menu in alto cambia disco; **Apri in Esplora file** apre la cartella attuale.
- **Tasto destro** su una voce: *Apri*, *Apri in Esplora file* (per i file, la mostra selezionata), *Copia percorso*.
- I file più piccoli sono riassunti in una riga *(altri N file)*.
- Il calcolo gira in background: le dimensioni compaiono man mano (un disco intero può richiedere qualche minuto). CorbolSys ricorda le cartelle già calcolate: entrarci è immediato. **Aggiorna** ricalcola la cartella attuale.

La finestra non elimina nulla: per cancellare usa Esplora file (così i file finiscono nel Cestino). Non segue i collegamenti (junction, link simbolici) e non conta i file di OneDrive che sono solo nel cloud. Senza permessi di amministratore alcune cartelle di sistema non sono leggibili: le dimensioni sono allora minime, e la barra in basso lo dice.

## Pulizia disco
Elimina file che non servono o che Windows e i programmi ricreano da soli, **senza permessi di amministratore**:

| Categoria | Cosa elimina | Spuntata di default |
|---|---|---|
| File temporanei dell'utente | file nella cartella temporanea non modificati da almeno 24 ore | sì |
| Cache delle miniature | anteprime di Esplora file (quelle in uso restano) | sì |
| Cache degli shader | DirectX, NVIDIA, AMD | sì |
| File Internet temporanei | cache web di Windows e dei programmi | sì |
| Segnalazioni errori di Windows | rapporti sui blocchi, inviati o in attesa | sì |
| Dump dei programmi bloccati | copie di memoria dei programmi bloccati | sì |
| Cache dei browser | Edge, Chrome, Firefox, Brave: solo la cache, **non password, cronologia, cookie o preferiti** | no |
| Cestino | i file che hai eliminato: dopo non si recuperano | no |

1. La finestra calcola quanto occupa ogni categoria; selezionandone una compare la descrizione.
2. Spunta cosa eliminare e premi **Pulisci**: un riepilogo con il totale chiede conferma (con un avviso in più se c'è il Cestino o se un browser è aperto).
3. Alla fine vedi lo spazio liberato e quanti file sono stati saltati perché in uso.

Per i **file di sistema** (aggiornamenti di Windows, file di installazione...) il pulsante *Pulizia file di sistema di Windows...* apre la Pulizia disco di Windows; *Sensore memoria* apre le impostazioni di Windows per la pulizia automatica; *Spazio su disco...* apre la finestra descritta sopra, per trovare le cartelle più grandi.

**Sicurezza:** CorbolSys cancella solo nella cartella temporanea dell'utente e in un elenco chiuso di cartelle di cache dentro `%LOCALAPPDATA%`, mai altrove, e non segue collegamenti (junction, link simbolici) che porterebbero fuori da queste cartelle.

## Porte aperte
*Dalla versione 1.3.0.* **Porte aperte...** nel menu (oppure un doppio clic sul controllo *Porte aperte* dell'[[analisi|Analisi-approfondita]]) mostra le porte su cui il PC accetta connessioni. Non è un antivirus: serve a capire **cosa il PC espone alla rete**, per esempio un Desktop remoto acceso senza saperlo o un database di prova aperto a tutta la rete.

| Colonna | Cosa dice |
|---|---|
| **Porta** | protocollo (TCP o UDP) e numero |
| **Programma** | il programma che la apre e, per i servizi di Windows, il nome del servizio |
| **Raggiungibile** | *solo da questo PC* (innocuo), *dalla rete di* un certo indirizzo, *da tutte le reti* |
| **Firewall** | se il firewall di Windows lascia entrare le connessioni dall'esterno (lettura delle regole, approssimata) |
| **Valutazione** | *normale*, *da sapere*, *da guardare* o *sospetta*, con il motivo |

Cosa fa scattare la valutazione:
- **sospetta**: programma senza firma digitale, in una cartella dell'utente (Download, AppData, Temp...), che accetta connessioni dalla rete; porte tipiche di programmi di controllo nascosto (4444, 31337, 6667...);
- **da guardare**: programmi di controllo remoto (AnyDesk, TeamViewer, RustDesk, agenti RMM...), Desktop remoto (3389), VNC, FTP e Telnet, server di sviluppo e database aperti a tutta la rete, programmi senza firma;
- **da sapere**: condivisione di file e stampanti, server SSH, programmi che senza permessi di amministratore non si riescono a identificare.

Se il firewall blocca la porta, la valutazione scende di un gradino. Selezionando una porta si vedono percorso, firma e motivo; **Apri cartella del programma** lo mostra in Esplora file, **Copia elenco** copia tutto. Di default si vedono solo le porte raggiungibili dalla rete; la casella in alto mostra anche quelle solo locali. Le porte UDP temporanee (dalla 49152) dei programmi che fanno da client non si contano.

Tutto in sola lettura, senza permessi di amministratore e **senza traffico di rete**: la firma dei programmi si verifica senza controlli online. Guarda solo dal PC: non vede, per esempio, le porte che il router inoltra verso il PC.

## Il menu
| Voce | Cosa fa |
|---|---|
| **Analisi approfondita...** | apre l'[[analisi|Analisi-approfondita]] |
| **Assistente AI...** | imposta l'[[assistente|Assistente-AI]] |
| **Spazio su disco...** | apre lo [spazio su disco](#spazio-su-disco) |
| **Pulizia disco...** | apre la [pulizia disco](#pulizia-disco) |
| **Porte aperte...** | apre l'elenco delle [porte aperte](#porte-aperte) |
| **Gestione attività** | apre la Gestione attività di Windows |
| **Copia stato attuale** | copia negli appunti CPU, RAM, GPU, dischi, temperatura, batteria e tempo di accensione |
| **Mostra widget** | mostra o nasconde il widget |
| **Dettagli da mostrare**, **Aspetto** | vedi sopra |
| **Monitoraggio** | avvisi, CPU nell'icona, cronologia |
| **Lingua / Language** | automatica (come Windows), italiano o inglese |
| **Sempre in primo piano** | il widget resta sopra le finestre invece che sul desktop |
| **Avvia con Windows** | avvio automatico all'accesso |
| **Aggiornamenti** | *Controlla ora* e *Controlla automaticamente (una volta al giorno)* |
| **Guida** | apre questa guida (in italiano, oppure in inglese con le altre lingue) |
| **Benvenuto...** | riapre la presentazione del primo avvio (vedi sotto) |
| **Informazioni su CorbolSys**, **Esci** | |

### Presentazione e guida
*Dalla versione 1.2.0.* Al primo avvio compare una presentazione in 4 schede: il widget, il menu col tasto destro, *Il PC è lento?* (l'analisi approfondita) e *Disco pieno?* (spazio su disco, pulizia e avvisi). Si scorre con **Avanti** / **Indietro** o con le frecce, **Salta** o Esc la chiudono; compare una volta sola e si riapre da **Benvenuto...** nel menu.

Nelle finestre Analisi approfondita, Spazio su disco, Pulizia disco e Assistente AI il pulsante **?** (o il tasto **F1**) apre la pagina di questa guida che parla di quella finestra.
