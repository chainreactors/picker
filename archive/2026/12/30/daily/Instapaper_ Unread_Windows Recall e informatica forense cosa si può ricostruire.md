---
title: Windows Recall e informatica forense cosa si può ricostruire
url: https://luca-mercatanti.com/windows-recall-informatica-forense/
source: Instapaper: Unread
date: 2026-12-30
fetch_date: 2026-12-31T08:50:16.882986
---

# Windows Recall e informatica forense cosa si può ricostruire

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

![Crittografia post-quantistica e WhatsApp: una spia aspetta tra gli smartphone sotto chiave mentre si costruisce un computer quantistico](https://luca-mercatanti.com/wp-content/uploads/2026/12/crittografia-post-quantistica-whatsapp-copertina-110x110.jpg)

###### [WhatsApp passa alla crittografia post-quantistica: le chat di oggi potranno essere lette domani?](https://luca-mercatanti.com/whatsapp-crittografia-post-quantistica/)

7 minuti per leggere l'articolo

![Dati Account Apple e iPhone: un tecnico osserva con la lente una clessidra che contiene icone di messaggi, foto e posizioni](https://luca-mercatanti.com/wp-content/uploads/2026/12/dati-account-apple-iphone-copertina-110x110.jpeg)

###### [Cosa sa Apple di te e del tuo iPhone: quali dati conserva e per quanto tempo](https://luca-mercatanti.com/dati-account-apple/)

11 minuti per leggere l'articolo

![](https://luca-mercatanti.com/wp-content/uploads/2026/12/luci-di-natale-smart-hacker-copertina-110x110.jpeg)

###### [Hai le luci di Natale smart? Ecco come gli hacker possono entrare in casa tua](https://luca-mercatanti.com/luci-natale-smart-govee/)

6 minuti per leggere l'articolo

![Estensione del browser che modifica l'IBAN sulla pagina dell'home banking](https://luca-mercatanti.com/wp-content/uploads/2026/12/estensioni-browser-modificano-iban-bonifico-110x110.jpg)

###### [Un nuovo attacco informatico dirotta i bonifici delle banche italiane](https://luca-mercatanti.com/estensione-browser-iban/)

9 minuti per leggere l'articolo

![Windows Recall in un'analisi di informatica forense su un PC Copilot+](https://luca-mercatanti.com/wp-content/uploads/2026/12/windows-recall-informatica-forense.jpg)

* [Informatica forense](https://luca-mercatanti.com/category/informatica-forense/)
* [Intelligenza artificiale](https://luca-mercatanti.com/category/intelligenza-artificiale/)

# Windows Recall e informatica forense: cosa si può ricostruire

Dove Windows Recall salva snapshot e database, cosa si può ricostruire in una perizia e perché servono BitLocker sbloccato e Windows Hello.

12 Dicembre 2026

10 minuti per leggere l'articolo

Windows Recall è la funzione dei PC Copilot+ che salva a intervalli regolari un’immagine dello schermo, ne estrae il testo e permette di ritrovare in seguito qualunque cosa l’utente abbia visto sul computer. Per chi si occupa di **informatica forense**, Windows Recall è una fonte di prova potenzialmente molto ricca: una cronologia visiva di programmi, documenti, siti web e messaggi, con data e ora. Allo stesso tempo è una delle fonti più difficili da acquisire, perché Microsoft l’ha protetta con **due livelli di cifratura** distinti.

In questo articolo analizzeremo come funziona Recall, dove salva i dati, cosa permette di ricostruire e quali condizioni devono verificarsi perché quei dati siano leggibili in una perizia. Ci rivolgiamo ad avvocati, consulenti e tecnici, ma anche ai privati che vogliono capire cosa registra il proprio computer.

## Che cos’è Windows Recall

Recall è disponibile solo sui cosiddetti **PC Copilot+**, cioè computer dotati di una NPU (Neural Processing Unit, un processore dedicato ai calcoli di intelligenza artificiale) da almeno 40 TOPS, con almeno 16 GB di RAM e 256 GB di spazio su disco. Per attivarlo servono almeno 50 GB liberi e il salvataggio si sospende automaticamente quando lo spazio libero scende sotto i 25 GB ([Microsoft Learn, Manage Recall](https://learn.microsoft.com/windows/client-management/manage-recall)).

La funzione è stata presentata nel maggio 2024, ritirata e riprogettata dopo le critiche sulla sicurezza, e distribuita a tutti i PC Copilot+ con l’aggiornamento di aprile 2025 ([Windows Experience Blog, 25 aprile 2025](https://blogs.windows.com/windowsexperience/2025/04/25/copilot-pcs-are-the-most-performant-windows-pcs-ever-built-now-with-more-ai-features-that-empower-you-every-day/)).

Il funzionamento, secondo la [documentazione di supporto Microsoft](https://support.microsoft.com/windows/privacy-and-control-over-your-recall-experience-d404f672-7647-41e5-886c-a3c59680af15), è il seguente:

* Windows salva periodicamente un’immagine dello schermo (**snapshot**). Non registra audio né video continuo.
* Dal contenuto degli snapshot viene estratto il testo tramite **OCR** (Optical Character Recognition, il riconoscimento automatico dei caratteri in un’immagine) e viene costruito un indice per la ricerca.
* Tutto resta sul computer: snapshot e dati associati non vengono inviati a Microsoft né condivisi tra utenti diversi dello stesso PC.
* La funzione è **opt-in**: gli snapshot vengono salvati solo se l’utente sceglie di attivarla. Sui dispositivi aziendali gestiti Recall è disattivato e rimosso per impostazione predefinita.

Il primo dato forense è quindi questo: Recall non è presente su qualunque computer con Windows 11. Va verificato che il reperto sia un PC Copilot+ e che l’utente abbia attivato la funzione prima dei fatti di interesse. Per questo tipo di verifiche, nelle nostre [perizie di informatica forense](https://luca-mercatanti.com/perizie-informatica-forense/) partiamo sempre dall’identificazione dell’hardware e della versione del sistema operativo.

## Dove Windows Recall salva i dati

I dati di Recall si trovano nel profilo dell’utente, in una cartella identificata da un GUID (un identificativo univoco generato dal sistema). La struttura è stata documentata in dettaglio da [CyberCX](https://cybercx.com.au/blog/forensic-applications-of-microsoft-recall) nel giugno 2024 e da [Kaspersky Securelist](https://securelist.com/forensic-artifacts-in-windows-11/117680/) nell’ottobre 2025:

```
%LOCALAPPDATA%\CoreAIPlatform.00\UKP\{GUID}\
├── ukg.db  (con i file ukg.db-wal e ukg.db-shm)
├── ImageStore\
├── SemanticTextStore.sidb
└── SemanticImageStore.sidb
```

![Struttura della cartella CoreAIPlatform.00 di Windows Recall con ukg.db, ImageStore e indici semantici](https://luca-mercatanti.com/wp-content/uploads/2026/12/windows-recall-percorsi-dati.png)

Figura 1 – La cartella di Recall nel profilo utente e le chiavi di registro che ne regolano il funzionamento.

* **ukg.db** è un database SQLite (il formato di database su file usato da moltissime applicazioni) con una ventina di tabelle. Contiene gli eventi delle finestre, i programmi, il testo estratto e gli indirizzi web. I file -wal e -shm sono i file...