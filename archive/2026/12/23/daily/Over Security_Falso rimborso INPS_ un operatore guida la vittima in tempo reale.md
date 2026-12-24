---
title: Falso rimborso INPS: un operatore guida la vittima in tempo reale
url: https://cert-agid.gov.it/news/falso-rimborso-inps-un-operatore-guida-la-vittima-in-tempo-reale/
source: Over Security
date: 2026-12-23
fetch_date: 2026-12-24T08:05:02.495402
---

# Falso rimborso INPS: un operatore guida la vittima in tempo reale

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
* Falso rimborso INPS: un operatore guida la vittima in tempo reale

# Falso rimborso INPS: un operatore guida la vittima in tempo reale

23/12/2026

 [inps](https://cert-agid.gov.it/tag/inps/)

Il CERT-AGID ha rilevato una nuova ondata della campagna di phishing che sfrutta nome e logo dell’**INPS** per promettere un **falso rimborso di 730,00 euro.** La campagna era già stata [osservata ad agosto 2026](https://cert-agid.gov.it/news/phishing-ai-danni-di-inps-falso-rimborso-per-ricalcolo-contributi-fiscali/): il kit torna ora su una nuova infrastruttura e con un passaggio in più, **controllato in tempo reale da un operatore.**

![](https://cert-agid.gov.it/wp-content/uploads/2026/12/image-11.png)

L’email, con oggetto “**Protoc. INPS/2026/00489 – Pratica di rimborso approvata**”, comunica al destinatario un credito derivante da un “ricalcolo automatizzato” dei contributi fiscali relativi al periodo d’imposta 2025. Per ottenere la somma, la vittima è invitata a premere il pulsante “**Accedi all’Area Riservata**” entro una scadenza ravvicinata.

Il link passa da una pagina di reindirizzamento su un sito compromesso, localizzato in Russia, e conduce alla pagina malevola, caricata all’interno di un sito estone legittimo anch’esso compromesso.

## Il percorso guidato

La pagina riproduce la grafica del portale istituzionale e presenta una “*procedura guidata di verifica*” in quattro passaggi. Nel primo vengono richiesti i dati anagrafici completi: nome, cognome, codice fiscale, indirizzo di residenza, data di nascita, email e numero di cellulare.

![](https://cert-agid.gov.it/wp-content/uploads/2026/12/inps-passo1-dati1-1024x683.png)

Nel secondo passaggio la vittima deve inserire **intestatario, numero, scadenza e codice CVV della carta di pagamento,** rassicurata da finti riferimenti a crittografia e certificazioni di sicurezza.

![](https://cert-agid.gov.it/wp-content/uploads/2026/12/inps-passo2-carta-1024x612.png)

Segue una schermata di attesa che simula un’autorizzazione bancaria “3D Secure 2.2” e chiede di approvare, entro 60 secondi, una notifica push nell’app della propria banca.

![](https://cert-agid.gov.it/wp-content/uploads/2026/12/inps-passo3-3dsecure1-1024x705.png)

L’ultimo passaggio richiede il codice **OTP a sei cifre ricevuto via SMS**. La stessa pagina propone un “metodo alternativo” che invita esplicitamente a confermare l’operazione in sospeso nell’app bancaria con PIN o impronta digitale: **è la vittima stessa, quindi, ad autorizzare il pagamento fraudolento.**

![](https://cert-agid.gov.it/wp-content/uploads/2026/12/inps-passo4-otp1.png)

## Un operatore dietro la pagina

![](https://cert-agid.gov.it/wp-content/uploads/2026/12/inps-codice-polling-1024x713.png)

L’analisi del codice ha mostrato che i dati inseriti vengono inviati, passaggio dopo passaggio, a uno script sullo stesso server compromesso. La raccolta delle informazioni avviene tramite un **pannello di amministrazione** ospitato insieme al kit.

Mentre la vittima attende, la pagina interroga il server ogni 1,7 secondi per ricevere istruzioni. **Quando l’operatore agisce dal pannello, la pagina della vittima cambia di conseguenza:** può essere riportata all’inserimento della carta, ricevere la richiesta di un nuovo codice OTP o un messaggio di “codice errato” scritto dall’operatore, essere indirizzata all’approvazione nell’app bancaria oppure essere chiusa.

Questo schema consente all’attaccante di **utilizzare carta e codici in diretta**, mantenendo la vittima sulla pagina fino a quando il pagamento non viene autorizzato.

## Raccomandazioni

L’INPS non richiede mai, tramite email o SMS, dati della carta di pagamento, codici CVV o codici OTP per erogare un rimborso: lo stato delle proprie pratiche va verificato esclusivamente accedendo al portale ufficiale con SPID, CIE o CNS. È opportuno non approvare notifiche o operazioni in sospeso nell’app della banca che non siano state avviate personalmente.

Chi avesse già inserito i dati della carta deve contattare subito la propria banca per bloccarla e verificare i movimenti. Le comunicazioni sospette possono essere segnalate al CERT-AGID all’indirizzo malware@cert-agid.gov.it.

Gli indicatori di compromissione della campagna sono stati condivisi con le [organizzazioni accreditate al flusso IoC del CERT-AGID](https://cert-agid.gov.it/scarica-il-modulo-accreditamento-feed-ioc/).

**Link:** [Scarica IoC](https://cert-agid.gov.it/wp-content/uploads/2026/12/phishing_INPS_23-12-2026.json)

Taggato
[inps](https://cert-agid.gov.it/tag/inps/)

## Navigazione articoli

[Notizia precedente Falsi documenti di spedizione veicolano Overlord RAT](https://cert-agid.gov.it/news/falsi-documenti-di-spedizione-veicolano-overlord-rat/)

[Prossima notizia: BTMob RAT diffuso via SMS attraverso un falso sito della Regione Toscana](https://cert-agid.gov.it/news/btmob-rat-diffuso-via-sms-attraverso-un-falso-sito-della-regione-toscana/)

![Logo del CERT-PA](/wp-content/themes/cert-agid/assets/images/cert-agid-logo-whi...