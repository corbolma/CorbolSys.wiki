# Analisi approfondita

Si apre dal menu (**Analisi approfondita...**), con un **doppio clic sul widget** o cliccando un avviso. Esegue 17 controlli in **10-40 secondi**, tutti in sola lettura e **senza permessi di amministratore**: non modifica nulla sul PC.

## La finestra
- A sinistra l'elenco dei controlli con l'esito: 🟢 tutto bene, 🟠 attenzione, 🔴 problema, ⚪ informazione (o dato non disponibile).
- **Selezionando un controllo** compaiono sotto i dettagli e cosa fare. Alla fine viene selezionato da solo il primo problema.
- In basso la **conclusione** con il punteggio e i tre consigli più importanti.
- **Spazio su disco...** e **Pulizia disco...** aprono le finestre per trovare cosa occupa spazio e liberarlo (vedi [[Guida utente|Guida-utente]]).
- **Ripeti** rifà l'analisi; **Copia report** e **Salva report...** producono il testo completo per l'assistenza (con la conversazione dell'assistente AI, se c'è).
- Con l'[[assistente AI|Assistente-AI]] attivo, a destra c'è il riquadro per *Spiega con l'AI* e le domande.

> Il carico di CPU e memoria si basa su quanto CorbolSys ha osservato. Appena avviata vede solo l'ultimo minuto; lasciandola accesa l'analisi considera anche l'ultima ora e le ultime 24 ore.

## I controlli e le soglie
| Controllo | Cosa guarda | 🟠 Attenzione | 🔴 Problema |
|---|---|---|---|
| **Sistema** | versione di Windows, modello, CPU, RAM, scheda video e data del driver, data di installazione, da quanto è acceso, processi/thread/handle | acceso da 14 giorni o più senza riavvio | |
| **Processore** | uso ora, media e picco dell'ultima ora, minuti sopra l'80% nelle 24 ore, processi più pesanti | media dell'ultima ora ≥ 60% o ora ≥ 80% | media ≥ 85% o ora ≥ 95% |
| **Memoria** | RAM usata, memoria impegnata (RAM + file di paging), file di paging, media e picco nelle 24 ore, processi più pesanti | RAM ≥ 85% | RAM ≥ 95% o memoria impegnata ≥ 92% |
| **Spazio su disco** | spazio libero di ogni volume | < 12% libero, o < 15 GB sul disco di sistema | < 5% libero, o < 5 GB sul disco di sistema |
| **Salute dei dischi** | stato dei dischi fisici (SSD, HDD, NVMe, SATA, USB). Come amministratore anche usura, temperatura, ore di accensione ed errori non corretti | stato "attenzione", usura ≥ 90% o errori non corretti | stato "guasto" o guasto imminente (SMART) |
| **Errori dei dischi** | registro di sistema, ultimi 14 giorni: blocchi danneggiati, errori di I/O, reset del controller, errori NTFS | qualunque errore | blocchi danneggiati o errori di lettura (disk 7, 11, 51) |
| **Arresti anomali** | ultimi 30 giorni: schermate blu (BugCheck 1001) e spegnimenti improvvisi (Kernel-Power 41) | 3 o più spegnimenti improvvisi | almeno una schermata blu |
| **Errori hardware** | segnalazioni WHEA degli ultimi 30 giorni (processore, memoria, PCIe) | errori corretti | errori gravi |
| **Programmi bloccati** | programmi che si sono chiusi o non rispondevano negli ultimi 7 giorni, con il modulo responsabile | 10 o più blocchi | |
| **Temperatura** | temperatura attuale e massima delle 24 ore | ≥ 80 °C | ≥ 90 °C |
| **Batteria** | carica, capacità attuale rispetto a quella di progetto, cicli di carica | salute < 70% | salute < 50% |
| **Avvio automatico** | programmi che partono con Windows (registro e cartella Esecuzione automatica), anche quelli disattivati | più di 15 attivi | |
| **Aggiornamenti di Windows** | ultimo aggiornamento installato, riavvio in sospeso | ultimo aggiornamento più di 60 giorni fa, o riavvio in sospeso | |
| **Antivirus** | antivirus registrati in Sicurezza di Windows, attivi e aggiornati | definizioni non aggiornate | nessun antivirus attivo |
| **Porte aperte** | porte raggiungibili dalla rete, programmi che le aprono, firewall (vedi [[Porte aperte|Guida-utente#porte-aperte]]; doppio clic per l'elenco) | porte da guardare o firewall spento | porte sospette |
| **Dispositivi e driver** | dispositivi con errori in Gestione dispositivi (esclusi quelli disattivati o scollegati) | almeno uno | |
| **File temporanei** | cartella temporanea dell'utente e Cestino | più di 10 GB recuperabili | |
| **Indice di affidabilità** | indice di stabilità di Windows (Monitoraggio affidabilità), da 1 a 10 | < 6 | < 3 |

## Il punteggio
Si parte da **100**: ogni problema 🔴 toglie 18 punti, ogni attenzione 🟠 ne toglie 7. La conclusione dice:
- **Il PC è in buona salute**: nessun problema e nessuna attenzione
- **Il PC funziona, con alcuni punti da sistemare**: solo attenzioni
- **Ci sono problemi da risolvere**: almeno un problema

## Report senza interfaccia
Per l'assistenza o per uno script:
```bat
"%LOCALAPPDATA%\Programs\CorbolSys\CorbolSys.exe" /report C:\percorso\report.txt
```
Raccoglie i dati per qualche secondo, esegue l'analisi completa e salva il report (UTF-8), senza aprire finestre e senza disturbare CorbolSys se è già aperta.
