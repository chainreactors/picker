---
title: Dalla gestione delle CVE al Continuous Threat Exposure Management (CTEM)
url: https://www.ictsecuritymagazine.com/articoli/cve-gestione-ctem/
source: ICT Security Magazine
date: 2026-12-04
fetch_date: 2026-12-05T10:02:43.293375
---

# Dalla gestione delle CVE al Continuous Threat Exposure Management (CTEM)

[Salta al contenuto](#main)

[![ICT Security Magazine](https://www.ictsecuritymagazine.com/wp-content/uploads/logo-ict-security-trasparente-1.webp)](https://www.ictsecuritymagazine.com/)

Cerca nel magazine

* Argomenti

  [Cyber Security: tutti gli articoli 1.374 articoli](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)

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

[Vulnerabilità](https://www.ictsecuritymagazine.com/argomenti/vulnerabilita/) · [Cyber Security](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)

# Dalla gestione delle CVE al Continuous Threat Exposure Management (CTEM)

Il CTEM sposta la misura della sicurezza dal numero di CVE corrette al tempo in cui un’esposizione resta sfruttabile: metriche, ruoli, matrice di priorità e un piano di 90 giorni, anche per le PMI.

A cura di:[Davide Scatto](https://www.ictsecuritymagazine.com/author/davide-scatto/)  Ore Pubblicato il4 Dicembre 20264 Dicembre 2026  Condividi

![Dalla gestione delle CVE al Continuous Threat Exposure Management (CTEM): Clessidra con sabbia ambra, armadio server aperto e braccio robotico che lo richiude, accanto a un ciclo di cinque fasi](https://www.ictsecuritymagazine.com/wp-content/uploads/ctem-finestra-di-esposizione-copertina.webp)

In sintesi

* Nel primo semestre 2026 l'ACN ha contato 37.032 nuove CVE, il 54% in più del 2025: conta quanto a lungo un'esposizione resta aperta.
* Il CTEM non è un prodotto da acquistare: è un ciclo di cinque fasi, da scoping a mobilization, sostenuto da responsabilità verificabili.
* Un programma in 90 giorni parte da un perimetro ristretto, con un responsabile per asset, SLA per classe di priorità e prima misura.

*Con le CVE in crescita del 54% e tempi di sfruttamento sempre più brevi, il CTEM sposta il parametro dal numero di vulnerabilità corrette alla durata delle esposizioni: dati ACN ed ENISA, metriche, responsabilità e un piano di 90 giorni.*

Per molto tempo la sicurezza informatica ha raccontato i propri progressi attraverso un indicatore apparentemente semplice: quante vulnerabilità erano state individuate e quante, di conseguenza, corrette. Quel parametro risulta tuttora fondamentale nella gestione della postura di sicurezza, ma nel 2026 non è più sufficiente a descrivere l’effettiva capacità di un’organizzazione di difendersi. Il flusso delle nuove CVE cresce infatti a un ritmo che rende sempre più difficile per i team esaminarle tutte con la stessa attenzione, mentre i modelli di intelligenza artificiale più avanzati comprimono l’intervallo tra l’individuazione di un difetto e la sua possibile trasformazione in un attacco. In questo scenario, per un CISO o un responsabile IT il punto non è più soltanto sapere quante vulnerabilità sono state corrette, ma capire per quanto tempo un’esposizione concreta rimane **presente**, raggiungibile e **sfruttabile** all’interno del **proprio ambiente**.

È proprio a questo cambio di prospettiva che risponde il **Continuous Threat Exposure Management (CTEM):** un approccio che mette in relazione scoperta, prioritizzazione, verifica e correzione all’interno di un ciclo continuo, sostenuto da responsabilità definite e verificabili. Partendo dai dati più recenti dell’Agenzia per la Cybersicurezza Nazionale (ACN) e dell’ENISA, l’articolo ricostruisce le ragioni che rendono necessario questo passaggio, esamina quanto il modello sia effettivamente adottato e delinea un percorso operativo applicabile anche alle PMI. L’analisi mantiene una distinzione importante sul piano delle fonti: i rapporti istituzionali descrivono le minacce osservate, mentre le survey di mercato, spesso commissionate da vendor, aiutano a comprendere percezioni e difficoltà operative, senza che i loro risultati possano essere considerati, da soli, una dimostrazione di rapporti causa-effetto.

## 1. Dalla scoperta all’exploit: un intervallo che si accorcia

Il primo elemento da considerare è la dimensione del fenomeno. Secondo l’Operational Summary dell’ACN, nel primo semestre 2026 sono state pubblicate 37.032 nuove CVE: il 54% in più rispetto alle 24.098 dello stesso periodo del 2025 e un valore nettamente superiore anche alle 25.319 registrate nel secondo semestre dello scorso anno. Di queste nuove vulnerabilità, 5.722 disponevano già di almeno un proof of concept e 69 risultavano attivamente sfruttate.

Secondo l’ACN, questa accelerazione è verosimilmente legata anche alla diffusione dei modelli di AI di frontiera, che stanno riducendo il tempo necessario per analizzare il codice, individuare vulnerabilità e generare proof of concept. Una dinamica analoga emerge dal documento che l’ENISA ha dedicato, nel luglio 2026, [alla cybersicurezza nell’era della frontier AI](https://www.enisa.europa.eu/sites/default/files/2026-07/ENISA%20view%20on%20cybersecurity%20in%20the%20frontier%20AI%20era_en_0.pdf): un’organizzazione citata nel rapporto è passata da circa 80 CVE nel primo trimestre 2025 a quasi 500 nello stesso periodo del 2026, arrivando poi a circa 500 segnalazioni al giorno dopo l’adozione di strumenti basati su questi modelli. Nella valutazione dell’Agenzia europea, la distanza tra la scoperta di una vulnerabilità e la sua weaponization tende ormai ad annullarsi; in alcuni casi, un exploit può essere disponibile entro quindici minuti dalla divulgazione.

Un esempio significativo di questa evoluzione è Claude Mythos Preview di Anthropic. Nell’aprile 2026 l’azienda ne ha pubblicato una valutazione delle capacità in ambito cybersecurity e ha avviato [Project Glasswing](https://www.anthropic.com/glasswing), mettendo queste capacità a disposizione di un gruppo ristretto di organizzazioni impegnate nella protezione di software critici. Il dato da cogliere, tuttavia, non è che l’intellig...