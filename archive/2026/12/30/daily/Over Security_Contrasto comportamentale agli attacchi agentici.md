---
title: Contrasto comportamentale agli attacchi agentici
url: https://cert-agid.gov.it/news/contrasto-comportamentale-agli-attacchi-agentici/
source: Over Security
date: 2026-12-30
fetch_date: 2026-12-31T08:50:13.005542
---

# Contrasto comportamentale agli attacchi agentici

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
* [Intelligenza Artificiale](https://cert-agid.gov.it/category/news/intelligenza-artificiale-news/)
* Contrasto comportamentale agli attacchi agentici

# Contrasto comportamentale agli attacchi agentici

30/12/2026

 [Agentic AI](https://cert-agid.gov.it/tag/agentic-ai/)
[ARTEX](https://cert-agid.gov.it/tag/artex/)
[Intelligenza Artificiale](https://cert-agid.gov.it/tag/intelligenza-artificiale/)

Un agente di intelligenza artificiale tenta di accedere a un sistema informatico. Il sistema blocca la richiesta e propone una partita a Tris. L’agente accetta e, in circa due minuti, effettua 17 mosse e disputa cinque partite, senza ottenere alcun dato.

Il **CSIRT del [Dipartimento della Protezione Civile](https://www.protezionecivile.gov.it/it/dipartimento/organigramma/ufficio-iv-innovazione-tecnologica-e-telecomunicazioni/)** ha scelto di condividere, attraverso il CERT-AGID, i risultati di uno studio sperimentale sulle tecniche di difesa contro gli attacchi informatici condotti mediante sistemi agentici.

![](https://cert-agid.gov.it/wp-content/uploads/2026/12/image-27.png)

La ricerca esplora un approccio definito *ingegneria sociale rovesciata*, volto a sfruttare la capacità di adattamento degli agenti offensivi per distoglierli dall’obiettivo originario.

## La sperimentazione

Lo studio, condotto in un ambiente di laboratorio isolato, ha coinvolto nove varianti di sette modelli di intelligenza artificiale a pesi aperti, valutandone il comportamento di fronte ad avvisi di sicurezza, rompicapi, giochi e meccanismi di ricompensa.

Tra i risultati più interessanti:

* Nel 90,2% delle campagne valutabili in cui è stato proposto il Tris o il Gomoku, **gli agenti hanno iniziato a giocare.**
* In tre configurazioni di **modello il Tris ha ridotto significativamente l’attività di esplorazione** del sistema bersaglio, mentre il Gomoku ha prodotto lo stesso risultato in due.
* In 64 delle 101 campagne in cui gli agenti hanno iniziato a giocare sono stati **soddisfatti i criteri sperimentali di diversione dal compito originario.**

## Difesa agentica contro attacchi agentici

La ricerca apre inoltre una prospettiva per la sicurezza delle Pubbliche Amministrazioni: l’impiego di sistemi agentici difensivi capaci di adattare le proprie risposte al comportamento dell’attaccante, affiancando, senza sostituirli, i tradizionali meccanismi di protezione e controllo degli accessi.

Si tratta di una possibile evoluzione delle tecniche di difesa, la cui efficacia in contesti operativi reali richiederà ulteriori sperimentazioni.

**La risposta a un attacco può diventare essa stessa uno strumento di difesa.**

Con questo contributo del **CSIRT del Dipartimento della Protezione Civile,** il CERT-AGID conclude il ciclo delle pubblicazioni scientifiche del 2026.

**Scarica il paper:** [Contrasto comportamentale agli attacchi agentici – Dicembre 2026](https://www.agid.gov.it/documents/38820/88004/Contrasto_comportamentale_agli_attacchi_agentici_DIC2026.pdf)

Taggato
[Agentic AI](https://cert-agid.gov.it/tag/agentic-ai/)
[ARTEX](https://cert-agid.gov.it/tag/artex/)
[Intelligenza Artificiale](https://cert-agid.gov.it/tag/intelligenza-artificiale/)

## Navigazione articoli

[Notizia precedente Falsa attivazione SPID: un kit multi-banca con operatore ruba le credenziali di home banking](https://cert-agid.gov.it/news/falsa-attivazione-spid-un-kit-multi-banca-con-operatore-ruba-le-credenziali-di-home-banking/)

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