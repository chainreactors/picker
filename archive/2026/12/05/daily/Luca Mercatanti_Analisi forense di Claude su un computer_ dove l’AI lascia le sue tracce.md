---
title: Analisi forense di Claude su un computer: dove l’AI lascia le sue tracce
url: https://luca-mercatanti.com/analisi-forense-claude/?utm_source=rss&utm_medium=rss&utm_campaign=analisi-forense-claude
source: Luca Mercatanti
date: 2026-12-05
fetch_date: 2026-12-06T09:37:03.395274
---

# Analisi forense di Claude su un computer: dove l’AI lascia le sue tracce

[![Luca Mercatanti](https://luca-mercatanti.com/wp-content/uploads/2026/05/logo-luca-mercatanti-2026.gif)](https://luca-mercatanti.com/)

* [Home](http://www.luca-mercatanti.com)
* [Chi sono](https://luca-mercatanti.com/about/)
* [Contatti](https://luca-mercatanti.com/contattami/)
* [Perizie Informatica Forense](https://luca-mercatanti.com/perizie-informatica-forense/)

![Luca Mercatanti - Le Iene](https://luca-mercatanti.com/wp-content/uploads/2018/05/Luca-Mercatanti-Iene.png)

**Dal 2007 mi occupo di Digital** e dal 2010 aiuto professionisti ed imprese nella Comunicazione Digitale e Marketing Online.
**Hacker e Smanettone Tecnologico.**

Dal 2019 sono**assistente in “Comunicazione Digitale”** all’Università Europea di Roma.
Dal Settembre 2007 divulgo le mie scoperte e conoscenze all’interno di questo Blog in forma completamente gratuita.
**Ogni anno ricevo circa 1.600.000 visitatori!**

**[Vuoi scoprire di più? Premi qui!](https://luca-mercatanti.com/about/)**

[![Luca Mercatanti](https://luca-mercatanti.com/wp-content/uploads/2026/05/logo-luca-mercatanti-2026.gif)](https://luca-mercatanti.com/)

[![Luca Mercatanti](https://luca-mercatanti.com/wp-content/uploads/2026/05/logo-luca-mercatanti-2026.gif)](https://luca-mercatanti.com/)

* [Home](http://www.luca-mercatanti.com)
* [Chi sono](https://luca-mercatanti.com/about/)
* [Contatti](https://luca-mercatanti.com/contattami/)
* [Perizie Informatica Forense](https://luca-mercatanti.com/perizie-informatica-forense/)

[![Luca Mercatanti](https://luca-mercatanti.com/wp-content/uploads/2026/05/logo-luca-mercatanti-2026.gif)](https://luca-mercatanti.com/)

##### Ultime pubblicazioni

![Analisi forense Claude](https://luca-mercatanti.com/wp-content/uploads/2026/12/analisi-forense-claude-110x110.jpg)

###### [Analisi forense di Claude su un computer: dove l’AI lascia le sue tracce](https://luca-mercatanti.com/analisi-forense-claude/)

9 minuti per leggere l'articolo

![](https://luca-mercatanti.com/wp-content/uploads/2026/08/tedx-luca-mercatanti-110x110.png)

###### [Salgo sul palco di TEDx Jesolo, il 20 Settembre](https://luca-mercatanti.com/salgo-sul-palco-di-tedx-jesolo-il-20-settembre/)

2 minuti per leggere l'articolo

![](https://luca-mercatanti.com/wp-content/uploads/2026/08/codice-nascosto-windows-11-110x110.png)

###### [GDID: il codice nascosto di Windows 11 che traccia ogni tua attività (e con cui l’FBI ha rintracciato un sospettato)](https://luca-mercatanti.com/gdid-il-codice-nascosto-di-windows-11-che-traccia-ogni-tua-attivita-e-con-cui-lfbi-ha-rintracciato-un-sospettato/)

4 minuti per leggere l'articolo

![](https://luca-mercatanti.com/wp-content/uploads/2026/06/chatgpt-come-prova-2-110x110.webp)

###### [Conversazioni di ChatGPT come prova nel processo](https://luca-mercatanti.com/conversazioni-di-chatgpt-come-prova-nel-processo/)

4 minuti per leggere l'articolo

![Analisi forense Claude](https://luca-mercatanti.com/wp-content/uploads/2026/12/analisi-forense-claude.jpg)

* [Informatica forense](https://luca-mercatanti.com/category/informatica-forense/)
* [Intelligenza artificiale](https://luca-mercatanti.com/category/intelligenza-artificiale/)

# Analisi forense di Claude su un computer: dove l’AI lascia le sue tracce

Dove Claude Desktop e Claude Code salvano prompt, conversazioni e azioni dell’agente su Windows, macOS e Linux, come acquisirli e come interpretarli correttamente in una consulenza tecnica.

5 Dicembre 2026

9 minuti per leggere l'articolo

Fino a poco tempo fa l’intelligenza artificiale entrava nei procedimenti quasi solo come argomento di discussione. Oggi entra come **fonte di prova**. Gli assistenti AI installati sui computer non si limitano più a rispondere a domande: leggono file, eseguono comandi, modificano documenti, si collegano a servizi esterni. Tutto questo lascia tracce sul disco, e queste tracce possono raccontare cosa ha chiesto l’utente, cosa ha fatto l’agente e in quale momento.

In questo articolo analizzeremo dove e come **Claude**, l’assistente di Anthropic, conserva i propri dati su un computer: l’applicazione desktop per Windows e macOS e **Claude Code**, l’agente da riga di comando usato da sviluppatori e tecnici. Lo spunto viene dall’ottimo lavoro di Damien Attoe, [AI Forensics: When AI Becomes Evidence](https://digital4n6withdamien.blogspot.com/2026/11/ai-forensics-when-ai-becomes-evidence.html), dedicato all’app desktop per Windows. Qui estenderemo l’analisi a Claude Code e a macOS, con prove pratiche svolte in laboratorio. Del valore probatorio delle chat con altri assistenti abbiamo parlato in [Conversazioni di ChatGPT come prova nel processo](https://luca-mercatanti.com/conversazioni-di-chatgpt-come-prova-nel-processo/).

## Perché un assistente AI è una fonte di prova

Un browser registra dove è stato l’utente. Un assistente AI con capacità “agentiche” registra anche **cosa l’utente voleva ottenere** (il prompt, scritto in linguaggio naturale) e **cosa è stato fatto materialmente** (i comandi eseguiti, i file letti o modificati, l’esito di ogni operazione). All’interno delle AI, troviamo inoltre anche, spesso, il processo che ha portato l’utente a compiere determinazione azioni, permettendo così di ricostruire i passaggi logici della persona. Per questo l’analisi degli assistenti AI rientra ormai nelle [perizie informatiche forensi](https://luca-mercatanti.com/perizie-informatica-forense/) su computer e smartphone.

## Dove cercare: la mappa dei percorsi

[![Mappa dei percorsi in cui Claude Desktop e Claude Code salvano i dati su Windows, macOS e Linux](https://luca-mercatanti.com/wp-content/uploads/2026/12/fig0-mappa-percorsi.png)](https://luca-mercatanti.com/wp-content/uploads/2026/12/fig0-mappa-percorsi.png)

Figura 1 – I principali percorsi da acquisire, alla data di scrittura del presente articolo.

Gli artefatti si dividono in due famiglie molto diverse tra loro:

* **Claude Desktop** è un’applicazione Electron: in pratica un browser Chromium dedicato. I dati sono quindi nei classici contenitori di Chromium (Local Storage e IndexedDB in formato LevelDB, Session Storage, Cache) più i log dell’applicazione e il file di configurazione dei server MCP.
* **Claude Code** salva in chiaro, in file di testo JSON e JSONL dentro la cartella `~/.claude/` della home dell’utente.

## Claude Desktop per Windows

La versione distribuita come pacchetto MSIX scrive i dati in un percorso virtualizzato, non nel classico `%APPDATA%\Claude`:

```
C:\Users\<utente>\AppData\Local\Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude\
```

È un dettaglio importante: sullo stesso sistema possono esistere **due** file `claude_desktop_config.json`, uno in `%APPDATA%\Claude\` e uno nel percorso virtualizzato, e solo il secondo è quello effettivamente letto dall’applicazione.

Dentro la cartella si trovano:

* **Local Storage** (LevelDB): contiene la cache dell’interfaccia (chiave della libreria *react-query*). Secondo l’analisi di Attoe vi si trovano i dati dell’account (UUID, email, nome) e, per le conversazioni aperte, i metadati (`uuid`, nome, riepilogo, modello, `created_at`, `updated_at`) e l’array `chat_messages` con mittente, contenuto, allegati e `parent_message_uuid`.
* **IndexedDB** (`https_claude.ai_0.indexeddb.leveldb`): nell’archivio `keyval-store` si trovano le **bozze** dei messaggi (`chat-draft:<UUID>`) con testo e marca temporale. Sono testi che l’utente ha scritto ma **non necessariamente inviato**.
* **Cache** e **Session Storage**: possibili frammenti residui delle pagine e delle risposte.
* **claude\_desktop\_config.json**: l’elenco dei server MCP configurati, cioè gli strumenti esterni a cui Claude poteva accedere (file system, database, servizi online), con i relativi comandi di avvio.
* **Log** (`main.log`, `mcp.log`, `mcp-server-<nome>.log`): avvii dell’applicazione, connessioni e chiamate ai server MCP, errori. Sono utili per la cronologia anche quando il contenuto delle conversazioni non c’è.

Un elemento interessante evidenziato da Attoe:...