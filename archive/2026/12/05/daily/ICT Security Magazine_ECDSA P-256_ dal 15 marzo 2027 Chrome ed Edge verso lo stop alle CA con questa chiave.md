---
title: ECDSA P-256: dal 15 marzo 2027 Chrome ed Edge verso lo stop alle CA con questa chiave
url: https://www.ictsecuritymagazine.com/notizie/ecdsa-p-256-chrome-edge-ca-certificati-tls/
source: ICT Security Magazine
date: 2026-12-05
fetch_date: 2026-12-06T09:37:01.086614
---

# ECDSA P-256: dal 15 marzo 2027 Chrome ed Edge verso lo stop alle CA con questa chiave

[Salta al contenuto](#main)

[![ICT Security Magazine](https://www.ictsecuritymagazine.com/wp-content/uploads/logo-ict-security-trasparente-1.webp)](https://www.ictsecuritymagazine.com/)

Cerca nel magazine

* Argomenti

  [Cyber Security: tutti gli articoli 1.377 articoli](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)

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

[Cyber Security](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)

# ECDSA P-256: dal 15 marzo 2027 Chrome ed Edge verso lo stop alle CA con questa chiave

Dal 15 marzo 2027 Chrome ed Edge intendono smettere di fidarsi delle CA con chiavi ECDSA P-256 e mostrare un avviso a pagina intera. Cosa controllare su catene, PKI e WebView2.

A cura di:[Redazione](https://www.ictsecuritymagazine.com/author/redazione/)  Ore Pubblicato il5 Dicembre 20265 Dicembre 2026  Condividi

![ECDSA P-256: Tre targhe di certificato unite da una catena: le forbici tagliano la maglia prima della radice, che porta una curva ellittica](https://www.ictsecuritymagazine.com/wp-content/uploads/ecdsa-p-256-certificati-catena-tagliata.webp)

In sintesi

* Dal 15 marzo 2027 Chrome ed Edge intendono smettere di fidarsi delle CA con chiavi ECDSA P-256, anche se il certificato TLS è ancora valido.
* Google e Microsoft chiedono di controllare tutta la catena, scegliere una CA conforme a CNSA 1.0 e spostare le chiavi dei server da P-256.
* Per l'autenticazione post-quantistica i browser puntano sui Merkle Tree Certificates, attesi all'inizio del 2027 e ancora in bozza IETF.

*Il 3 e il 4 dicembre 2026 Google e Microsoft hanno indicato nel 15 marzo 2027 la data in cui Chrome ed Edge intendono smettere di fidarsi delle CA con chiavi ECDSA P-256. Un certificato TLS ancora valido può bastare a far comparire un avviso a pagina intera.*

Dal 15 marzo 2027 Chrome ed Edge intendono smettere di considerare attendibili le Certification Authority (CA) con chiavi ECDSA P-256. Il certificato di un sito può essere in regola, rinnovato da poco e con scadenza lontana: se la sua catena passa da una CA con quella chiave, i visitatori vedranno un avviso a pagina intera.

Google ha dato l’annuncio il 3 dicembre 2026 nel post [Keeping HTTPS Connections Safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/). Microsoft ha seguito il giorno dopo con [Post-quantum certificate changes coming to Microsoft Edge](https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/), che si apre richiamando l’avviso della NSA del 2 dicembre. Dall’annuncio di Google alla scadenza passano 102 giorni: il tempo per sapere quali catene contengono una CA P-256 e chi può sostituirle.

## ECDSA P-256 nelle catene di certificazione: cosa cambia il 15 marzo 2027

### La regola dei due browser

I due post dicono la stessa cosa con verbi prudenti: Chrome intende, Edge prevede di smettere di fidarsi delle chiavi ECDSA P-256 (secp256r1) nei certificati delle CA. Google indica la data come punto di partenza, Microsoft come termine entro cui la modifica sarà in vigore. Dopo quel giorno i siti la cui catena passa da una CA con quella chiave mostreranno l’avviso a pagina intera. Per restare raggiungibili serve un certificato sostitutivo emesso da una CA senza chiave P-256 e, secondo entrambi, possibilmente conforme a CNSA 1.0.

Gli annunci differiscono su due punti. Google dichiara di aver già informato tutte le CA che usano le chiavi interessate. Microsoft estende le modifiche alle applicazioni basate su WebView2 e chiede di controllare la chiave di ogni certificato CA della catena, root compresa: le intermedie rientrano quindi nel controllo insieme alla radice.

### La chiave della CA e quella del server

L’avviso di marzo dipende dalla chiave della CA. La chiave del certificato del sito riceve un trattamento a parte: Google incoraggia e Microsoft raccomanda con forza di spostarla fuori da ECDSA P-256, ma nessuno dei due la collega all’avviso. Chi ha una catena senza CA P-256 e una chiave server P-256 non incontra l’avviso di marzo, secondo gli annunci, e resta comunque destinatario del consiglio.

Il certificato del sito resta com’è. Cambia la policy con cui il browser giudica la catena.

## Il contesto: NSA, CNSA 1.0 e P-384

### L’avviso della NSA del 2 dicembre 2026

Il comunicato [NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) si rivolge a proprietari, operatori e fornitori dei National Security Systems. Chiede di accelerare subito la transizione alla crittografia post-quantistica. La NSA scrive che le aziende Frontier SI hanno comunicato al governo statunitense, in modo responsabile, scoperte recenti che incidono sulla sicurezza di alcuni sistemi crittografici in uso. Non dice quali. Aggiunge che gli avversari stanno già raccogliendo informazioni cifrate per decifrarle quando potranno.

Tra le azioni richieste ci sono l’inventario delle dipendenze crittografiche e i requisiti CNSA 2.0 negli acquisti. La NSA chiede anche sistemi con potenza di calcolo, memoria e capacità sufficienti per aggiornare gli algoritmi in futuro, cioè la crypto-agility. Il comunicato non fissa scadenze numeriche.

Google aveva già indicato il 2029 come orizzonte della propria migrazione. Lo scrivono Heather Adkins e Sophie Schmieg il 25 marzo 2026 in [Google’s timeline for PQC migration](https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/): la minaccia alla cifratura è attuale, per gli attacchi store-now-decrypt-later...