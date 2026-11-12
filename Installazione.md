# Installazione

## Requisiti
- Windows 10 o Windows 11, 64 bit
- .NET Framework 4.x (già incluso in Windows)
- **Non servono permessi di amministratore**

## Installare
1. Scarica `CorbolSys-Setup-X.Y.Z.exe` dalla pagina [Releases](https://github.com/corbolma/CorbolSys/releases/latest).
2. Avvialo. Se Windows mostra *"Windows ha protetto il PC"*, clicca **Ulteriori informazioni → Esegui comunque** (vedi [[Domande frequenti|Domande-frequenti]]).
3. Scegli le opzioni:
   - **Avvia CorbolSys all'accensione del PC** (consigliato: così la cronologia copre tutta la giornata)
   - **Crea un collegamento sul desktop**
   - **Avvia CorbolSys al termine**
4. Clicca **Installa**.

CorbolSys viene installata in `%LOCALAPPDATA%\Programs\CorbolSys` e compare nel menu Start.

Se usi già **CorbolIp** con l'assistente AI configurato, al primo avvio CorbolSys ne riprende le impostazioni (servizio, modello, chiavi API). Se CorbolIp o CorbolPad hanno già scaricato l'assistente locale, CorbolSys usa quei file senza scaricarli di nuovo.

## Fissarla alla barra delle applicazioni
Windows non permette agli installer di farlo in automatico:

1. Apri **Start** e cerca **CorbolSys**
2. Tasto destro → **Aggiungi alla barra delle applicazioni**

> Fissala **dal menu Start**, non trascinando l'exe da Esplora file: solo così il tasto destro sull'icona mostra le voci *Analisi approfondita*, *Mostra in primo piano*, *Sempre in primo piano (sì/no)* ed *Esci da CorbolSys*.

## Aggiornare
- Dal menu di CorbolSys: **Aggiornamenti → Controlla ora**. Se c'è una versione nuova, CorbolSys scarica l'installer dalla pagina [Releases](https://github.com/corbolma/CorbolSys/releases), controlla che lo SHA-256 sia quello pubblicato nelle note della release e lo avvia.
- Con **Aggiornamenti → Controlla automaticamente** il controllo avviene una volta al giorno (spento di default): una notifica avvisa quando c'è una novità, e in cima al menu compare *Aggiorna a CorbolSys X.Y.Z...*.
- Oppure scarica e avvia a mano l'ultimo installer.

Il pulsante dell'installer indica cosa succederà:

| Pulsante | Significato |
|---|---|
| **Installa** | CorbolSys non è installata |
| **Aggiorna** | è installata una versione più vecchia |
| **Reinstalla** | è già installata la stessa versione |
| **Installa comunque** | è installata una versione **più recente**: attenzione, tornerai indietro |

L'installer chiude CorbolSys se è aperta, sostituisce i file e **mantiene impostazioni e cronologia**.

## Passaggio da AppSys a CorbolSys
Fino alla versione 1.0.6 l'app si chiamava **AppSys**. Per passare al nome nuovo basta aggiornare come al solito: in AppSys **Aggiornamenti → Controlla ora**, oppure avviando l'installer di CorbolSys. L'installer:
- chiude AppSys e sposta impostazioni, cronologia e file dell'assistente locale nelle cartelle nuove (`%APPDATA%\CorbolSys`, `%LOCALAPPDATA%\CorbolSys`);
- toglie la vecchia installazione: cartella del programma, collegamenti, voce in *App installate*;
- mantiene le scelte fatte: avvio con Windows e collegamento sul desktop;
- fa aprire CorbolSys all'icona fissata sulla barra delle applicazioni.

Le chiavi API dell'assistente restano valide. Se l'icona fissata mostra ancora il nome AppSys, toglila e fissa di nuovo CorbolSys dal menu Start.

## Disinstallare
**Impostazioni → App → App installate → CorbolSys → Disinstalla**.

Vengono rimossi programma, collegamenti, avvio automatico, impostazioni, cronologia e i file dell'assistente locale scaricati da CorbolSys (`%LOCALAPPDATA%\CorbolSys`). I file dell'assistente scaricati da CorbolIp o CorbolPad restano.
