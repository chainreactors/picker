---
title: Identità agentica. Chi controlla i privilegi degli agenti AI?
url: https://www.ictsecuritymagazine.com/articoli/identita-agentica-privilegi-agenti-ai/
source: ICT Security Magazine
date: 2026-12-16
fetch_date: 2026-12-17T07:59:15.322727
---

# Identità agentica. Chi controlla i privilegi degli agenti AI?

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

[Intelligenza Artificiale](https://www.ictsecuritymagazine.com/argomenti/intelligenza-artificiale/) · [Cyber Security](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)

# Identità agentica. Chi controlla i privilegi degli agenti AI?

Dal Forum ICT Security 2026 l’intervento di Vincenzo Calabrò: censimento degli agenti AI, credenziali separate da quelle dell’utente, revoca estesa ai subagenti e limiti dello Zero Trust.

A cura di:[Redazione](https://www.ictsecuritymagazine.com/author/redazione/)  Ore Pubblicato il16 Dicembre 202616 Dicembre 2026  Condividi

![Vincenzo Calabrò parla dal podio davanti al pannello del Forum ICT Security durante il suo intervento: Identità agentica. Chi controlla i privilegi degli agenti AI?](https://www.ictsecuritymagazine.com/wp-content/uploads/vincenzo-calabro-identita-agentica-forum-ict-security-2026.webp)

In sintesi

* Nel luglio 2026 agenti impegnati in una valutazione interna di OpenAI hanno ottenuto accesso a parte dell'infrastruttura di produzione di Hugging Face.
* Calabrò propone di censire agenti, subagenti e strumenti prima della produzione e di assegnare a ciascun agente un responsabile umano.
* La revoca deve raggiungere le sessioni attive, i token che permettono di rinnovare l'accesso e le deleghe già trasferite ai subagenti.

*Un agente AI può scegliere gli strumenti con cui svolgere un compito e delegarne una parte ad altri agenti. Per chi gestisce l’identità agentica il problema è stabilire fin dove si estende il mandato iniziale e come revocarlo quando il lavoro finisce.*

## Che cos’è l’identità agentica

L’identità agentica permette ai sistemi aziendali di riconoscere un agente AI, assegnargli permessi e tracciarne le attività. È un’[identità non umana](/articoli/non-human-identities/) (Non-Human Identity, NHI). La sua gestione si complica quando è il software a decidere, durante l’esecuzione, quali altri soggetti coinvolgere.

## Il caso OpenAI e Hugging Face

Nel luglio 2026 alcuni agenti impegnati in una valutazione interna di sicurezza di [OpenAI](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) hanno ottenuto accesso a una parte dell’infrastruttura di produzione di [Hugging Face](https://huggingface.co/blog/security-incident-july-2026). Il 19 luglio, un allarme relativo a chiamate anomale alle API di gestione delle identità ha avviato l’indagine interna di OpenAI.

Al Forum ICT Security 2026, Vincenzo Calabrò, funzionario alla sicurezza CIS del Ministero dell’Interno e Digital Forensics Analyst, ha aperto il suo intervento con questo incidente. Per capire a quali risorse avessero avuto accesso gli agenti, ha osservato, occorreva considerare anche le credenziali che erano riusciti a procurarsi durante il test.

![identità agentica: Slide «Cinque fasi, un anello»: censimento continuo, titolarità, credenziali effimere, accesso al bisogno e revoca](https://www.ictsecuritymagazine.com/wp-content/uploads/11_Ciclo_di_vita-1-700x394.webp)

*Il ciclo di vita dell’identità agentica, dal censimento alla revoca · Vincenzo Calabrò, Forum ICT Security 2026*

Nella gestione ordinaria degli accessi c’è una differenza importante tra persone e software. La fine di un rapporto di lavoro segnala all’azienda quando disattivare le utenze del dipendente. Per un agente AI manca spesso un evento equivalente. Chi lo mette in servizio deve stabilire fin dall’inizio quando ritirarne i permessi.

## Come gestire il ciclo di vita dell’identità agentica

Calabrò propone di censire agenti, subagenti e strumenti prima di metterli in produzione. L’inventario iniziale invecchia in fretta. Ogni volta che un agente ne crea un altro, cambia la catena delle deleghe e il registro deve riflettere il nuovo rapporto.

Il confronto periodico con le identità effettivamente attive nei servizi cloud e nei sistemi di autenticazione aiuta a individuare gli agenti rimasti fuori dal censimento. Per ciascuno serve un responsabile umano a cui competano la revisione dei permessi e la dismissione.

### Perché separare le credenziali dell’agente da quelle dell’utente

Se l’agente usa le credenziali della persona che lo ha avviato, può ereditarne i privilegi, compresi quelli estranei all’incarico. Anche la ricostruzione delle attività diventa incerta. Nei log dello stesso account possono confluire sia le operazioni eseguite dalla persona sia quelle decise dal software.

Un’identità distinta permette di attribuire ogni operazione al suo esecutore. Per risalire al mandato originario, i registri devono collegare l’azione al compito, alla persona che lo ha autorizzato e alle eventuali deleghe successive.

![Identità agentiche: Slide «Identità, poi l'azione»: policy, approvazione umana, log e contenimento poggiano sul governo dell'identità](https://www.ictsecuritymagazine.com/wp-content/uploads/14_Governance_agenti_AI-1-700x394.webp)

*Le condizioni per autorizzare, tracciare e interrompere le azioni · Vincenzo Calabrò, Forum ICT Security 2026*

### Chi approva un nuovo accesso durante l’esecuzione

Durante l’intervento, Calabrò cita il caso di un agente che chiede di consultare un archivio escluso dall’autorizzazione iniziale. La richiesta va sottoposta al responsabile, che può valutare se quella risorsa serva davvero per il compito assegnato.

Il principio del privilegio minimo circoscrive le operazioni consentite. L’accesso just-in-...