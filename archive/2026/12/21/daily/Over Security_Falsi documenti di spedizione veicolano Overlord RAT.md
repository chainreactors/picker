---
title: Falsi documenti di spedizione veicolano Overlord RAT
url: https://cert-agid.gov.it/news/falsi-documenti-di-spedizione-veicolano-overlord-rat/
source: Over Security
date: 2026-12-21
fetch_date: 2026-12-22T08:09:58.986642
---

# Falsi documenti di spedizione veicolano Overlord RAT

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
* Falsi documenti di spedizione veicolano Overlord RAT

# Falsi documenti di spedizione veicolano Overlord RAT

21/12/2026

 [Donut](https://cert-agid.gov.it/tag/donut/)
[overlord](https://cert-agid.gov.it/tag/overlord/)

Il CERT-AGID ha ricevuto una segnalazione relativa a una campagna malevola che sfrutta il nome di **Aquila Logistica, azienda realmente esistente nel settore della logistica**, per indurre i destinatari a scaricare presunti documenti di spedizione. L’email rimanda a un falso portale documentale ospitato su Google Sites, attraverso il quale viene distribuito un disco virtuale VHDX contenente **Overlord RAT**.

![falsa email di spedizioni](https://cert-agid.gov.it/wp-content/uploads/2026/12/image-8.png)

La comunicazione informa il destinatario che la spedizione avrebbe lasciato il magazzino e riporta una presunta lettera di vettura. Per rendere credibile il messaggio, il testo richiama l’indirizzo email del destinatario e sostiene che la documentazione sia stata associata a tale casella per ragioni di sicurezza.

Il collegamento “Consulta documentazione e stato spedizione” conduce alla pagina seguente (segnalata a Google per la rimozione).

![falsa pagina di download documenti](https://cert-agid.gov.it/wp-content/uploads/2026/12/image-9-1024x738.png)

## Il falso portale documentale

La pagina mostra il titolo “**Documenti di Spedizione e Lista di Imballaggio**” e presenta il documento come pronto per il download. Badge, icone di lucchetti e riferimenti a una “**connessione sicura**” accompagnano il pulsante “**Scarica i documenti di spedizione**”.

## Dal disco virtuale al payload

La pagina consente il download soltanto agli utenti che utilizzano un sistema Windows. Gli utenti di altri sistemi operativi vengono reindirizzati verso pagine che promuovono investimenti finanziari. Il file distribuito, denominato `Invoice 653.vhdx`, è un’immagine di disco virtuale da **172 MB** che contiene un eseguibile (EXE), quattro librerie (DLL) e un contenitore cifrato (DAT).

*Le dimensioni elevate del file VHDX potrebbero essere state scelte anche per ostacolarne l’invio alle sandbox online che impongono limiti alla dimensione dei campioni caricabili, riducendo così le possibilità di analisi automatizzata.*

![contenuto del disvo VHDX](https://cert-agid.gov.it/wp-content/uploads/2026/12/image-10.png)

L’avvio dell’EXE determina il caricamento della DLL malevola presente nella stessa directory. Questa prepara i componenti sul sistema e avvia il loader a 64 bit tramite `rundll32.exe`. Il loader legge `OTele.dat`, dal quale viene recuperato un contenuto Donut che incorpora il payload finale.

L’apertura dell’immagine VHDX e l’esecuzione del file contenuto costituiscono passaggi distinti della catena di infezione.

## Identificazione di Overlord RAT

L’analisi del contenuto recuperato da `OTele.dat` ha individuato shellcode compatibile con **Donut 1.0 per architettura x64**. Il riconoscimento delle firme, effettuato con lo strumento `[donut-decryptor](https://github.com/volexity/donut-decryptor)` di Volexity.

Il modulo recuperato è un eseguibile Windows AMD64 di 9.804.800 byte, identificato come Overlord RAT.

Il payload finale è un eseguibile Windows AMD64 compilato in Go. I metadati e i simboli del programma includono il modulo `overlord-client/cmd/agent` e riferimenti a componenti per la gestione remota del sistema, dei file, del desktop e degli input da tastiera.

L’analisi permette di attribuire il payload alla famiglia **Overlord RAT**, un framework di accesso remoto con agenti Go e comunicazioni di comando e controllo tramite WebSocket verso l’endpoint **`125[.]253[.]114[.]102:5173`**. La famiglia è documentata anche nelle analisi pubbliche di [ANY.RUN](https://any.run/malware-trends/overlord/).

## Raccomandazioni

Si raccomanda di verificare le comunicazioni relative a spedizioni attraverso recapiti già conosciuti, prestando attenzione ai download che producono immagini di disco o eseguibili anziché i documenti annunciati.

Gli amministratori possono utilizzare gli indicatori riportati, già condivisi con le [organizzazioni pubbliche accreditate](https://cert-agid.gov.it/scarica-il-modulo-accreditamento-feed-ioc/), per ricercare riscontri nei sistemi di protezione e nella telemetria degli endpoint. In caso di esecuzione del file, è opportuno isolare il dispositivo e avviare le verifiche di compromissione, preservando il messaggio originale e le evidenze disponibili.

**Link:** [Download IoC](https://cert-agid.gov.it/wp-content/uploads/2026/12/campagna-overlord-21-12-2026.json)

Taggato
[Donut](https://cert-agid.gov.it/tag/donut/)
[overlord](https://cert-agid.gov.it/tag/overlord/)

## Navigazione articoli

[Notizia precedente Sintesi riepilogativa delle campagne malevole nella settimana del 12 – 18 Dicembre](https://cert-agid.gov.it/news/sintesi-riepilogativa-delle-campagne-malevole-nella-settimana-del-12-18-dicembre/)

![Logo del CERT-PA](/wp-con...