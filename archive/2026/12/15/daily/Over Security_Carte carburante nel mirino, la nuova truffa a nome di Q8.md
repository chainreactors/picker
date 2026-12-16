---
title: Carte carburante nel mirino, la nuova truffa a nome di Q8
url: https://www.d3lab.net/carte-carburante-nel-mirino-la-nuova-truffa-a-nome-di-q8/
source: Over Security
date: 2026-12-15
fetch_date: 2026-12-16T13:05:34.841255
---

# Carte carburante nel mirino, la nuova truffa a nome di Q8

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

# Carte carburante nel mirino, la nuova truffa a nome di Q8

[Phishing](https://www.d3lab.net/category/phishing/)

[![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-15-alle-09.07.15-1.png?resize=1210%2C423&ssl=1)](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-15-alle-09.07.15-1.png?fit=1030%2C779&ssl=1 "Carte carburante nel mirino, la nuova truffa a nome di Q8")

Nella giornata odierna, il team antifrode di D3Lab ha rilevato una campagna di phishing ai danni degli utenti Cartissima Q8, il servizio offerto da Q8 per la gestione delle carte carburante destinate ad aziende e ai titolari di partiva IVA

![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-15-alle-09.07.15-1.png?resize=1030%2C779&ssl=1)

La campagna fraudolenta, veicolata tramite messaggi di posta elettronica, sfrutta il pretesto di un aggiornamento dei sistemi di fatturazione per indurre le potenziali vittime a verificare i propri dati aziendali.

### La campagna di Phishing

Abbiamo osservato, a partire dalle ore 00:10 di stanotte l’invio di numerosi messaggi di posta elettronica, apparentemente provenienti dal ***Servizio Clienti Q8*** caratterizzati da differenti oggetti, tra cui :

* Carta Carburante Q8: dati da confermare
* Azione richiesta: verifica i dati della tua flotta
* La tua carta carburante richiede un aggiornamento
* Q8 Business – conferma i dati della tua azienda
* Q8 | Aggiornamento anagrafica carta carburante
* CartissimaQ8 – aggiornamento dati aziendali
* Aggiornamento contratto CartissimaQ8

![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-15-alle-08.15.12.png?resize=1030%2C603&ssl=1)

Il messaggio, che riprende graficamente l’identità del Brand, riporta il seguente testo :

`Gentile Cliente,`

`a seguito dell'aggiornamento dei sistemi di fatturazione, ti chiediamo di verificare e confermare i dati della tua azienda nell'area riservata del portale.`

`L'operazione richiede pochi minuti e previene interruzioni nella ricarica delle carte carburante della flotta.`

`Grazie per la collaborazione,
Team CartissimaQ8`

Cliccando sul pulsante ***Vai all’aggiornament******o*** presente nella mail l’utente viene reindirizzato verso la pagina clone attraverso uno shorturl.

Nel corso della campagna abbiamo rilevato 2 distinti shorturl di attacco
`hxxps://t[.]co/QXVjtoYo7n`

`hxxps://t[.]co/lL3pd7mFeM`

Entrambi portano l’utente sulla stessa pagina fraudolenta all’indirizzo `hxxps://up[.]servizio-doc-q8[.]com` creato utilizzando la tecnica del typosquatting

L’utilizzo di uno shorturl consente ai criminali di rendere il più credibile la campagna malevola, nascondendo così l’url di destinazione.

Anche la scelta del nome a dominio appare studiata per rendere credibile la comunicazione, attraverso l’utilizzo del marchio Q8 associato a termini che richiamano un servizio di gestione documentale.

### Il falso portale CartissimaWeb

Una volta raggiunto il sito fraudolento, la potenziale vittima si trova di fronte a una pagina che riproduce l’identità grafica del portale Q8 dedicato alla clientela business.

![](https://i0.wp.com/www.d3lab.net/wp-content/uploads/2026/12/Screenshot-2026-12-15-alle-09.07.15.png?resize=1030%2C779&ssl=1)

La pagina, come si evince dall’immagine, riproduce fedelmente l’identità grafica dell’azienda, mostrando il logo, il menu di navigazione, i riferimenti al servizio CartissimaQ8 e un modulo di autenticazione denominato **«Accedi all’area riservata Aziende»**, attraverso il quale viene richiesto all’utente di inserire il proprio indirizzo e-mail aziendale e la relativa password.

Appare quindi evidente quale sia l’obiettivo dei criminali, ovvero carpire le credenziali di accesso al portale attraverso il quale le aziende gestiscono le proprie carte carburante.

### L’analisi del codice sorgente

I criminali hanno apparentemente clonato la [pagina ufficiale di CartissimaQ8](https://www.q8.it/business/partita-iva-flotte/cartissima), mantenendone la struttura HTML originale e i riferimenti alle librerie JavaScript del sito legittimo, ma disabilitando gran parte dei collegamenti del menu di navigazione.

Di particolare interesse è la presenza nel codice CSS di alcuni **commenti in lingua rumena**, che forniscono un indizio sulla possibile provenienza del kit di phishing.

`/* pagina AZIENDE: ascunde linkurile/voile de Privati */`

`/* sectiunea activa = Per le Aziende (galben) */`

`/* ==== zona centrala panel (stil Q8) ==== */`

### Il crescente interesse dei criminali per le carte carburante

Non è la prima volta che D3Lab rileva campagne di phishing indirizzate agli utilizzatori di carte carburante aziendali.

Già nel dicembre 2024 avevamo documentato una [campagna di phishing ai danni degli utenti Multicard ENI](https://www.d3lab.net/campagna-di-phihsing-ai-danni-degli-utenti-multicard-eni/), anch’essa finalizzata alla sottrazione delle credenziali di accesso al portale di gestione delle flotte aziendali.

Nel caso di CartissimaQ8, la compromissione di un’utenza CartissimaWeb potrebbe consentire ai criminali di sfruttare la funzionalità **PAY** per generare codici di pagamento da utilizzare direttamente o rivendere a terzi, addebitando il costo dei rifornimenti all’azienda vittima.

Invitiamo le aziende a prestare particolare attenzione alle comunicazioni che richiedono l’aggiornamento dei dati contrattuali o anagrafici e ad accedere ai servizi attraverso i portali ufficiali, evitando di utilizzare i collegamenti contenuti nei messaggi ricevuti.

### **Indicatori di compromissione (IoC)**

| Tipologia | Indicatore |
| --- | --- |
| Shorturl   Pagina Clone | `hxxps://t[.]co/QXVjtoYo7n`  `hxxps://t[.]co/lL3pd7mFeM` `hxxps://up[.]servizio-doc-q8[.]com/` |

15 Dicembre 2026/da [Francesco Signorello](https://www.d3lab.net/author/francesco-s/)

##### Condividi questo articolo

* [Condividi su Facebook](https://www.facebook.com/sharer.php?u=https://www.d3lab.net/carte-carburante-nel-mirino-la-nuova-truffa-a-nome-di-q8/&t=Carte%20carburante%20nel%20mirino%2C%20la%20nuova%20truffa%20a%20nome%20di%20Q8)
* [Condividi su X](https://twitter.com/share?text=Carte%20carburante%20nel%20mirino%2C%20la%20nuova%20truffa%20a%20nome%20di%20Q8&url=https://wp.me/p7upL6-1Kw)
* [Condividi su WhatsApp](https://api.whatsapp.com/send?text=https://www.d3lab.net/carte-carburante-nel-mirino-la-nuova-truffa-a-nome-di-q8/)
* [Condividi su Pinterest](https://pinterest.com/pin/create/button/?url=https%3A%2F%2Fwww.d3lab.net%2Fcarte-carburante-nel-mirino-la-nuova-truffa-a-nome-di-q8%2F&description=Carte%20carburante%20nel%20mirino%2C%20la%20nuova%20truffa%20a%20nome%20di%20Q8&media=https%3A%2F%2Fi0.wp.com%2Fwww.d3lab.net%2Fwp-content%2Fuploads%2F2026%2F12%2FScreenshot-2026-12-15-alle-09.07.15-1.png%3Ffit%3D705%252C533%26ssl%3D1)
* [Condividi su LinkedIn](https://linkedin.com/shareArticle?mini=true&title=Carte%20carburante%20nel%20mirino%2C%20la%20nuova%20truffa%20a%20nome%20di%20Q8&url=https://www.d3lab.net/carte-carburante-nel-mirino-la-nuova-truffa-a-nome-di-q8/)
* [Condividi su Tumblr](https://www.tumblr.com/...