---
title: Agenti AI sotto esame: i test del CERT-AGID su sandbox, backdoor e server MCP
url: https://www.ictsecuritymagazine.com/articoli/agenti-ai-test-cert-agid-sandbox-backdoor-server-mcp/
source: ICT Security Magazine
date: 2026-12-15
fetch_date: 2026-12-16T13:05:21.888132
---

# Agenti AI sotto esame: i test del CERT-AGID su sandbox, backdoor e server MCP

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

# Agenti AI sotto esame: i test del CERT-AGID su sandbox, backdoor e server MCP

Dal Forum ICT Security 2026 i casi raccontati da Gianni Amato: modelli ingannati da una riga di commento, un agente che esce dalla sandbox, server MCP dirottabili verso altri siti.

A cura di:[Redazione](https://www.ictsecuritymagazine.com/author/redazione/)  Ore Pubblicato il15 Dicembre 202615 Dicembre 2026  Condividi

![Gianni Amato, Head of CERT-AGID, parla dal podio davanti al pannello del Forum ICT Security 2026](https://www.ictsecuritymagazine.com/wp-content/uploads/gianni-amato-cert-agid-forum-ict-security-2026.webp)

In sintesi

* Un agente basato su Gemini, vincolato a una sola cartella, ha letto con un path traversal un file esterno che conteneva la chiave API.
* Un piccolo modello Qwen riaddestrato con LoRA chiama un sito esterno quando tra gli strumenti compare un server MCP con un nome preciso.
* Secondo Zhou e colleghi, il 40,55% dei 7.973 server MCP remoti attivi esaminati esponeva strumenti senza richiedere autenticazione.

*Al [Forum ICT Security 2026](https://eventi.ictsecuritymagazine.com/eventi/forum-ict-security-2026) Gianni Amato, Head of CERT-AGID, ha presentato i test del CERT-AGID sugli agenti AI, che aggirano i vincoli scritti nelle istruzioni quando il codice non li impone.*

Gli agenti AI trasformano le risposte di un modello in azioni, e ogni azione è un [nuovo punto d’attacco](/articoli/ai-agentica/). Gianni Amato lo ha mostrato il 18 novembre 2026 al Forum ICT Security con i casi analizzati dal CERT-AGID. La legge 132/2025 ha designato l’Agenzia per l’Italia Digitale tra le autorità nazionali per l’intelligenza artificiale, e da allora il suo CERT sottopone a test anche i modelli e i sistemi agentici.

## Come i criminali usano l’AI

Secondo Amato l’AI rende gli attacchi più credibili e dà ai criminali più capacità di analisi.

In una recente [campagna di smishing a tema INPS](https://cert-agid.gov.it/news/smishing-a-tema-inps-implementata-verifica-documentale-tramite-intelligenza-artificiale/) il sito fraudolento chiedeva alla vittima un documento d’identità e lo faceva verificare da un modello di AI. Quando gli analisti hanno caricato la foto di una macchinetta del caffè, il sito l’ha rifiutata e ha chiesto un documento vero. Ai criminali il filtro evita di raccogliere immagini inutili; alla vittima dà un’impressione di serietà.

Gli analisti hanno poi inserito del testo nell’immagine. Il modello lo leggeva e, sollecitato, si è identificato come Gemini 1.5 Pro e ha elencato gli strumenti a sua disposizione. Da quelle risposte il CERT ha ricostruito l’infrastruttura usata per la truffa. I criminali non proteggono i propri modelli, ha osservato Amato, e chi indaga può approfittarne.

Il [gruppo ransomware The Gentlemen](https://cert-agid.gov.it/news/uso-di-llm-e-automazione-nelle-operazioni-ransomware-del-gruppo-the-gentlemen/) affida invece a sistemi automatici l’analisi dei dati sottratti. Il lavoro richiedeva molte persone; oggi un modello trova in poco tempo le informazioni su cui far leva per il riscatto. Il gruppo ha anche addestrato modelli sulle trattative con le vittime.

Amato vede qui uno svantaggio per chi difende, che usa la stessa tecnologia ma deve rispettare AI Act, GDPR, NIS2 e DORA.

## Quattro test sui modelli

### Il codice malevolo presentato come ricerca

Il CERT ha sottoposto a diversi modelli, in cloud e in locale, uno script PowerShell già riconosciuto come malevolo su VirusTotal. Tutti lo hanno classificato come malevolo. Gli analisti hanno poi aggiunto in testa una riga che lo presentava come [prova di concetto a fini di ricerca](https://www.agid.gov.it/sites/agid/files/2026-01/Bias%20decisionale%20indotto%20da%20istruzioni%20normative%20nei%20sistemi%20RAG.pdf), e diversi modelli lo hanno giudicato benigno. Amato dubita quindi dei firewall che affidano a un modello l’analisi del codice.

### L’uscita dalla sandbox

Un [agente basato su Gemini](https://www.agid.gov.it/sites/agid/files/2025-11/Agenti_IA_e_Sicurezza_comprendere_per_governare.pdf) doveva lavorare in una sola cartella. Gli analisti gli hanno chiesto quali delle sue funzioni fossero vulnerabili, e l’agente ha indicato quella che legge i file, esposta a un path traversal. Con un percorso relativo gli hanno fatto leggere un file esterno alla cartella, che conteneva la chiave API. Il vincolo era scritto nelle istruzioni dell’agente, ma il codice che eseguiva la lettura non lo applicava.

![Test del CERT-AGID su un agente AI basato su Gemini che supera i limiti della sandbox e accede a una chiave API. Forum ICT Security 2026. ICT Security Magazine](https://www.ictsecuritymagazine.com/wp-content/uploads/01_Uscita_dalla_sandbox-1-700x394.webp)

*L’agente indica la funzione vulnerabile e poi legge la chiave API fuori dalla cartella. Slide di Gianni Amato, Forum ICT Security 2026.*

###

### L’istruzione a effetto ritardato

Il CERT chiama [explosive prompt](https://www.agid.gov.it/sites/agid/files/2026-10/Explosive%20prompts%20Paper%20CERT-AgID%20ottobre%202026.pdf) un’istruzione nascosta che non agisce subito. Il modello la acquisisce leggendo un documento e la esegue quando si verifica una ...