---
title: Un nuovo attacco informatico dirotta i bonifici delle banche italiane
url: https://luca-mercatanti.com/estensione-browser-iban/?utm_source=rss&utm_medium=rss&utm_campaign=estensione-browser-iban
source: Luca Mercatanti
date: 2026-12-14
fetch_date: 2026-12-15T21:04:43.955173
---

# Un nuovo attacco informatico dirotta i bonifici delle banche italiane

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

![Estensione del browser che modifica l'IBAN sulla pagina dell'home banking](https://luca-mercatanti.com/wp-content/uploads/2026/12/estensioni-browser-modificano-iban-bonifico-110x110.jpg)

###### [Un nuovo attacco informatico dirotta i bonifici delle banche italiane](https://luca-mercatanti.com/estensione-browser-iban/)

9 minuti per leggere l'articolo

![Windows Recall in un'analisi di informatica forense su un PC Copilot+](https://luca-mercatanti.com/wp-content/uploads/2026/12/windows-recall-informatica-forense-110x110.jpg)

###### [Windows Recall e informatica forense: cosa si può ricostruire](https://luca-mercatanti.com/windows-recall-informatica-forense/)

10 minuti per leggere l'articolo

![Analisi forense Claude](https://luca-mercatanti.com/wp-content/uploads/2026/12/analisi-forense-claude-110x110.jpg)

###### [Analisi forense di Claude su un computer: dove l’AI lascia le sue tracce](https://luca-mercatanti.com/analisi-forense-claude/)

9 minuti per leggere l'articolo

![](https://luca-mercatanti.com/wp-content/uploads/2026/08/tedx-luca-mercatanti-110x110.png)

###### [Salgo sul palco di TEDx Jesolo, il 20 Settembre](https://luca-mercatanti.com/salgo-sul-palco-di-tedx-jesolo-il-20-settembre/)

2 minuti per leggere l'articolo

![Estensione del browser che modifica l'IBAN sulla pagina dell'home banking](https://luca-mercatanti.com/wp-content/uploads/2026/12/estensioni-browser-modificano-iban-bonifico.jpg)

* [Truffe online](https://luca-mercatanti.com/category/truffe-online/)

# Un nuovo attacco informatico dirotta i bonifici delle banche italiane

14 Dicembre 2026

9 minuti per leggere l'articolo

Una persona apre il sito ufficiale della propria banca, digitando l’indirizzo corretto. Il lucchetto del browser è al suo posto, il certificato è valido, la pagina è quella vera. Compila un bonifico verso un fornitore, controlla l’IBAN, conferma con il codice ricevuto sul telefono. Sullo schermo il bonifico risulta eseguito con i dati inseriti. In realtà il denaro è partito verso un altro conto.

È lo schema descritto a dicembre 2026 dai ricercatori di [Cleafy](https://www.cleafy.com/cleafy-labs/walletlink-a-malicious-browser-extension-adapted-for-fraud-operations), azienda antifrode con sede a Milano, e ripreso da [The Hacker News](https://thehackernews.com/2026/12/hackers-use-malicious-chrome-extension.html): un’**estensione del browser** che, durante un bonifico disposto dalla vittima, sostituisce **IBAN** del beneficiario e talvolta importo, e poi modifica le schermate successive perché il cliente continui a vedere i dati originali. In questo articolo analizzeremo come funziona l’attacco, come arriva sul computer, perché i controlli abituali (indirizzo del sito, lucchetto, codice OTP) non bastano e quali verifiche può fare chiunque sul proprio browser. Le verifiche sono state riprodotte nel nostro laboratorio con un’estensione didattica innocua.

## Che cos’è un’estensione del browser e cosa può fare

Un’estensione è un piccolo programma che si installa dentro il browser (Chrome, Edge e gli altri browser basati su Chromium) per aggiungere funzioni: bloccare la pubblicità, tradurre le pagine, gestire le password. Per fare il proprio lavoro molte estensioni devono poter leggere e modificare le pagine visitate. La documentazione ufficiale di Google spiega che i [content script](https://developer.chrome.com/docs/extensions/develop/concepts/content-scripts), cioè la parte di codice che l’estensione inserisce nelle pagine, possono leggere il contenuto delle pagine visitate e apportare modifiche.

Quando un’estensione chiede l’accesso a tutti i siti, Chrome mostra l’avviso [“Leggere e modificare tutti i dati sui siti web che visiti”](https://developer.chrome.com/docs/extensions/mv2/permission-warnings). Il sito della banca è uno di quei siti. La connessione cifrata (HTTPS) protegge i dati mentre viaggiano tra il computer e la banca, ma non protegge ciò che accade dentro il browser prima della cifratura e dopo la decifratura: lì l’estensione vede e può cambiare tutto.

Questo tipo di attacco si chiama **man-in-the-browser** (“uomo nel browser”): l’aggressore non si mette tra il computer e la banca, ma dentro il programma che la vittima usa per parlare con la banca.

## Il caso WalletLink: cosa hanno scoperto i ricercatori

Il report di Cleafy, pubblicato il 10 dicembre 2026 da Gianluca Scotti e Christian De Blasio, chiama il kit **WalletLink**. Al momento della pubblicazione i ricercatori avevano individuato moduli per 14 applicazioni bancarie, in Italia e in Germania, rivolte sia a clienti privati sia ad aziende. Il report non indica i nomi delle banche né il numero delle vittime.

Secondo [Cleafy](https://www.cleafy.com/cleafy-labs/walletlink-a-malicious-browser-extension-adapted-for-fraud-operations) l’estensione svolge tre attività principali:

* **Manipolazione dei bonifici.** Durante un pagamento avviato dalla vittima il kit cambia il beneficiario e, in alcuni casi, l’importo, indirizzando i fondi su conti controllati dai criminali o da “money mule”, cioè prestanome che ricevono il denaro e lo trasferiscono altrove.
* **Occultamento.** Moduli che i ricercatori chiamano “Silent ATS” (dall’inglese *Automatic Transfer System*, sistema di trasferimento automatico) riscrivono le schermate successive, in modo che la vittima veda i dati che aveva inserito. Un’altra famiglia di moduli blocca il download delle ricevute in PDF, che mostrerebbero il beneficiario reale.
* **Aggiramento dell’autenticazione.** Alcuni moduli mostrano finte schermate di attesa o di verifica per farsi consegnare codici OTP (i codici monouso inviati per confermare le operazioni) o approvazioni push. Altri aprono un canale in tempo reale con cui un operatore umano guida la sessione.

Ogni modulo è costruito per il sito di una specifica banca. Il report descrive inoltre la possibilità di rubare cookie di sessione (i dati che mantengono l’utente collegato a un sito) e di eseguire comandi sul computer.

![Schema in quattro passaggi della frode con estensione del browser che cambia l'IBAN del bonifico](https://luca-mercatanti.com/wp-content/uploads/2026/12/schema-frode-estensione-browser-iban-1024x538.jpg)

Figura 1 – Le fasi dell’attacco secondo i report di Cleafy e D3Lab. Nel riquadro in basso nomi e IBAN sono fittizi (campione didattico).

## Come arriva l’est...