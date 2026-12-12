---
title: LLMjacking: cos’è e quanto costa il furto di accesso AI
url: https://www.ictsecuritymagazine.com/articoli/llmjacking-furto-accesso-ai/
source: ICT Security Magazine
date: 2026-12-11
fetch_date: 2026-12-12T16:13:37.484771
---

# LLMjacking: cos’è e quanto costa il furto di accesso AI

[Salta al contenuto](#main)

[![ICT Security Magazine](https://www.ictsecuritymagazine.com/wp-content/uploads/logo-ict-security-trasparente-1.webp)](https://www.ictsecuritymagazine.com/)

Cerca nel magazine

* Argomenti

  [Cyber Security: tutti gli articoli 1.384 articoli](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)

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

[Cyber Crime](https://www.ictsecuritymagazine.com/argomenti/cyber-crime/) · [Intelligenza Artificiale](https://www.ictsecuritymagazine.com/argomenti/intelligenza-artificiale/)

# LLMjacking: cos’è e quanto costa il furto di accesso AI

LLMjacking, dai 46.080 dollari al giorno stimati nel 2024 al milione contato da Mandiant nel 2026: perché la perdita dipende da prezzo, quota e tempo, e come agire su ciascuno.

A cura di:[Redazione](https://www.ictsecuritymagazine.com/author/redazione/)  Ore Pubblicato il11 Dicembre 202610 Dicembre 2026  Condividi

![LLMjacking Contatore dei consumi in metallo con le cifre che girano, un morsetto arancione agganciato e una lunga striscia di scontrino](https://www.ictsecuritymagazine.com/wp-content/uploads/llmjacking-furto-accesso-ai-contatore-allaccio-abusivo.webp)

In sintesi

* Mandiant e GTIG riferiscono addebiti oltre i 100.000 dollari in un giorno e costi cumulati fino a un milione di dollari.
* In più incidenti i servizi LLM non erano attivi: li ha abilitati l'attaccante con le chiavi di accesso rubate.
* Quote per modello e tetti di spesa fissano in anticipo il massimo che un intruso può consumare.

In uno dei casi di LLMjacking indagati da Mandiant nel 2026, a tenere d’occhio la fattura era il ladro. Aveva sottoscritto contratti a consumo a nome della vittima, scelto i modelli più costosi e avviato flussi di richieste ad alto volume. Intanto controllava l’interfaccia di fatturazione del fornitore cloud, per seguire l’effetto economico delle proprie operazioni.

L’episodio compare nel [rapporto che Mandiant e il Google Threat Intelligence Group](https://cloud.google.com/blog/topics/threat-intelligence/llmjacking-monetizing-compromised-cloud-models) (GTIG) hanno pubblicato il 2 novembre 2026. L’LLMjacking è l’uso abusivo dei modelli linguistici (LLM) di un’organizzazione da parte di chi ne ha rubato le credenziali o ha trovato un servizio esposto. Il modello non viene manomesso e risponde come sempre; il conto arriva al titolare dell’account. Negli incidenti seguiti da Mandiant gli addebiti fraudolenti hanno superato i 100.000 dollari in un solo giorno. In alcune organizzazioni hanno raggiunto un milione di dollari prima della revoca dell’accesso.

Chi pratica l’LLMjacking ruba la capacità di spesa di un account cloud. Quanto riesce a sottrarre dipende dal prezzo dei modelli che può attivare, dalle quote concesse dal fornitore e dal tempo che passa prima della revoca. L’uso che l’azienda fa dell’intelligenza artificiale conta poco. Confronti e calcoli che sostengono questa lettura sono nostri, e come tali sono indicati.

## Che cos’è l’LLMjacking

[Il Sysdig Threat Research Team](https://sysdig.com/blog/llmjacking-stolen-cloud-credentials-used-in-new-ai-attack/) ha descritto l’attacco il 6 maggio 2024, in un’analisi firmata da Alessandro Brucato. Un sistema con una versione vulnerabile di Laravel (CVE-2021-3129) aveva ceduto le credenziali cloud dell’organizzazione. Uno script le provava su dieci servizi AI, da AWS Bedrock ad Azure, da OpenAI a GCP Vertex AI. L’obiettivo, secondo Sysdig, era vendere l’accesso ad altri criminali mentre il titolare dell’account pagava il conto.

Il nome ricalca quello di altri furti di risorse, il cryptojacking e il proxyjacking, come ricorda [Crystal Morin](https://www.sysdig.com/blog/llmjacking-from-emerging-threat-to-black-market-reality) in un’analisi pubblicata da Sysdig il 24 febbraio 2026. La parentela finisce presto. Mandiant e GTIG osservano che il cryptojacking consuma risorse in modo graduale, mentre l’LLMjacking produce picchi di addebiti nel giro di ore.

Il rapporto lo separa anche dall’abuso dei chatbot di assistenza clienti, indotti a compiti non previsti come scrivere codice. Nell’LLMjacking il bersaglio sta dietro l’interfaccia rivolta al pubblico, negli endpoint dei modelli raggiungibili da internet e nelle chiavi API valide.

### La stima del 2024 e la formula che la regge

Nel 2024 Sysdig non aveva una perdita da mostrare e ne calcolò una. Il modello Claude 2 su Bedrock costava in media 0,016 dollari ogni 1.000 token e la quota iniziale consentiva 500.000 token al minuto. Fanno otto dollari al minuto. Su ventiquattro ore e quattro regioni si arriva a 46.080 dollari al giorno.

Di quel conto è invecchiato il risultato, non la struttura. La spesa massima è il prodotto di tre fattori: il prezzo del modello, la quota concessa dal fornitore in ciascuna regione, il tempo. Nessuno dei tre misura l’uso che l’azienda fa davvero dei modelli. Brucato lo spiega con un’osservazione sugli incentivi. Uno sviluppatore cerca di consumare poco perché paga; chi attacca non ha la stessa ragione per farlo.

Sysdig indicava già allora un secondo costo. Chi satura le quote impedisce all’organizzazione di usare i propri modelli.

## Quanto costa l’LLMjacking: i numeri di Mandiant e GTIG

Due anni e mezzo dopo, i casi reali hanno superato l’ipotesi peggiore. I 100.000 dollari in un giorno riferiti da Mandiant e GTIG sono più del doppio dei 46.080 stimati da Sysdig; il confronto è nostro, tra un calcolo su un solo modello e incidenti diversi tra loro. Le organizzazioni colpite operano nei servizi finanziari, nel commercio al dettaglio, nella tecnologia e nei trasporti. Gli incidenti hanno coinvolto più fornitori cloud e più fornitori di modelli.

Il rapporto mostra come si arriva a quelle cifre, e ...