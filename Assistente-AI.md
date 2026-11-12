# Assistente AI

L'assistente è **facoltativo** e **spento di default**. Si imposta da **Assistente AI...** nel menu: è la stessa finestra di CorbolIp. Se CorbolIp ha già l'assistente configurato, CorbolSys ne riprende le impostazioni al primo avvio.

## Servizi
| Servizio | Cosa serve | Dove vanno i dati |
|---|---|---|
| **Assistente locale** (predefinito) | niente chiave: si scarica una volta Qwen3.5 2B o 4B (1,2 o 2,6 GB secondo la RAM) e llama.cpp. Se CorbolIp o CorbolPad li hanno già scaricati, si usano quelli | **restano sul PC** |
| **Claude** | una chiave API da [console.anthropic.com](https://console.anthropic.com/settings/keys) | API di Anthropic |
| **Claude Code** | Claude Code installato e il login con il tuo abbonamento Claude (solo uso personale) | Anthropic, tramite Claude Code avviato senza strumenti |
| **Compatibile OpenAI** | indirizzo, chiave e modello (OpenAI, OpenRouter, Ollama, LM Studio...) | il servizio indicato; Ollama e LM Studio sul PC non mandano nulla fuori |

*Prova connessione* verifica che il servizio risponda. Le chiavi API sono cifrate per il tuo utente Windows (DPAPI).

L'assistente locale si avvia alla prima richiesta (la prima volta può richiedere fino a un minuto) e si chiude dopo 5 minuti senza richieste, liberando la memoria. Usa la scheda video se c'è, altrimenti il processore.

## Nell'analisi
- **Spiega con l'AI**: cosa significano i risultati e cosa fare, partendo dal più importante.
- **Chiedi**: scrivi una domanda e premi Invio (Maiusc+Invio va a capo). La conversazione continua: puoi chiedere chiarimenti o approfondire. Esempi:
  - *Perché il PC è lento la mattina?*
  - *Cosa occupa spazio sul disco C?*
  - *Che cos'è il processo XYZ? Posso chiuderlo?*
  - *Da quando sono iniziate le schermate blu?*
- **Nuova conversazione** ricomincia da capo.
- **Cosa viene inviato** mostra il testo esatto mandato al servizio, compresi i risultati dei controlli.

L'assistente consiglia gli strumenti di Windows (Gestione attività, Impostazioni, Sicurezza di Windows, Gestione dispositivi, Pulizia disco), non programmi "pulitori"; non propone modifiche al registro né di spegnere le protezioni, e avvisa prima di qualunque passo che cancella dati.

## Controlli dell'assistente
Con **Claude** e i servizi **compatibili OpenAI** l'assistente può fare da sé fino a **8 controlli per risposta**, tutti in **sola lettura**, da una lista chiusa. Ogni controllo compare nel riquadro mentre viene eseguito (*» processi per memory ✓*).

| Controllo | Cosa fa |
|---|---|
| `top_processes` | processi ordinati per CPU, memoria o lettura/scrittura |
| `process_details` | percorso, produttore, descrizione, versione e ora di avvio dei processi con un certo nome |
| `event_log` | voci recenti del registro System o Application, per gravità ed eventualmente per origine |
| `resource_history` | cronologia delle risorse registrata da CorbolSys (fino a 24 ore, o 7 giorni con la cronologia su file) |
| `largest_folders` | dimensione delle sottocartelle di una cartella locale (massimo 20 secondi) |
| `stopped_services` | servizi automatici di Windows non in esecuzione |
| `installed_programs` | programmi installati, anche solo quelli degli ultimi N giorni |
| `startup_programs` | programmi all'avvio, attivi e disattivati |

Nessun comando di sistema e nessuna modifica: le richieste passano da WMI, registro, file system e API di .NET, con argomenti controllati. L'assistente locale (un modello piccolo) e Claude Code non usano questi controlli e lavorano solo sul report.

## Privacy
- I dati partono **solo quando premi** *Spiega con l'AI* o *Chiedi*.
- Con **Nascondi nome del PC, dominio, nome utente...** (attivo di default) questi dati diventano segnaposti (`[PC]`, `[USER]`...), anche dentro i percorsi come `C:\Users\[USER]`. La risposta torna in chiaro solo sul PC.
- Il report contiene la configurazione del PC, l'esito dei controlli, nomi dei programmi e dei processi, la cronologia delle risorse. I controlli dell'assistente possono aggiungere nomi di cartelle, voci del registro eventi e programmi installati.
