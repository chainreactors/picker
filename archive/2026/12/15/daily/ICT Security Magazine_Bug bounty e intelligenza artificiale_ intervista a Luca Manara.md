---
title: Bug bounty e intelligenza artificiale: intervista a Luca Manara
url: https://www.ictsecuritymagazine.com/articoli/bug-bounty-intelligenza-artificiale-intervista-luca-manara-unguess/
source: ICT Security Magazine
date: 2026-12-15
fetch_date: 2026-12-16T13:05:22.914856
---

# Bug bounty e intelligenza artificiale: intervista a Luca Manara

[Salta al contenuto](#main)

[![ICT Security Magazine](https://www.ictsecuritymagazine.com/wp-content/uploads/logo-ict-security-trasparente-1.webp)](https://www.ictsecuritymagazine.com/)

Cerca nel magazine

* Argomenti

  [Cyber Security: tutti gli articoli 1.390 articoli](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)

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

[Ethical Hacking](https://www.ictsecuritymagazine.com/argomenti/ethical-hacking/) · [Intelligenza Artificiale](https://www.ictsecuritymagazine.com/argomenti/intelligenza-artificiale/) · [Cyber Security](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)

# Bug bounty e intelligenza artificiale: intervista a Luca Manara

Intervista a Luca Manara, President & Executive Chairman di UNGUESS: come l’AI cambia il bug bounty, il lavoro dell’ethical hacker, le metriche dei CISO e gli obblighi del CRA.

A cura di:[Redazione](https://www.ictsecuritymagazine.com/author/redazione/)  Ore Pubblicato il15 Dicembre 202616 Dicembre 2026  Condividi

![Bug bounty e intelligenza artificiale: intervista a Luca Manara, President & Executive Chairman di UNGUESS: Linoleografia verde e crema: un bersaglio colpito al centro da una freccia arancio, mentre molte frecce uguali cadono intorno](https://www.ictsecuritymagazine.com/wp-content/uploads/bug-bounty-intelligenza-artificiale-intervista-luca-manara-copertina.webp)

In sintesi

* Nel bug bounty pesano ormai i duplicati e la mole di vulnerabilità vere da gestire, più delle segnalazioni inventate.
* Per HackerOne le segnalazioni valide ancora aperte sono cresciute del 131% dal 2024 al 2026, anche se il tempo di correzione è sceso da 135 a 62 giorni.
* Gli agenti AI autonomi vanno usati con perimetro tecnico, log non modificabili e approvazione umana per le azioni a impatto elevato.

*Il bug bounty cambia con l’intelligenza artificiale: le segnalazioni di vulnerabilità aumentano e la loro qualità è cresciuta in modo netto. Ne parliamo con Luca Manara, President & Executive Chairman di UNGUESS. L’intervista tocca il debito di esposizione che cresce nelle code di correzione, il ruolo dell’ethical hacker e la sua formazione, le metriche per i CISO, le evidenze richieste dal Cyber Resilience Act e i rischi degli agenti AI autonomi.*

## 1. In che modo la proliferazione di segnalazioni di scarsa qualità generate dall’AI sta compromettendo la sostenibilità dei programmi di bug bounty e quali strategie possono contrastare questo fenomeno?

Il fenomeno dell’AI slop è stato reale e per un periodo ha messo in crisi diversi programmi. Il caso più citato è quello di curl: il maintainer [Daniel Stenberg](https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/) ha raccontato che la quota di segnalazioni confermate, storicamente sopra il 15%, nel 2025 era scesa sotto il 5%, e a fine gennaio 2026 il progetto ha chiuso il proprio bug bounty per togliere l’incentivo economico alle segnalazioni inventate. Ma chi oggi descrive il problema solo in questi termini sta guardando la fotografia di un anno fa.

Negli ultimi mesi la qualità delle segnalazioni prodotte con l’AI è cresciuta in modo netto. Già a marzo [Greg Kroah-Hartman](https://www.theregister.com/2026/03/26/greg_kroahhartman_ai_kernel/), tra i principali maintainer del kernel Linux, osservava che nel giro di poche settimane si era passati dallo «slop» a report reali, e non solo nel kernel.

Il segnale più chiaro sono i numeri. Nel 2026 le CVE pubblicate hanno superato [quota 100.000](https://www.theregister.com/security/2026/11/13/this-years-bug-count-just-passed-100k/5309882) a metà novembre, più del doppio del totale dell’intero 2025. Jerry Gamblin, che analizza i dati del programma CVE, ha proposto un confronto che rende l’idea: per arrivare alle prime 100.000 CVE ci sono voluti diciotto anni e mezzo, dal 1999 al 2018, al ritmo di circa 15 al giorno; quest’anno sono bastati 322 giorni, a circa 310 al giorno. A inizio anno le previsioni centrali del [FIRST](https://www.itpro.com/security/cves-are-set-to-top-50-000-this-year-marking-a-record-high-heres-how-cisos-and-security-teams-can-prepare-for-a-looming-onslaught) si fermavano intorno a 59.000. La produzione di vulnerabilità ha superato la capacità dell’ecosistema di starle dietro.

E non si fatica solo a correggere: si fatica perfino a classificare. Il National Vulnerability Database del NIST, il riferimento su cui si appoggiano gran parte degli scanner e dei processi di vulnerability management, [dal 15 aprile 2026 ha rinunciato ad analizzare ogni CVE](https://www.nist.gov/news-events/news/2026/04/nist-updates-nvd-operations-address-record-cve-growth): arricchisce in via prioritaria solo quelle già sfruttate, quelle del software federale e quelle del software critico, e ha spostato nella categoria «Not Scheduled» tutte le voci arretrate pubblicate prima del 1° marzo 2026, [circa 29.000 secondo la Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-nist-nvd-enrichment-overhaul-20260429-csa/).

Le conseguenze sono concrete: senza la mappatura dei prodotti gli scanner sottostimano l’esposizione, e una regola come «correggere tutto ciò che supera 8 di CVSS» lascia fuori, senza che nessuno se ne accorga, circa tre quarti delle vulnerabilità dell’anno, secondo il [Cyber Strategy Institute](https://cyberstrategyinstitute.com/cve-state-of-risk-october-2026/). Lo stesso studio sintetizza così il quadro: il livello che assegna i nomi è cresciuto, quello dell’analisi no.

È qui che la sostenibilità dei programmi viene messa alla prova, ma in modo diverso da come si pensava. Il problema non è più separare il falso dal vero, bensì gestire una quantità di vero che nessuno aveva pianificato. A ...