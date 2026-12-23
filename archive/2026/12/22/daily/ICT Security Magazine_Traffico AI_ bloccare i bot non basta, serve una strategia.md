---
title: Traffico AI: bloccare i bot non basta, serve una strategia
url: https://www.ictsecuritymagazine.com/articoli/traffico-ai-bot-strategia/
source: ICT Security Magazine
date: 2026-12-22
fetch_date: 2026-12-23T08:03:26.281821
---

# Traffico AI: bloccare i bot non basta, serve una strategia

[Salta al contenuto](#main)

[![ICT Security Magazine](https://www.ictsecuritymagazine.com/wp-content/uploads/logo-ict-security-trasparente-1.webp)](https://www.ictsecuritymagazine.com/)

Cerca nel magazine

* Argomenti

  [Cyber Security: tutti gli articoli 1.395 articoli](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)

  Minacce e attacchi

  + [Vulnerabilità](https://www.ictsecuritymagazine.com/argomenti/vulnerabilita/)
  + [Cyber Crime](https://www.ictsecuritymagazine.com/argomenti/cyber-crime/)
  + [Cyber Warfare](https://www.ictsecuritymagazine.com/argomenti/cyber-warfare/)
  + [Ethical Hacking](https://www.ictsecuritymagazine.com/argomenti/ethical-hacking/)
  + [Digital Forensic](https://www.ictsecuritymagazine.com/argomenti/digital-forensic/)

  Rischio, norme e privacy

  + [GDPR e Privacy](https://www.ictsecuritymagazine.com/argomenti/gdpr-e-privacy/)
  + [Cyber Risk](https://www.ictsecuritymagazine.com/argomenti/cyber-risk/)
  + [Cyber Law](https://www.ictsecuritymagazine.com/argomenti/cyber-law/)
  + [Business Continuity](https://www.ictsecuritymagazine.com/argomenti/business-continuity/)

  Tecnologie

  + [Intelligenza Artificiale](https://www.ictsecuritymagazine.com/argomenti/intelligenza-artificiale/)
  + [IoT Security](https://www.ictsecuritymagazine.com/argomenti/iot-security/)
  + [Industrial Cyber Security](https://www.ictsecuritymagazine.com/argomenti/industrial-cyber-security/)
  + [Digital ID Security](https://www.ictsecuritymagazine.com/argomenti/digital-id-security/)
  + [Blockchain e Criptovalute](https://www.ictsecuritymagazine.com/argomenti/blockchain-e-criptovalute/)
  + [Digital Transformation](https://www.ictsecuritymagazine.com/argomenti/digital-transformation/)

  Scenari

  + [Geopolitica e Cyberspazio](https://www.ictsecuritymagazine.com/argomenti/geopolitica-cyberspazio/)
  + [Prospettive](https://www.ictsecuritymagazine.com/argomenti/prospettive/)

  Ultimi in **Cyber Security**

  [Tutti gli articoli di Cyber Security →](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)
* [Notizie](https://www.ictsecuritymagazine.com/argomenti/notizie/)
* [Approfondimenti](https://www.ictsecuritymagazine.com/argomenti/articoli/)
* [Video](https://www.ictsecuritymagazine.com/argomenti/cybersecurity-video/)
* [Pubblicazioni](https://www.ictsecuritymagazine.com/pubblicazioni/)
* [Eventi ↗](https://eventi.ictsecuritymagazine.com/)

[Newsletter](/newsletter/)

[![ICT Security Magazine](https://www.ictsecuritymagazine.com/wp-content/uploads/logo-ict-security-trasparente-1.webp)](https://www.ictsecuritymagazine.com/)

Cerca

Attiva/disattiva menu

[Intelligenza Artificiale](https://www.ictsecuritymagazine.com/argomenti/intelligenza-artificiale/) · [Cyber Security](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)

# Traffico AI: bloccare i bot non basta, serve una strategia

Dal Forum ICT Security 2026 l’intervento di Eduardo Martínez di Fastly: crawler e fetcher, il peso sulla cache, due aziende a confronto e un percorso in tre passaggi per governare i bot.

A cura di:[Redazione](https://www.ictsecuritymagazine.com/author/redazione/)  Ore Pubblicato il22 Dicembre 202622 Dicembre 2026  Condividi

![Eduardo Martínez parla al leggio davanti al pannello con il logo del Forum ICT Security](https://www.ictsecuritymagazine.com/wp-content/uploads/eduardo-martinez-traffico-ai-forum-ict-security-2026.webp)

In sintesi

* Tra gennaio e maggio 2026 il traffico AI sulla rete di Fastly è cresciuto di circa il 30%, 6,5 volte più in fretta di quello umano.
* Il 51% delle richieste dei bot AI arriva ai server di origine del cliente, contro il 9% circa di quelle generate dalle persone.
* Martínez propone tre passaggi: riconoscere i bot, capire perché arrivano e aggiornare di continuo le regole di accesso.

*Il traffico AI cresce 6,5 volte più in fretta di quello umano e pesa su costi e sicurezza. Al Forum ICT Security 2026 Eduardo Martínez (Fastly) ha spiegato come governarlo.*

Il traffico AI sulla rete di Fastly è cresciuto di circa il 30% tra gennaio e maggio 2026, a un ritmo 6,5 volte superiore a quello generato dalle persone. Da questo dato è partito Eduardo Martínez, Regional Vice President dell’azienda per Sud Europa, Medio Oriente e Israele, nel suo intervento al [Forum ICT Security 2026](/notizie/forum-ict-security-2026-24a/) di Roma. La sua tesi è che decidere quali bot ammettere sia ormai una scelta di business, da cui dipendono costi, ricavi e visibilità dell’azienda.

Fastly distribuisce contenuti per conto dei propri clienti attraverso una rete CDN e ne osserva quindi una quota rilevante del traffico. Le misurazioni, [pubblicate a giugno](https://www.fastly.com/it/press/press-releases/ai-traffic-grew-6-5x-faster-than-human-traffic-this-year-creating-new-business-challenges-and-opportunities), sono dati di parte e riguardano una sola piattaforma. Descrivono però un fenomeno che chi gestisce la sicurezza riconosce nei propri log.

## Quanto pesa il traffico AI sulle infrastrutture

Secondo Martínez più di metà del traffico internet viaggia oggi da macchina a macchina. Il [Threat Insights Report di Fastly](https://www.fastly.com/it/blog/bot-strategy-is-now-a-business-strategy-for-publishers) indicava per gennaio 2026 una quota di bot pari al 49%. Più del volume conta la velocità con cui cresce, perché obbliga le aziende a far scalare l’infrastruttura in tempi sempre più stretti e rende i budget difficili da prevedere.

### Crawler e fetcher, le due anime del traffico AI

L’85% delle richieste arriva dai *crawler*, i programmi che leggono il web aperto per raccogliere i dati con cui si addestrano i modelli. Lavorano senza sosta, di notte e nei fine settimana come nelle ore di punta, perché cercano sempre la versione più recente di ogni pagina.

Il restante 15% è prodotto dai *fetcher*, che si attivano quando una persona rivolge una domanda a un assistente AI e questo va a recuperare l’informazione. Il loro andamento segue perciò quello degli utenti, con i picchi di giorno e i cali di notte.

![Traffico AI Grafici Fastly sul traffico AI: crawler all'85%, fetcher al 15% e andamento giornaliero dei fetcher a confrontocon quello degli utenti, Forum ICT Security 2026](https://www.ictsecuritymagazine.com/wp-content/uploads/traffico-ai-crawler-fetcher-fastly-700x394.webp)

*Crawler e fetcher nel traffico AI osservato da Fastly · Eduardo Martínez, Forum ICT Security 2026*

Un’infrastruttura dimensionata sulle abitudini delle persone deve quindi reggere un carico che non conosce pause.

### Perché i bot AI fanno salire i costi

Il secondo effetto riguarda la cache. Quando la richiesta arriva da una persona, Fastly risponde con contenuti già memorizzati sulla propria rete in circa il 91% dei casi e interroga i server del cliente nel restante 9%.

Con i bot AI le richieste che arrivano fino all’origine salgono al 51%, perché i *crawler* cercano dati freschi che la cache non può avere. Ciascuna impegna le risorse del cliente e si traduce in costi di infrastruttura più alti.

![Traffico AI, Grafico Fastly: il 51% delle richieste dei bot AI raggiunge i server di origine, contro meno del 9% delle richieste umane, Forum ICT Security 2026](https://www.ictsecuritymagazine.com/wp-content/uploads/traffico-ai-richieste-origine-cache-fastly-700x394.webp)

*Le richieste che arrivano ai server di origine, utenti e bot AI a confronto · Eduardo Martínez, Forum ICT Security 2026*

## Bloccare o ammettere i bot: due aziende a confronto

Martínez ha raccontato il caso di due clienti, senza nominarli, che all’inizio dell’anno hanno preso strade opposte.

Il primo è un editore di contenuti giuridici, molto attento a chi accede ai suoi testi. Davanti a un picco improvviso ha bloccato tutti i bot e nel giro di un giorno il traffico è tornato stabile, con un sollievo immediato sui costi. La scelta può però ridurre la capacità di farsi trovare da nuovi abbonati.

Il secondo è un operatore del turismo, che vive delle visite al proprio ...