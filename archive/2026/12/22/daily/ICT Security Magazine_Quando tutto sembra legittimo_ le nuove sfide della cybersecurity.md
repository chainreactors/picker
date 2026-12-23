---
title: Quando tutto sembra legittimo: le nuove sfide della cybersecurity
url: https://www.ictsecuritymagazine.com/articoli/business-email-compromise-attacco-senza-malware/
source: ICT Security Magazine
date: 2026-12-22
fetch_date: 2026-12-23T08:03:25.752346
---

# Quando tutto sembra legittimo: le nuove sfide della cybersecurity

[Salta al contenuto](#main)

[![ICT Security Magazine](https://www.ictsecuritymagazine.com/wp-content/uploads/logo-ict-security-trasparente-1.webp)](https://www.ictsecuritymagazine.com/)

Cerca nel magazine

* Argomenti

  [Cyber Security: tutti gli articoli 1.395 articoli](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)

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

[Cyber Crime](https://www.ictsecuritymagazine.com/argomenti/cyber-crime/) · [Cyber Security](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)

# Quando tutto sembra legittimo: le nuove sfide della cybersecurity

Dal Forum ICT Security 2026 l’intervento di Gianluca Todaro di Axitea: una frode da 90.000 euro senza malware, il parallelo con Volt Typhoon, l’hardening e le identità non umane da censire.

A cura di:[Redazione](https://www.ictsecuritymagazine.com/author/redazione/)  Ore Pubblicato il22 Dicembre 202622 Dicembre 2026  Condividi

![Business Email Compromise intervento di Gianluca Todaro (Axitea) al Forum ICT Security 2026](https://www.ictsecuritymagazine.com/wp-content/uploads/DSC_8635-1-scaled.webp)

In sintesi

* Una Business Email Compromise è costata 90.000 euro a un'azienda manifatturiera del Nord Italia e nessun sistema di sicurezza ha segnalato nulla.
* Per Todaro il truffatore del bonifico e Volt Typhoon passano inosservati per la stessa ragione: non installano nulla nei sistemi della vittima.
* La difesa indicata è l'hardening: meno accessi e privilegi, rete segmentata e due firme per modificare l'IBAN di un fornitore.

*Una Business Email Compromise da 90.000 euro, senza malware e senza allarmi. Al Forum ICT Security 2026 Gianluca Todaro (Axitea) ha spiegato perché gli strumenti di difesa non l’hanno vista.*

La Business Email Compromise è la frode in cui un attaccante sfrutta una casella di posta aziendale compromessa per dirottare un pagamento. A un’azienda manifatturiera del Nord Italia è costata 90.000 euro, e nessun sistema di sicurezza ha segnalato nulla. Gianluca Todaro, Cyber SOC Manager di Axitea, ha costruito su questo incidente il suo intervento al [Forum ICT Security 2026](/notizie/forum-ict-security-2026-24a/) di Roma.

In due giornate dominate da *prompt injection*, Shadow AI e protocollo MCP, Todaro ha portato un caso in cui nessuna di queste tecniche compare. La sua tesi è che il truffatore del bonifico e il gruppo che si insedia per anni in un’infrastruttura critica passino inosservati per la stessa ragione: non installano nulla nei sistemi della vittima.

## Come funziona una Business Email Compromise: il caso

L’azienda colpita ha un centinaio di dipendenti e un fornitore con cui lavora da anni. Un giorno l’ufficio amministrativo riceve da quel fornitore una fattura con nuove coordinate bancarie e la paga. Qualche settimana più tardi il fornitore chiede notizie di un pagamento che non ha mai ricevuto.

### Quattro passaggi approvati dai controlli

Todaro ha ricostruito l’attacco accostando a ogni mossa ciò che i sistemi di difesa hanno registrato.

L’attaccante è entrato nella casella di posta con credenziali autentiche, comprate o recuperate da una violazione precedente, e il sistema di autenticazione ha visto un accesso regolare. Per circa tre settimane ha letto i messaggi fino a individuare la conversazione sui pagamenti. Agli strumenti di monitoraggio è apparso come un utente che consulta la propria posta.

L’email con la fattura è partita dal dominio reale del fornitore, dentro uno scambio già in corso, e ha superato le verifiche SPF e DKIM. Nemmeno il PDF allegato conteneva codice malevolo: riproduceva le fatture precedenti e cambiava soltanto l’IBAN.

![Slide Axitea sulla Business Email Compromise: quattro eventi, dalle credenziali valide all'IBAN modificato, tutti consentiti](https://www.ictsecuritymagazine.com/wp-content/uploads/business-email-compromise-quattro-eventi-zero-allarmi-700x394.webp)

*Il caso di Business Email Compromise ricostruito evento per evento · Gianluca Todaro, Forum ICT Security 2026*

Antispam, autenticazione e analisi degli allegati hanno dunque funzionato come previsto. Ognuno ha esaminato una singola azione e l’ha giudicata lecita, mentre la frode stava nella loro sequenza.

Il relatore ha precisato che non si tratta di un episodio isolato. Axitea gestisce un SOC per centinaia di organizzazioni e incontra spesso incidenti costruiti allo stesso modo. Todaro ha richiamato anche il Rapporto Clusit, che per phishing e social engineering registra una crescita superiore al 60%.

## Dalla Business Email Compromise a Volt Typhoon

Lo stesso schema, secondo Todaro, regge anche attacchi di ben altra portata. L’esempio scelto è Volt Typhoon, il gruppo a cui le [agenzie statunitensi](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-038a) attribuiscono la compromissione di reti di infrastrutture critiche nei settori dell’energia, dell’acqua e dei trasporti. Il suo scopo è rimanere all’interno per anni, così da poter interrompere un servizio quando una crisi lo renderà conveniente.

Per riuscirci adotta una tecnica chiamata *living off the land*, che consiste nell’operare con PowerShell, WMI e gli altri strumenti usati ogni giorno dagli amministratori di sistema.

![Slide Axitea: Business Email Compromise e Volt Typhoon a confronto, credenziali valide e nessun payload in entrambi](https://www.ictsecuritymagazine.com/wp-content/uploads/business-email-compromise-volt-typhoon-confronto.webp)

Il truffatore e l’attore statale a confronto, fase per fase · Gianluca Todaro, Forum ICT Security 2026

Il truffatore agisce per qualche settimana e punta a un bonifico, mentre l’attore statale resta per anni e mira a un impianto. Entrambi, però, evitano di introdurre codice dall’esterno, e per...