---
title: Hai le luci di Natale smart? Ecco come gli hacker possono entrare in casa tua
url: https://luca-mercatanti.com/luci-natale-smart-govee/?utm_source=rss&utm_medium=rss&utm_campaign=luci-natale-smart-govee
source: Luca Mercatanti
date: 2026-12-21
fetch_date: 2026-12-22T08:10:12.312925
---

# Hai le luci di Natale smart? Ecco come gli hacker possono entrare in casa tua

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

![](https://luca-mercatanti.com/wp-content/uploads/2026/12/luci-di-natale-smart-hacker-copertina-110x110.jpeg)

###### [Hai le luci di Natale smart? Ecco come gli hacker possono entrare in casa tua](https://luca-mercatanti.com/luci-natale-smart-govee/)

6 minuti per leggere l'articolo

![Estensione del browser che modifica l'IBAN sulla pagina dell'home banking](https://luca-mercatanti.com/wp-content/uploads/2026/12/estensioni-browser-modificano-iban-bonifico-110x110.jpg)

###### [Un nuovo attacco informatico dirotta i bonifici delle banche italiane](https://luca-mercatanti.com/estensione-browser-iban/)

9 minuti per leggere l'articolo

![Windows Recall in un'analisi di informatica forense su un PC Copilot+](https://luca-mercatanti.com/wp-content/uploads/2026/12/windows-recall-informatica-forense-110x110.jpg)

###### [Windows Recall e informatica forense: cosa si può ricostruire](https://luca-mercatanti.com/windows-recall-informatica-forense/)

10 minuti per leggere l'articolo

![Analisi forense Claude](https://luca-mercatanti.com/wp-content/uploads/2026/12/analisi-forense-claude-110x110.jpg)

###### [Analisi forense di Claude su un computer: dove l’AI lascia le sue tracce](https://luca-mercatanti.com/analisi-forense-claude/)

9 minuti per leggere l'articolo

![](https://luca-mercatanti.com/wp-content/uploads/2026/12/luci-di-natale-smart-hacker-copertina.jpeg)

* [Hacking & Cybersecurity](https://luca-mercatanti.com/category/hacking-cybersecurity/)

# Hai le luci di Natale smart? Ecco come gli hacker possono entrare in casa tua

21 Dicembre 2026

6 minuti per leggere l'articolo

Soprattutto in questo periodo di feste, spopolano, come ogni anno, sui Social le pubblicità delle **luci di Natale smart**, le quali vengono collegate senza troppi pensieri alla rete WiFi di casa/ufficio. Questo perchè, per poter essere gestite, i comandi impartiti dall’applicazione passano dal servizio cloud del produttore (ebbene sì, per accendere le lampadine, il vostro comando fa il giro della terra più volte prima di ritornare a casa vostra). Tra i prodotti di questa categoria più pubblicizzati ci sono quelli della marcia “Govee”, tra i leader di mercato in illuminazione smart e domotica.
Il 17 dicembre 2026 un ricercatore indipendente ha reso pubblica una serie di falle nell’app e nel cloud di **Govee**: fino al 5 novembre 2026 chiunque avesse estratto una chiave segreta dal codice dell’app Android poteva entrare in qualsiasi account e comandarne i dispositivi.

La notizia è stata ripresa in Italia da [Security Affairs](https://securityaffairs.com/205905/hacking/christmas-smart-lights-could-have-exposed-14-7-million-govee-users-to-hackers.html). In questo articolo analizzeremo come funzionava la falla principale, cosa poteva fare concretamente un attaccante, cosa Govee ha corretto e cosa resta aperto, e quali controlli conviene fare oggi nell’app se in casa abbiamo dispositivi di questo marchio.

## Cosa è successo

Le falle sono state scoperte da **Sammy Azdoufal**, ricercatore con base a Barcellona, che ha pubblicato tutti i dettagli in un [report su GitHub](https://github.com/xn0tsa/make-yourself-at-home). Secondo il report, lo spunto è arrivato dopo aver acquistato una lampadina Govee ed aver notato una sospetta quantità di dati raccolti dall’app. Il ricercatore ha così analizzato l’app **Govee Home** per Android, versione 7.6.21, e ha verificato il funzionamento delle API (le interfacce con cui l’app dialoga con i server del produttore).
I numeri riportati nel report, riferiti a ottobre 2026, sono questi:

* 14.785.821 account e 14.717.230 indirizzi email registrati sul cloud Govee;
* 37.614.802 dispositivi collegati agli account, appartenenti a 629 modelli diversi: luci, prese, purificatori, umidificatori, stufette, bollitori, timer per l’irrigazione;
* 399.025 account con le coordinate geografiche dell’abitazione salvate nel cloud;
* 37 vulnerabilità, più un problema di sicurezza fisica su un bollitore.

![Tabella dal report del ricercatore sulla falla Govee: 14,7 milioni di account, 37,6 milioni di dispositivi, 399.025 account con coordinate](https://luca-mercatanti.com/wp-content/uploads/2026/12/numeri-falla-govee-report-ricercatore.jpg)

La tabella dei numeri nel report di Sammy Azdoufal su GitHub, con dati di ottobre 2026 (screenshot del 20 dicembre 2026).

Govee ha dichiarato di non aver trovato prove che le vulnerabilità siano state sfruttate prima della correzione né accessi non autorizzati ai dati dei clienti ([9to5Mac](https://9to5mac.com/2026/12/17/accidental-hacker-took-over-govee-devices-could-have-controlled-37m-of-them/)). Le due falle più gravi sono state registrate come **CVE-2026-127225** e **CVE-2026-127226**. Il CVE (Common Vulnerabilities and Exposures) è il codice identificativo pubblico assegnato a ogni vulnerabilità nota, che permette a produttori, tecnici e periti di riferirsi senza ambiguità allo stesso problema.

## Come funzionava la falla principale

### Il token di accesso e la chiave scritta nell’app

Quando inseriamo email e password nell’app, il server non ci chiede le credenziali a ogni comando. Ci consegna un **token**, una sorta di tessera digitale che l’app memorizza all’interno del telefono e mostra (come se fosse un documento d’identità) a ogni richiesta successiva.

Con l’algoritmo usato da Govee, HS256, la firma si calcola con una **chiave segreta** condivisa: chi conosce la chiave può creare token validi. Per questo la chiave deve restare solo sul server. Secondo l’[advisory di VulnCheck](https://www.vulncheck.com/advisories/govee-home-android-app-through-7.6.21-hard-coded-jwt-secret-account-takeover), l’ente che ha assegnato il CVE, l’app Govee Home per Android fino alla versione 7.6.21 conteneva invece al suo interno proprio la chiave usata per firmare i token accettati dal cloud `app2.govee.com`. Secondo [Malwarebytes](https://www.malwarebytes.com/blog/bugs/2026/12/a-not-so-secret-key-exposed-every-govee-smart-device-on-the-planet), la chiave era il nome stesso dell’app: “GoveeHome”.

A questo si aggiungeva un secondo elemento: gli identificativi degli account erano **numeri interi sequenziali**. Conoscendo la chiave, bastava creare un token per l’account 1, uno per l’account 2 e così via, senza conoscere email o password delle vittime. VulnCheck ha classificato la falla come critica, con puntegg...