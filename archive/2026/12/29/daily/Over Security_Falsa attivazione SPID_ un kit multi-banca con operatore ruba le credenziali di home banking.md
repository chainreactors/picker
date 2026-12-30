---
title: Falsa attivazione SPID: un kit multi-banca con operatore ruba le credenziali di home banking
url: https://cert-agid.gov.it/news/falsa-attivazione-spid-un-kit-multi-banca-con-operatore-ruba-le-credenziali-di-home-banking/
source: Over Security
date: 2026-12-29
fetch_date: 2026-12-30T08:51:51.989987
---

# Falsa attivazione SPID: un kit multi-banca con operatore ruba le credenziali di home banking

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
* Falsa attivazione SPID: un kit multi-banca con operatore ruba le credenziali di home banking

# Falsa attivazione SPID: un kit multi-banca con operatore ruba le credenziali di home banking

29/12/2026

 [Banca Sella](https://cert-agid.gov.it/tag/banca-sella/)
[Hype](https://cert-agid.gov.it/tag/hype/)
[Inbank](https://cert-agid.gov.it/tag/inbank/)
[ING](https://cert-agid.gov.it/tag/ing/)
[Intesa SanPaolo](https://cert-agid.gov.it/tag/intesa-sanpaolo/)
[Mooney](https://cert-agid.gov.it/tag/mooney/)
[SPID](https://cert-agid.gov.it/tag/spid/)

Il CERT-AGID ha individuato e contrastato una nuova campagna di phishing che sfrutta il tema **SPID (Sistema Pubblico di Identità Digitale)** per indurre gli utenti a riattivare la propria identità digitale.

Dietro la falsa procedura di riattivazione si cela un **kit di phishing multi-banca**, in grado di riprodurre le pagine di accesso ai servizi di home banking di sei istituti italiani, con l’obiettivo di sottrarre credenziali bancarie e codici di autorizzazione delle operazioni.

Come già osservato nella recente [campagna a tema INPS](https://cert-agid.gov.it/news/falso-rimborso-inps-un-operatore-guida-la-vittima-in-tempo-reale/), anche in questo caso **un operatore monitora la vittima in tempo reale**, controllando da remoto le schermate che le vengono mostrate e adattando le diverse fasi della frode alle sue azioni.

![](https://cert-agid.gov.it/wp-content/uploads/2026/12/00-spid-email-501x1024.png)

## Il messaggio

L’email, con oggetto “*SPID – Sistema Pubblico di Identità Digitale*“, viene veicolata **attraverso la piattaforma SurveyMonkey**, utilizzando un indirizzo di posta elettronica temporaneo. Il messaggio informa il destinatario della presunta necessità di verificare i propri dati tramite SPID per continuare a usufruire legalmente dei servizi online. Tra i passaggi indicati figura anche la **conferma dei dati finanziari attraverso il proprio conto bancario**, creando così il pretesto per la successiva richiesta delle credenziali di home banking.

Il link “*Clicca qui per riattivare*” conduce la vittima, attraverso una catena di reindirizzamenti che coinvolge anche un servizio di abbreviazione degli URL, al **kit di phishing ospitato sulla piattaforma Wasmer**, all’interno di un’applicazione camuffata da sito WordPress.

![](https://cert-agid.gov.it/wp-content/uploads/2026/12/01-spid-attiva-form-1-1024x512.png)

## La finta attivazione SPID

La prima pagina, intitolata “Attiva SPID”, invita la vittima a compilare un modulo per richiedere le credenziali SPID, fornendo i propri **dati anagrafici e di contatto**: nome, cognome, data di nascita, indirizzo di residenza, numero di telefono e indirizzo email.

Una volta inviati i dati, viene mostrata una breve schermata di caricamento, seguita da una pagina intitolata “**Collega la tua banca**“. Con il pretesto di completare l’attivazione dello SPID, la vittima viene invitata a selezionare il proprio istituto bancario, introducendo così la fase finalizzata al furto delle credenziali di home banking.

![](https://cert-agid.gov.it/wp-content/uploads/2026/12/02-spid-collega-banca-1024x514.png)

## Sei banche, un unico template

Il kit di phishing riproduce le pagine di accesso ai servizi bancari di **ING, Intesa Sanpaolo, Hype, Mooney, Banca Sella e Inbank**. In base all’istituto selezionato, alla vittima viene mostrata una pagina che riproduce fedelmente quella originale, inducendola a **inserire le proprie credenziali di home banking**.

I dati richiesti variano in funzione del servizio selezionato: codice cliente e data di nascita per ING, codice titolare e PIN per Intesa Sanpaolo, email e password per Hype e Mooney, codice utente e password per Banca Sella e Inbank.

![](https://cert-agid.gov.it/wp-content/uploads/2026/12/03-spid-ing-login-1024x513.png)

L’analisi dei moduli mostra che sono costruiti a partire da un unico modello: il form di Intesa Sanpaolo, per esempio, invia gli stessi campi del form ING. Nel caso di Mooney, dopo le credenziali il kit mostra una schermata che chiede di inserire il **codice ricevuto via SMS**, così da superare anche il secondo fattore di autenticazione.

![](https://cert-agid.gov.it/wp-content/uploads/2026/12/05-spid-mooney-sms-1024x515.png)

## Un operatore dietro la pagina

Dopo l’invio delle credenziali, alla vittima viene mostrata una pagina di attesa (“Un momento…”). Nel frattempo, il browser interroga a intervalli regolari un file associato al singolo visitatore, in attesa che **l’operatore decida quale schermata mostrare successivamente**.

Il modulo che riproduce il servizio Hype è il più articolato tra quelli analizzati: dispone di un vero e proprio pannello di controllo e integra un **meccanismo di esclusione basato sugli indirizzi IP**. Una volta inserito un indirizzo IP nell’elenco di esclusione, le successive richieste provenienti da tale indirizzo vengono reindirizzate verso un sito legittimo, estraneo alla campagna di phishing.

Si tratta di una **tecnica di evasione** ...