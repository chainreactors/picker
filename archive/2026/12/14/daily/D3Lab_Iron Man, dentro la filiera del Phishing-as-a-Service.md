---
title: Iron Man, dentro la filiera del Phishing-as-a-Service
url: https://www.d3lab.net/iron-man-dentro-la-filiera-del-phishing-as-a-service/
source: D3Lab
date: 2026-12-14
fetch_date: 2026-12-15T21:04:44.872087
---

# Iron Man, dentro la filiera del Phishing-as-a-Service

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

# Iron Man, dentro la filiera del Phishing-as-a-Service

[Phishing](https://www.d3lab.net/category/phishing/)

[![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-14-alle-12.26.00.png?resize=261%2C259&ssl=1)](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-14-alle-12.26.00.png?fit=261%2C259&ssl=1 "Screenshot 2026-12-14 alle 12.26.00")

Una multa da pagare e un indennizzo di 15 euro da riscuotere. Che cosa hanno in comune questi due SMS? Analizzando le segnalazioni ricevute nel 2026, il team antifrode di D3Lab ha ricondotto le pagine fraudolente a uno stesso kit di phishing, **Iron Man**.

Uno degli obiettivi di queste campagne è **rubare i dati delle carte di credito e di debito**. Per convincere la vittima a inserirli, i criminali riproducono la grafica di servizi che milioni di italiani usano ogni giorno.

Nel primo SMS il mittente visualizzato è «Comume». Il messaggio invita a verificare subito una presunta violazione del codice della strada.

![SMS con mittente «Comume» che segnala una presunta violazione stradale](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/sms-comune.png?resize=1030%2C784&ssl=1)

Il link porta a una pagina che imita SEND, il Servizio Notifiche Digitali. Per consultare il presunto verbale viene chiesto il numero di targa del veicolo.

![Falsa pagina SEND che chiede la targa del veicolo](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/pagina-send.png?resize=1030%2C773&ssl=1)

Nel secondo SMS il mittente visualizzato è «Trenitalia». Il messaggio promette un indennizzo per un viaggio in ritardo. A una prima occhiata il nome del sito ricorda quello di Trenitalia, ma alcune lettere sono fuori posto.

![Falso SMS di Trenitalia che promette un indennizzo per un ritardo](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/sms-trenitalia.png?resize=825%2C666&ssl=1)

Seguendo il percorso del link abbiamo ricostruito il passaggio a un secondo sito. Qui compare per la prima volta la cifra promessa, **15 euro**, insieme al numero di un treno e a un presunto ritardo di 45 minuti.

![Pagina fraudolenta che propone un indennizzo di 15 euro per 45 minuti di ritardo](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/pagina-trenitalia.png?resize=1030%2C773&ssl=1)

## Perché chiedono i dati della carta?

In un caso la vittima pensa di pagare una sanzione, nell’altro di ricevere denaro. In entrambi i casi il pretesto rende credibile la richiesta di inserire dati personali. Nei percorsi di phishing analizzati da D3Lab, dopo le prime domande il sito può chiedere il numero della carta, la data di scadenza e il codice di sicurezza.

Con questi dati i criminali possono tentare acquisti a spese della vittima. Se la banca chiede una conferma, il sito può invitare la persona a digitare un codice ricevuto via SMS o ad approvare un’operazione nell’app. Chi crede di confermare un rimborso rischia così di autorizzare un pagamento.

Abbiamo osservato anche falsi rimborsi IRPEF, avvisi di debiti verso l’INPS e richieste di sostituzione della tessera sanitaria. Altre pagine imitavano banche, assicurazione, finanziarie, operatori della logistica e servizi di parcheggio.

## Come abbiamo collegato i casi italiani a Iron Man

Durante le verifiche sui domini usati per le frodi, gli analisti di D3Lab hanno notato una sottodirectory ricorrente.
Su alcuni siti rimandava alla schermata di accesso del pannello di controllo, chiamato anche **Command and Control (C2)**. Da qui chi gestisce la frode può seguire le visite alle pagine e vedere quali dati sono già stati inseriti. Il logo e la scritta **Iron Man System** ci hanno dato il primo indizio sul software utilizzato.

![Accesso al pannello Iron Man System sul dominio del falso indennizzo](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/pannello-iron-man-trenitalia.png?resize=1030%2C773&ssl=1)

Un dettaglio riguarda chi si ferma prima di premere «Invia». Nel codice di una falsa pagina INPS abbiamo verificato che il sito poteva trasmettere al server alcuni dati **già durante la compilazione**. Chi ha digitato i dati della carta su una pagina sospetta dovrebbe quindi contattare subito la banca, anche se ha chiuso la pagina prima della conferma.

## Dietro le pagine di phishing

### Come viene venduto il kit

Chi mette a disposizione il software e chi invia gli SMS possono essere persone diverse. Per capire come collaborano, il team di Threat Intelligence di D3Lab ha esaminato i messaggi in cinese, gli annunci e i video pubblicati su Telegram. Abbiamo trovato un servizio in abbonamento, il cosiddetto **phishing-as-a-service (PhaaS)**. Chi acquista una licenza può scegliere tra pagine già pronte, chiederne la personalizzazione e ricevere assistenza.

Il 19 novembre 2025 il canale commerciale Telegram Yuanbao (元宝) pubblicizzava la piattaforma SMS a **199U per 30 giorni**. La sigla «U» indica verosimilmente USDT, una valuta digitale legata al dollaro statunitense. Il 15 giugno 2026 lo stesso canale annunciava il passaggio al nome Iron Man e una promozione da **588U per tre mesi più uno in omaggio**, con venti personalizzazioni incluse.

Per ricostruire i ruoli dei partecipanti abbiamo confrontato gli annunci e i rimandi tra i gruppi e i canali Telegram. La sola esportazione del gruppo di assistenza Iron man售後 comprende **6.704 messaggi**, inclusi gli inoltri e le inserzioni ripetute.

| Chat | Attività documentata |
| --- | --- |
| **Iron man售後** · Assistenza post vendita | Domande sul pannello, segnalazioni di problemi con le pagine e offerte di terzi. |
| **Iron man(源码)** · Canale tecnico | Video introduttivi e avvisi di aggiornamento. I materiali coprono installazione, sottoconti, gestione dei domini e controllo degli accessi. |
| **元宝** · Yuanbao | Annunci commerciali, prezzi, promozioni, rinnovi e offerte di personalizzazione. |
| **Iron man供需** · Domanda e offerta | Inserzioni per servizi di invio, domini e server. Il canale pubblica regole su depositi dei commercianti e gestione delle controversie. |
| **Justin SMS出海圈** · Messaggistica | Annunci di un fornitore di invio che include l’Italia fra le destinazioni pubblicizzate. |

Le conversazioni di assistenza mostrano che cosa interessa a chi usa il kit. Il 9 marzo un annuncio descrive una funzione che mette in evidenza i visitatori che hanno già inserito i dati della carta, ma devono ancora fornire il codice di verifica. Il 26 maggio un partecipante segnala che il sito non avvisa la vittima quando la carta viene rifiutata. Nelle chat le persone che cadono nella trappola vengono chiamate 鱼, «pesci».

Il canale Telegram Iron man供需 era una bacheca per chi cercava servizi da usare nelle campagne di phishing. C’erano offerte per inviare SMS, acquistare domini e noleggiare server. Secondo le regole pubblicate, venditore e cliente dovevano concordare l’acquisto in un gruppo Telegram dedicato, dove il cliente confermava anche la conclusione dell’ordine.

Gli annunci indicavano la somma che ciascun fornitore dichiarava di aver lasciato a garanzia. Se venditore e cliente non riuscivano a risolvere una contesta...