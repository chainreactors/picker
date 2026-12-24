---
title: BTMob RAT diffuso via SMS attraverso un falso sito della Regione Toscana
url: https://cert-agid.gov.it/news/btmob-rat-diffuso-via-sms-attraverso-un-falso-sito-della-regione-toscana/
source: Over Security
date: 2026-12-23
fetch_date: 2026-12-24T08:05:01.304669
---

# BTMob RAT diffuso via SMS attraverso un falso sito della Regione Toscana

* [Vai al contenuto](#main)
* [Vai alla navigazione del sito](#menu "accedi al menu")

[![Logo CERT-AGID](/wp-content/themes/cert-agid/assets/images/cert-agid-logo-white.svg)](https://cert-agid.gov.it/)

# [CERT-AGID Computer Emergency Response Team AGID](https://cert-agid.gov.it/)

[Agenzia per
l'Italia Digitale](https://www.agid.gov.it)

[![Logo AgID - Agenzia per l'Italia Digitale](/wp-content/themes/cert-agid/assets/images/logo-agid.svg)](https://www.agid.gov.it)

Seguici su

* [RSS](https://cert-agid.gov.it/feed/ "RSS")
* [Telegram](https://t.me/certagid "Telegram")
* [X / Twitter](https://twitter.com/agidcert "X / Twitter")

cerca nel sito

[Menu](#menu "accedi al menu")

![Logo del CERT-PA](/wp-content/themes/cert-agid/assets/images/cert-agid-logo-black.svg)
CERT-AGID

<https://cert-agid.gov.it/>

## Menu di navigazione

* Documentazione
  + [Documenti AGID](https://cert-agid.gov.it/documenti-agid/)
  + [Pillole informative](https://cert-agid.gov.it/pillole-informative/)
  + [Flusso IoC](https://cert-agid.gov.it/scarica-il-modulo-accreditamento-feed-ioc/)
  + [Simulazioni Phishing PA](https://cert-agid.gov.it/news/suggerimenti-per-le-amministrazioni-che-conducono-simulazioni-di-campagne-di-phishing/)
* [Chi siamo](https://cert-agid.gov.it/chi-siamo/)
* [Contatti](https://cert-agid.gov.it/contatti/)
* [Strumenti](https://cert-agid.gov.it/strumenti/)
  + [hashr](https://cert-agid.gov.it/hashr/)
  + [Verifica HTTPS e CMS](https://cert-agid.gov.it/verifica-https-cms/)
  + [Statistiche sulle campagne italiane di malware e phishing](https://cert-agid.gov.it/statistiche/)
* [Glossario](https://cert-agid.gov.it/glossario/)
  + [0day](https://cert-agid.gov.it/glossario/0day/)
  + [Botnet](https://cert-agid.gov.it/glossario/botnet/)
  + [Data breach](https://cert-agid.gov.it/glossario/data-breach/)
  + [DDOS-DOS](https://cert-agid.gov.it/glossario/ddos-dos/)
  + [Deep-Dark web](https://cert-agid.gov.it/glossario/deep-dark-web/)
  + [Defacing](https://cert-agid.gov.it/glossario/defacing/)
  + [Exploit](https://cert-agid.gov.it/glossario/exploit/)
  + [MITM](https://cert-agid.gov.it/glossario/mitm/)
  + [OSINT-CLOSINT](https://cert-agid.gov.it/glossario/osint-closint/)
  + [Phishing](https://cert-agid.gov.it/glossario/phishing/)
  + [Privilege escalation](https://cert-agid.gov.it/glossario/privilege-escalation/)
  + [Spam](https://cert-agid.gov.it/glossario/spam/)
  + [Spoofing](https://cert-agid.gov.it/glossario/spoofing/)
  + [SQLi-SQL Injection](https://cert-agid.gov.it/glossario/sqli-sql-injection/)
  + [XSS](https://cert-agid.gov.it/glossario/xss/)
* Link utili
  + [Agenzia per l’Italia Digitale](https://www.agid.gov.it/)
  + [CSIRT Italia](https://csirt.gov.it)
  + [CERT-GARR](https://www.cert.garr.it/)
  + [CNAIPIC](https://www.commissariatodips.it/profilo/cnaipic/index.html)
  + [CERT-DIFESA](https://www.difesa.it/smd/cor/cert-difesa/25338.html)

* [Home](https://cert-agid.gov.it/)
* [Notizie](https://cert-agid.gov.it/category/news/)
* [Malware](https://cert-agid.gov.it/category/news/malware/)
* BTMob RAT diffuso via SMS attraverso un falso sito della Regione Toscana

# BTMob RAT diffuso via SMS attraverso un falso sito della Regione Toscana

23/12/2026

 [BTMob RAT](https://cert-agid.gov.it/tag/btmob-rat/)
[Regione Toscana](https://cert-agid.gov.it/tag/regione-toscana/)

Il CERT-AGID ha ricevuto una segnalazione relativa a una campagna di smishing che sfrutta il nome della Regione Toscana e dell’applicazione **Toscana Salute** per distribuire malware destinato ai dispositivi Android.

![](https://cert-agid.gov.it/wp-content/uploads/2026/12/image-12-1024x621.png)

La vittima riceve un SMS contenente un collegamento a una pagina web fraudolenta che riproduce l’aspetto del portale istituzionale della Regione Toscana, utilizzandone il logo, i contenuti grafici e i riferimenti ai servizi sanitari regionali.

La visita alla pagina **avvia automaticamente il download** di un file denominato `Regione Toscana.apk`, presentato come l’applicazione ufficiale **Toscana Salute**.

## Analisi del malware

Le risultanze dell’analisi riconducono il campione a un dropper Android che incorpora, attraverso diversi livelli di offuscamento e cifratura, una variante di **BTMob RAT**.

![](https://cert-agid.gov.it/wp-content/uploads/2026/12/image-13.png)
![](https://cert-agid.gov.it/wp-content/uploads/2026/12/image-14.png)
![](https://cert-agid.gov.it/wp-content/uploads/2026/12/image-15.png)
![](https://cert-agid.gov.it/wp-content/uploads/2026/12/image-16.png)
![](https://cert-agid.gov.it/wp-content/uploads/2026/12/image-17.png)
![](https://cert-agid.gov.it/wp-content/uploads/2026/12/image-18.png)

**Il malware presenta funzionalità che consentono potenzialmente di:**

* Controllare da remoto il dispositivo attraverso i servizi di Accessibilità.
* Acquisire il contenuto dello schermo.
* Intercettare e inviare SMS.
* Visualizzare schermate fraudolente per sottrarre PIN e password.
* Comunicare con server di comando e controllo (C2).

Il dropper contiene inoltre riferimenti ai servizi VPN di Android e tecniche volte a ostacolare l’analisi e il rilevamento del codice malevolo.

## Raccomandazioni

Per ridurre il rischio di infezione da BTMob e altre famiglie malware Android, il CERT-AGID raccomanda di:

* **Scaricare applicazioni esclusivamente dagli store ufficiali.** L’app Toscana Salute è disponibile attraverso Google Play e App Store, raggiungibili dal [portale istituzionale della Regione Toscana](https://www.regione.toscana.it/toscana-salute).
* **Diffidare dei collegamenti ricevuti tramite SMS.** Prestare particolare attenzione ai messaggi che fanno riferimento al Fascicolo Sanitario Elettronico o ad altri servizi sanitari e invitano a scaricare o aggiornare applicazioni.
* **Evitare l’installazione di APK provenienti da fonti sconosciute**, anche quando le pagine di download riproducono fedelmente l’identità grafica di enti pubblici.
* **Adottare soluzioni di sicurezza per dispositivi mobili.** Le organizzazioni dovrebbero applicare a smartphone e tablet politiche di protezione analoghe a quelle previste per gli altri sistemi informatici aziendali.
* **Isolare il dispositivo in caso di sospetta infezione** e rivolgersi a personale qualificato per le opportune verifiche di sicurezza.

## Indicatori di compromissione

Al fine di rendere pubblici i dettagli della campagna odierna si riportano di seguito gli IoC rilevati.

**Link:** [Download IoC](https://cert-agid.gov.it/wp-content/uploads/2026/12/campagna-BTMob_RAT-23-12-2026.json)

Taggato
[BTMob RAT](https://cert-agid.gov.it/tag/btmob-rat/)
[Regione Toscana](https://cert-agid.gov.it/tag/regione-toscana/)

## Navigazione articoli

[Notizia precedente Falso rimborso INPS: un operatore guida la vittima in tempo reale](https://cert-agid.gov.it/news/falso-rimborso-inps-un-operatore-guida-la-vittima-in-tempo-reale/)

![Logo del CERT-PA](/wp-content/themes/cert-agid/assets/images/cert-agid-logo-white.svg)
CERT-AGID

cerca nel sito

* [Contatti](https://cert-agid.gov.it/contatti/)
* [Privacy](https://cert-agid.gov.it/privacy/)
* [Note legali](https://cert-agid.gov.it/note-legali/)

#### Seguici su

* [RSS](https://cert-agid.gov.it/feed/ "RSS")
* [Telegram](https://t.me/certagid "Telegram")
* [X / Twitter](https://twitter.com/agidcert "X / Twitter")

![Logo del CERT-PA](/wp-content/themes/cert-agid/assets/images/cert-agid-logo-black.svg)
CERT-AGID

<https://cert-agid.gov.it/>