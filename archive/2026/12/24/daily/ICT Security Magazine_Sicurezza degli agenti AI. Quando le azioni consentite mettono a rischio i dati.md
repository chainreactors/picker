---
title: Sicurezza degli agenti AI. Quando le azioni consentite mettono a rischio i dati
url: https://www.ictsecuritymagazine.com/articoli/sicurezza-degli-agenti-ai-aarm-controllo-runtime/
source: ICT Security Magazine
date: 2026-12-24
fetch_date: 2026-12-25T08:19:06.976538
---

# Sicurezza degli agenti AI. Quando le azioni consentite mettono a rischio i dati

[Salta al contenuto](#main)

[![ICT Security Magazine](https://www.ictsecuritymagazine.com/wp-content/uploads/logo-ict-security-trasparente-1.webp)](https://www.ictsecuritymagazine.com/)

Cerca nel magazine

* Argomenti

  [Cyber Security: tutti gli articoli 1.397 articoli](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)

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

# Sicurezza degli agenti AI. Quando le azioni consentite mettono a rischio i dati

Dal Forum ICT Security 2026 l’intervento di Alberto Manfredi, presidente di CSA Italy: la specifica AARM, i cinque esiti possibili per ogni richiesta dell’agente e la ricevuta che documenta la decisione.

A cura di:[Redazione](https://www.ictsecuritymagazine.com/author/redazione/)  Ore Pubblicato il24 Dicembre 202623 Dicembre 2026  Condividi

![Sicurezza degli agenti AI Alberto Manfredi parla al leggio davanti al pannello con il logo del Forum ICT Security](https://www.ictsecuritymagazine.com/wp-content/uploads/alberto-manfredi-sicurezza-agenti-ai-aarm-forum-ict-security-2026.webp)

*Un agente AI ha il permesso di leggere il numero di una carta di credito e quello di inviare email. Può includere quel numero in un messaggio? Per decidere servono informazioni ulteriori, non solo l’elenco dei singoli permessi.*

Al [Forum ICT Security 2026](/notizie/forum-ict-security-2026-24a/), Alberto Manfredi, presidente di Cloud Security Alliance Italy, ha usato questo esempio per spiegare un limite dei controlli sui singoli servizi. Il database può autorizzare la lettura e il servizio di posta accettare l’invio senza che nessuno dei due sappia come l’agente abbia usato i dati appena acquisiti.

Per valutare l’invio occorre conoscere il destinatario, il contenuto del messaggio e lo scopo per cui l’utente ha affidato l’incarico all’agente. Una volta che il messaggio ha raggiunto il destinatario, il registro degli eventi aiuta a ricostruire l’accaduto, ma il dato è già uscito dal perimetro di controllo del mittente.

## Sicurezza degli agenti AI. Dove interviene la sicurezza *runtime*

Tra la richiesta dell’agente e l’esecuzione da parte del servizio di posta c’è un momento in cui è ancora possibile fermare l’invio. È qui che interviene la [specifica AARM](https://aarm.dev/spec) (Autonomous Action Runtime Management), un progetto della Cloud Security Alliance. AARM definisce i requisiti per controllare le azioni durante l’esecuzione di un compito, indipendentemente dal modello linguistico e dalla piattaforma utilizzati.

![Sicurezza degli agenti AI: Slide su AARM: intercetta le azioni, accumula il contesto, valuta regole e intento, decide e registra le ricevute. Forum ICT Security 2026, Alberto Manfredi, presidente di Cloud Security Alliance Italy](https://www.ictsecuritymagazine.com/wp-content/uploads/06_AARM_sicurezza_runtime-1-700x394.webp)

Le verifiche previste da AARM prima dell’esecuzione · Alberto Manfredi, Forum ICT Security 2026

## Come AARM distingue un’azione lecita da una rischiosa

Il controllo inizia dall’incarico assegnato all’agente. Il sistema ne conserva l’obiettivo insieme alle richieste dell’utente e alle operazioni già svolte nella sessione. Ogni volta che l’agente chiama uno strumento, il motore che applica le regole di sicurezza confronta la nuova richiesta con questa cronologia.

Manfredi illustra il ruolo del contesto anche nel caso opposto, quando una regola troppo ampia impedirebbe un intervento legittimo. Cancellare un database di produzione può essere vietato in ogni circostanza. La rimozione dei dati di prova può invece essere ammessa se l’utente l’ha richiesta esplicitamente e il sistema verifica che la destinazione sia davvero l’ambiente di test.

![Sicurezza degli agenti AI. Schema AARM: tra agente e strumenti, mediazione dell'azione, contesto, motore delle regole, decisione e ricevuta. Alberto Manfredi, Forum ICT Security 2026](https://www.ictsecuritymagazine.com/wp-content/uploads/08_AARM_architettura-1-700x394.webp)

Il controllo delle richieste tra l’agente e gli strumenti · Alberto Manfredi, Forum ICT Security 2026

## Cinque decisioni possibili prima di eseguire la richiesta

AARM prevede che il sistema possa autorizzare l’operazione così com’è (ALLOW), bloccarla (DENY) oppure consentirne una versione modificata in base alle regole applicabili (MODIFY). Gli altri due esiti chiariscono chi può sciogliere un dubbio e quali informazioni mancano.

Con STEP\_UP serve l’approvazione di una persona. Con DEFER la decisione resta in sospeso finché il sistema non dispone di ulteriori elementi. La distinzione conta, per esempio, quando un agente chiede di ruotare le credenziali fuori dalla finestra di manutenzione ordinaria, uno dei casi citati da Manfredi.

Se manca la conferma di una manutenzione straordinaria, il sistema può attendere che arrivi. Se la procedura richiede una deroga, spetta al responsabile autorizzarla.

## Dove collocare i controlli sulle azioni degli agenti AI

La prima verifica riguarda i percorsi attraverso cui l’agente può raggiungere gli strumenti. Un gateway può esaminare le chiamate dirette alle API, ma la sua efficacia dipende dalla copertura. Se parte delle operazioni segue un percorso privo di controlli, la cronologia della sessione risulta incompleta anche per le decisioni successive.

Manfredi confronta questa soluzione con i controlli integrati nel codice dell’agente, quelli offerti dal fornitore della piattaforma e il monitoraggio a livello di sistema operativo. Le tecniche si possono combinare. Osservare una chiamata di sistema, per esempio, rivela quale ...