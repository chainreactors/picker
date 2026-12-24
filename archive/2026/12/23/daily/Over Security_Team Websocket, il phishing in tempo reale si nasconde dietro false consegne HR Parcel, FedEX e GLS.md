---
title: Team Websocket, il phishing in tempo reale si nasconde dietro false consegne HR Parcel, FedEX e GLS
url: https://www.d3lab.net/team-websocket-il-phishing-in-tempo-reale-si-nasconde-dietro-false-consegne-hr-parcel-fedex-e-gls/
source: Over Security
date: 2026-12-23
fetch_date: 2026-12-24T08:05:08.504962
---

# Team Websocket, il phishing in tempo reale si nasconde dietro false consegne HR Parcel, FedEX e GLS

Search
Search

[![D3Lab](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2019/04/D3Lab_Logo_Enfold-300x102.png?fit=300%2C102&ssl=1 "D3Lab_Logo_Enfold-300×102")](https://www.d3lab.net/ "D3Lab_Logo_Enfold-300×102")

* [Home](https://www.d3lab.net/)
* [Services](/#services)
* [Philosophy](/#philosophy)
* [Contact](/#contact)
* [Blog](https://www.d3lab.net/blog/)
* [Fare clic per aprire il campo di ricerca
  Fare clic per aprire il campo di ricerca

  Cerca](https://www.d3lab.net/?s= "Fare clic per aprire il campo di ricerca")
* **Menu**
  Menu

* [Collegamento a X](https://twitter.com/D3LabIT "Collegamento a X")
* [Collegamento a LinkedIn](https://www.linkedin.com/company/d3labsrl/ "Collegamento a LinkedIn")
* [Collegamento a Rss questo sito](https://www.d3lab.net/feed/ "Collegamento a Rss  questo sito")
* [Collegamento a Mail](/#contact "Collegamento a Mail")

# Team Websocket, il phishing in tempo reale si nasconde dietro false consegne HR Parcel, FedEX e GLS

[Phishing](https://www.d3lab.net/category/phishing/)

[![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-22-alle-15.29.38.png?resize=1210%2C423&ssl=1)](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-22-alle-15.29.38.png?fit=1030%2C484&ssl=1 "Team Websocket, il phishing in tempo reale si nasconde dietro false consegne HR Parcel, FedEX e GLS")

Negli ultimi giorni, il team antifrode di D3Lab ha individuato diverse campagne di phishing che sfruttano l’identità grafica di **HR Parcel, FedEx e GLS**, tre importanti realtà del settore delle spedizioni e della logistica. Con l’avvicinarsi delle festività natalizie, i criminali informatici approfittano del crescente numero di acquisti online e del conseguente aumento delle spedizioni per rendere maggiormente credibili i propri tentativi di frode.

![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-22-alle-15.29.38.png?resize=1030%2C484&ssl=1)

Nonostante le differenze grafiche che caratterizzano i singoli portali fraudolenti, le nostre attività di analisi hanno evidenziato diverse analogie nelle modalità di acquisizione delle informazioni personali delle vittime.

Particolarmente interessante risulta l’utilizzo del protocollo ***WebSocket Secure (WSS)***, individuato durante l’analisi dei kit di phishing, che consente di instaurare un canale di comunicazione bidirezionale (full-duplex) e persistente tra il browser della vittima e l’infrastruttura criminale.

Proprio per questa caratteristica abbiamo scelto di identificare il gruppo criminale in questione con l’appellativo ***Team WebSocket***.

### *Le campagne di phishing*

A partire dal 18 dicembre abbiamo rilevato una massiccia campagna di phishing ai danni di HR Parcel S.r.l., corriere privato italiano del gruppo SailPost, seguita nei giorni successivi da ulteriori campagne che hanno interessato FedEx e GLS.

***Di seguito riportiamo alcuni dei domini rilevati durante le nostre attività di monitoraggio:***

*hr-parcel[.]us[.]cc*

*fedex[.]us[.]cc*

*ddrrcait[.]us[.]c*om

Una volta raggiunti i siti di phishing, la potenziale vittima viene informata dell’impossibilità di effettuare la consegna di una spedizione a causa di un indirizzo incompleto o errato, secondo una modalità ormai ampiamente conosciuta per questa tipologia di frode.

Per rendere maggiormente credibile la comunicazione, i criminali informatici riportano codici di spedizione, date entro le quali aggiornare le informazioni relative alla consegna e, nel caso di FedEx e GLS, una vera e propria cronologia del tracciamento del pacco, comprensiva dei presunti passaggi presso i centri logistici dei corrieri.

![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-18-alle-12.31.08-1.png?resize=1030%2C779&ssl=1)

![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/20261221_165843.jpg?resize=1030%2C926&ssl=1)

![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-22-alle-14.38.16.png?resize=1030%2C779&ssl=1)

Attraverso gli appositi pulsanti presenti, l’utente viene invitato ad aggiornare i dati relativi alla propria spedizione, comunicando dati sensibili quali nome e cognome, indirizzo di residenza, recapito telefonico e in alcuni casi anche l’indirizzo di posta elettronica.

Nel caso GLS i criminali informatici “offrono” la possibilità inoltre di selezionare una nuova data di consegna con relativa fascia oraria rendendo ancora più verosimile la procedura.

![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-18-alle-12.31.24-1.png?resize=1030%2C779&ssl=1)

![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/20261221_165910.jpg?resize=1030%2C940&ssl=1)

![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-22-alle-14.04.06.png?resize=1030%2C779&ssl=1)

Terminata questa prima fase, nei casi di HR Parcel e FedEx viene richiesto il pagamento di un piccolo contributo, rispettivamente di **1,29 euro e 0,79 euro**, per programmare un nuovo tentativo di consegna.

Questo passaggio consente ai criminali di richiedere i dati completi delle carte di credito o di debito delle vittime, comprensivi del nome del titolare, numero della carta (PAN), data di scadenza e codice di sicurezza CVV/CVC.

![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-18-alle-12.32.38-1-1.png?resize=1030%2C779&ssl=1)
![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/20261221_170010.jpg?resize=1030%2C699&ssl=1)
![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-22-alle-14.43.15-1.png?resize=1030%2C779&ssl=1)

### *Un trattamento particolare per alcuni istituti bancari*

Un elemento che ha attirato la nostra attenzione durante l’analisi della campagna ai danni di HR Parcel è la presenza, all’interno della pagina di pagamento, di una presunta convenzione con alcuni istituti bancari.

I criminali informatici propongono infatti l’azzeramento delle spese di riconsegna per i possessori di carte di pagamento emesse da specifici istituti bancari, lasciando ipotizzare un particolare interesse da parte del Threat Actor nei loro confronti.

Ipotesi che viene rafforzata a seguito dell’inserimento dei dati di una carta di pagamento, il sito fraudolento ha restituito un messaggio di errore, invitando esplicitamente l’utente a utilizzare una carta appartenente a uno degli istituti suggeriti o a un’altra banca.

![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-18-alle-12.33.54-1.png?resize=1030%2C779&ssl=1)

Attraverso questo espediente, i criminali informatici potrebbero acquisire i dati di più carte di pagamento appartenenti alla medesima vittima, orientandone contemporaneamente la scelta verso gli istituti di maggiore interesse.

### *Team WebSocket e le modalità di comunicazione dell’infrastruttura criminale*

L’aspetto di maggiore interesse emerso durante le nostre attività di analisi riguarda le modalità di comunicazione tra il browser della vittima e l’infrastruttura utilizzata dai criminali informatici.

Nei tradizionali kit di phishing, le informazioni inserite all’interno dei moduli vengono frequentemente trasmesse mediante richieste HTTP di tipo POST, indirizzate a componenti lato server incaricati di elaborare e memorizzare i dati ricevuti.

Durante il monitoraggio del traffico di rete generato dai falsi portali di HR Parcel e GLS, abbiamo osservato l’instaurazione di una connessione **WebSocket Secure (WSS)** caratterizzato da una struttura praticamente identica.

![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-18-alle-12.25.54.png?resize=1030%2C147&ssl=1)

![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-22-alle-14.34.32.png?resize=1030%2C201&ssl=1)

L’analisi della richiesta ha evidenziato i seguenti elementi tecnici.

| Parametro | HR Parcel | GLS |
| --- | --- | --- |
| Protocollo...