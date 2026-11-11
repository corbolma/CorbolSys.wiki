# Guida utente

## Il widget
Il widget resta **incollato al desktop**: sta sotto le finestre aperte, rimane visibile quando premi **Win+D** e non compare in Alt+Tab.

- **Spostarlo:** trascinalo col mouse; la posizione viene ricordata.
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
Se hai fissato AppSys alla barra dal menu Start (vedi [[Installazione]]), il tasto destro sull'icona mostra, mentre AppSys è aperta:

| Voce | Cosa fa |
|---|---|
| **Analisi approfondita** | apre l'analisi |
| **Mostra in primo piano** | porta il widget sopra le finestre finché non clicchi altrove |
| **Sempre in primo piano (sì/no)** | attiva o disattiva *Sempre in primo piano* |
| **Esci da AppSys** | chiude AppSys |

## Avvisi
Con **Monitoraggio → Avvisi quando qualcosa resta al limite** (acceso di default) AppSys mostra una notifica quando:

| Avviso | Quando |
|---|---|
| Processore al massimo | la CPU resta sopra il 90% (media degli ultimi 30 secondi) per più di 2 minuti; indica il programma più pesante |
| Memoria quasi esaurita | la RAM resta sopra il 92% per più di un minuto; indica il programma che ne usa di più |
| PC molto caldo | la temperatura resta sopra 90 °C per più di 30 secondi |
| Batteria quasi scarica | 10% o meno, senza alimentatore |
| Disco quasi pieno | meno del 5% o meno di 2 GB liberi su un volume (controllato ogni 5 minuti, ripetuto al massimo ogni 6 ore) |

Ogni avviso si ripete al massimo ogni 30 minuti. **Clic sulla notifica** apre l'analisi approfondita.

## Cronologia
Ogni minuto AppSys salva un riassunto: media e picco della CPU, RAM, GPU, attività dei dischi, temperatura massima, rete, il processo che ha usato più CPU e quello con più memoria.

- Le ultime **24 ore** restano in memoria finché AppSys è aperta.
- Con **Monitoraggio → Registra la cronologia** (acceso di default) i riassunti vanno anche nel file `%APPDATA%\AppSys\history.csv`, che tiene gli ultimi **7 giorni**. *Apri la cronologia* lo apre nel Blocco note.

La cronologia resta sul PC. La usano l'analisi (carico delle ultime ore) e l'assistente AI, per rispondere a domande come *"perché stamattina il PC era lento?"*.

## Il menu
| Voce | Cosa fa |
|---|---|
| **Analisi approfondita...** | apre l'[[analisi|Analisi-approfondita]] |
| **Assistente AI...** | imposta l'[[assistente|Assistente-AI]] |
| **Gestione attività** | apre la Gestione attività di Windows |
| **Copia stato attuale** | copia negli appunti CPU, RAM, GPU, dischi, temperatura, batteria e tempo di accensione |
| **Mostra widget** | mostra o nasconde il widget |
| **Dettagli da mostrare**, **Aspetto** | vedi sopra |
| **Monitoraggio** | avvisi, CPU nell'icona, cronologia |
| **Lingua / Language** | automatica (come Windows), italiano o inglese |
| **Sempre in primo piano** | il widget resta sopra le finestre invece che sul desktop |
| **Avvia con Windows** | avvio automatico all'accesso |
| **Aggiornamenti** | *Controlla ora* e *Controlla automaticamente (una volta al giorno)* |
| **Informazioni su AppSys**, **Esci** | |
