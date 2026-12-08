---
title: Falso avviso dell’Agenzia delle Entrate: un allegato ZIP distribuisce ValleyRAT
url: https://www.d3lab.net/falso-avviso-dellagenzia-delle-entrate-un-allegato-zip-distribuisce-valleyrat/
source: Over Security
date: 2026-12-07
fetch_date: 2026-12-08T12:32:11.086872
---

# Falso avviso dell’Agenzia delle Entrate: un allegato ZIP distribuisce ValleyRAT

[![D3Lab](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2019/04/D3Lab_Logo_Enfold-300x102.png?fit=300%2C102&ssl=1 "D3Lab_Logo_Enfold-300×102")](https://www.d3lab.net/ "D3Lab_Logo_Enfold-300×102")

* [Home](https://www.d3lab.net/)
* [Services](/#services)
* [Philosophy](/#philosophy)
* [Contact](/#contact)
* [Blog](https://www.d3lab.net/blog/)
* [Fare clic per aprire il campo di ricerca
  Fare clic per aprire il campo di ricerca

  Cerca](?s= "Fare clic per aprire il campo di ricerca")
* **Menu**
  Menu

* [Collegamento a X](https://twitter.com/D3LabIT "Collegamento a X")
* [Collegamento a LinkedIn](https://www.linkedin.com/company/d3labsrl/ "Collegamento a LinkedIn")
* [Collegamento a Rss questo sito](https://www.d3lab.net/feed/ "Collegamento a Rss  questo sito")
* [Collegamento a Mail](/#contact "Collegamento a Mail")

# Falso avviso dell’Agenzia delle Entrate: un allegato ZIP distribuisce ValleyRAT

[Malware](https://www.d3lab.net/category/malware/)

[![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-07-alle-16.44.06.png?resize=1123%2C423&ssl=1)](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-07-alle-16.44.06.png?fit=1030%2C621&ssl=1 "Screenshot 2026-12-07 alle 16.44.06")

Nella giornata odierna il CTI Team D3Lab ha individuato e analizzato un’email malspam realizzata per impersonare l’**Agenzia delle Entrate**. Il messaggio annuncia una verifica fiscale per presunte discrepanze nella dichiarazione dei redditi e invita il destinatario ad aprire l’allegato per conoscerne i motivi. Dietro la presunta documentazione si nasconde **ValleyRAT**, un malware per Windows progettato per comunicare con un server remoto ed eseguire codice sul computer della vittima.

![Email Fraudolenta](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-07-alle-16.44.06.png?resize=1030%2C621&ssl=1)

All’interno dello ZIP si trova un’immagine disco denominata *Documento di sanzione tributaria.img* la quale racchiude un file eseguibile con lo stesso nome della presunta pratica fiscale. Se avviato, il programma carica la libreria *LibFormat.dll* dalla stessa cartella, dando avvio alla catena di compromissione. Nella DLL erano già incorporati il client ValleyRAT, un modulo di servizio e un driver.

## Il Command and Control

Il server C2 predefinito è 107.167.34[.]226 che comunica attraverso la porta 31752. L’indirizzo è nascosto in una stringa Base64 come visibile nell’immagine seguente.

![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-07-alle-16.22.42.png?resize=854%2C251&ssl=1)

## Caratteristiche del RAT

ValleyRAT è un Remote Access Trojan che può ricevere comandi a distanza e caricare moduli aggiuntivi. Sono state documentate funzioni per acquisire immagini dello schermo, registrare i tasti premuti, leggere il contenuto degli appunti e gestire i file sul computer della vittima. Dal C2 possono essere inviati nuovi programmi e istruzioni da eseguire. Le capacità disponibili dipendono dalla variante e dai moduli caricati.

## Raccomandazioni

In caso di ricezione di una comunicazione analoga, si raccomanda di verificarne l’autenticità attraverso i canali ufficiali dell’Agenzia delle Entrate prima di aprire gli allegati.

## Indicatori di Compromissione

```
Documento_di_sanzione_tributaria.zip
SHA-256: c155a257f9e3d1628d4ae578d9e5294674bea4d13e5be1495c45c4a57b096717

Documento_di_sanzione_tributaria.img
SHA-256: aaf3b255f586c7c7a6a14386c18550a78da3bcb577582265436a2b2870fc987b

Documento_di_sanzione_tributaria.exe
SHA-256: 0cb8e3a5642251150689861661ed4f21ccb669e0dcc27198dfe5173517f1e63e

LibFormat.dll
SHA-256: 291b4c87c209ebc22a91bbbfffd4de50057316c5e65e8ee2484d9309cea20f15

Server di comando e controllo (C2)
107.167.34[.]226:31752
```

7 Dicembre 2026/da [D3Lab](https://www.d3lab.net/author/margherita-p/)

##### Condividi questo articolo

* [Condividi su Facebook](https://www.facebook.com/sharer.php?u=https://www.d3lab.net/falso-avviso-dellagenzia-delle-entrate-un-allegato-zip-distribuisce-valleyrat/&t=Falso%20avviso%20dell%E2%80%99Agenzia%20delle%20Entrate%3A%20un%20allegato%20ZIP%20distribuisce%20ValleyRAT)
* [Condividi su X](https://twitter.com/share?text=Falso%20avviso%20dell%E2%80%99Agenzia%20delle%20Entrate%3A%20un%20allegato%20ZIP%20distribuisce%20ValleyRAT&url=https://wp.me/p7upL6-1JC)
* [Condividi su WhatsApp](https://api.whatsapp.com/send?text=https://www.d3lab.net/falso-avviso-dellagenzia-delle-entrate-un-allegato-zip-distribuisce-valleyrat/)
* [Condividi su Pinterest](https://pinterest.com/pin/create/button/?url=https%3A%2F%2Fwww.d3lab.net%2Ffalso-avviso-dellagenzia-delle-entrate-un-allegato-zip-distribuisce-valleyrat%2F&description=Falso%20avviso%20dell%E2%80%99Agenzia%20delle%20Entrate%3A%20un%20allegato%20ZIP%20distribuisce%20ValleyRAT&media=https%3A%2F%2Fi0.wp.com%2Fwww.d3lab.net%2Fwp-content%2Fuploads%2F2026%2F12%2FScreenshot-2026-12-07-alle-16.44.06.png%3Ffit%3D705%252C425%26ssl%3D1)
* [Condividi su LinkedIn](https://linkedin.com/shareArticle?mini=true&title=Falso%20avviso%20dell%E2%80%99Agenzia%20delle%20Entrate%3A%20un%20allegato%20ZIP%20distribuisce%20ValleyRAT&url=https://www.d3lab.net/falso-avviso-dellagenzia-delle-entrate-un-allegato-zip-distribuisce-valleyrat/)
* [Condividi su Tumblr](https://www.tumblr.com/share/link?url=https%3A%2F%2Fwww.d3lab.net%2Ffalso-avviso-dellagenzia-delle-entrate-un-allegato-zip-distribuisce-valleyrat%2F&name=Falso%20avviso%20dell%E2%80%99Agenzia%20delle%20Entrate%3A%20un%20allegato%20ZIP%20distribuisce%20ValleyRAT&description=Nella%20giornata%20odierna%20il%20CTI%20Team%20D3Lab%20ha%20individuato%20e%20analizzato%20un%E2%80%99email%20malspam%20realizzata%20per%20impersonare%20l%E2%80%99Agenzia%20delle%20Entrate.%20Il%20messaggio%20annuncia%20una%20verifica%20fiscale%20per%20presunte%20discrepanze%20nella%20dichiarazione%20dei%20redditi%20e%20invita%20il%20destinatario%20ad%20aprire%20l%E2%80%99allegato%20per%20conoscerne%20i%20motivi.%20Dietro%20la%20presunta%20documentazione%20si%20nasconde%20ValleyRAT%2C%20un%20malware%20per%20Windows%20progettato%20per%20comunicare%20con%20un%20server%20remoto%20ed%20eseguire%20codice%20sul%20computer%20della%20vittima.)
* [Condividi su Vk](https://vk.com/share.php?url=https://www.d3lab.net/falso-avviso-dellagenzia-delle-entrate-un-allegato-zip-distribuisce-valleyrat/)
* [Condividi su Reddit](https://reddit.com/submit?url=https://www.d3lab.net/falso-avviso-dellagenzia-delle-entrate-un-allegato-zip-distribuisce-valleyrat/&title=Falso%20avviso%20dell%E2%80%99Agenzia%20delle%20Entrate%3A%20un%20allegato%20ZIP%20distribuisce%20ValleyRAT)
* [Condividi attraverso Mail](/cdn-cgi/l/email-protection#69561a1c0b030c0a1d542f08051a064c5b59081f1f001a064c5b590d0c05054c2c5b4c51594c5050280e0c071300084c5b590d0c05050c4c5b592c071d1b081d0c4c5a284c5b591c074c5b590805050c0e081d064c5b593320394c5b590d001a1d1b000b1c001a0a0c4c5b593f0805050c103b283d4f4a595a51520b060d1054011d1d191a5346461e1e1e470d5a05080b47070c1d460f08051a0644081f1f001a06440d0c0505080e0c07130008440d0c05050c440c071d1b081d0c441c07440805050c0e081d0644130019440d001a1d1b000b1c001a0a0c441f0805050c101b081d46)

https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-07-alle-16.44.06.png?fit=1123%2C677&ssl=1
677
1123

D3Lab

https://www.d3lab.net/wp-content/uploads/2019/04/D3Lab\_Logo\_Enfold-300x102.png
D3Lab2026-12-07 17:20:492026-12-07 17:20:50Falso avviso dell’Agenzia delle Entrate: un allegato ZIP distribuisce ValleyRAT

* [twitter](https://twitter.com/D3LabIT "Twitter")
* [linkedin](https://www.linkedin.com/company/d3labsrl/ "Instagram")
* [mastodon](https://mastodon.social/%40D3Lab)
* [telegram](https://t.me/D3LabIT)
* [rss](https://www.d3lab.net/feed/)

D3Lab Srl unipersonale – P.IVA IT01865450496 – Italy – Phone: +3905861946434

[Collegamento a: Fake Conad Plus App: A Promise of 10× Loyalty Points Conceals Android Malware
Collegamento a: Fake Conad Plus App: A Promise of 10× Loyalty Points Conceals An...