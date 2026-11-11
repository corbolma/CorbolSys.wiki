# Installazione

## Requisiti
- Windows 10 o Windows 11, 64 bit
- .NET Framework 4.x (già incluso in Windows)
- **Non servono permessi di amministratore**

## Installare
1. Scarica `AppSys-Setup-X.Y.Z.exe` dalla pagina [Releases](https://github.com/corbolma/AppSys/releases/latest).
2. Avvialo. Se Windows mostra *"Windows ha protetto il PC"*, clicca **Ulteriori informazioni → Esegui comunque** (vedi [[Domande frequenti|Domande-frequenti]]).
3. Scegli le opzioni:
   - **Avvia AppSys all'accensione del PC** (consigliato: così la cronologia copre tutta la giornata)
   - **Crea un collegamento sul desktop**
   - **Avvia AppSys al termine**
4. Clicca **Installa**.

AppSys viene installata in `%LOCALAPPDATA%\Programs\AppSys` e compare nel menu Start.

Se usi già **AppIP** con l'assistente AI configurato, al primo avvio AppSys ne riprende le impostazioni (servizio, modello, chiavi API). Se AppIP o AppPad hanno già scaricato l'assistente locale, AppSys usa quei file senza scaricarli di nuovo.

## Fissarla alla barra delle applicazioni
Windows non permette agli installer di farlo in automatico:

1. Apri **Start** e cerca **AppSys**
2. Tasto destro → **Aggiungi alla barra delle applicazioni**

> Fissala **dal menu Start**, non trascinando l'exe da Esplora file: solo così il tasto destro sull'icona mostra le voci *Analisi approfondita*, *Mostra in primo piano*, *Sempre in primo piano (sì/no)* ed *Esci da AppSys*.

## Aggiornare
- Dal menu di AppSys: **Aggiornamenti → Controlla ora**. Se c'è una versione nuova, AppSys scarica l'installer dalla pagina [Releases](https://github.com/corbolma/AppSys/releases), controlla che lo SHA-256 sia quello pubblicato nelle note della release e lo avvia.
- Con **Aggiornamenti → Controlla automaticamente** il controllo avviene una volta al giorno (spento di default): una notifica avvisa quando c'è una novità, e in cima al menu compare *Aggiorna ad AppSys X.Y.Z...*.
- Oppure scarica e avvia a mano l'ultimo installer.

Il pulsante dell'installer indica cosa succederà:

| Pulsante | Significato |
|---|---|
| **Installa** | AppSys non è installata |
| **Aggiorna** | è installata una versione più vecchia |
| **Reinstalla** | è già installata la stessa versione |
| **Installa comunque** | è installata una versione **più recente**: attenzione, tornerai indietro |

L'installer chiude AppSys se è aperta, sostituisce i file e **mantiene impostazioni e cronologia**.

## Disinstallare
**Impostazioni → App → App installate → AppSys → Disinstalla**.

Vengono rimossi programma, collegamenti, avvio automatico, impostazioni, cronologia e i file dell'assistente locale scaricati da AppSys (`%LOCALAPPDATA%\AppSys`). I file dell'assistente scaricati da AppIP o AppPad restano.
