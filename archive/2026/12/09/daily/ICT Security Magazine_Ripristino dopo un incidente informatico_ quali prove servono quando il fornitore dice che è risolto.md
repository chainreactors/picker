---
title: Ripristino dopo un incidente informatico: quali prove servono quando il fornitore dice che è risolto
url: https://www.ictsecuritymagazine.com/articoli/ripristino-dopo-un-incidente-informatico-prove-fornitore/
source: ICT Security Magazine
date: 2026-12-09
fetch_date: 2026-12-10T16:07:35.969161
---

# Ripristino dopo un incidente informatico: quali prove servono quando il fornitore dice che è risolto

[Salta al contenuto](#main)

[![ICT Security Magazine](https://www.ictsecuritymagazine.com/wp-content/uploads/logo-ict-security-trasparente-1.webp)](https://www.ictsecuritymagazine.com/)

Cerca nel magazine

* Argomenti

  [Cyber Security: tutti gli articoli 1.382 articoli](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)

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

[Business Continuity](https://www.ictsecuritymagazine.com/argomenti/business-continuity/) · [Cyber Security](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)

# Ripristino dopo un incidente informatico: quali prove servono quando il fornitore dice che è risolto

Il ripristino dopo un incidente informatico non coincide con il via libera del fornitore: un caso simulato mostra le prove da chiedere per evitare accrediti doppi e pratiche già lavorate.

A cura di:[Roberto Russo](https://www.ictsecuritymagazine.com/author/roberto-russo/)  Ore Pubblicato il9 Dicembre 20269 Dicembre 2026  Condividi

![Ripristino dopo un incidente informatico: Disegno tecnico blu di una chiusa di canale: la paratoia è alzata di poco e passa un piccolo gruppo di barchette di carta](https://www.ictsecuritymagazine.com/wp-content/uploads/ripristino-dopo-un-incidente-informatico-copertina.webp)

*Il ripristino dopo un incidente informatico non coincide con il via libera del fornitore: un caso simulato mostra le prove da chiedere per evitare accrediti doppi.*

«Il portale è di nuovo online». Alle nove, da una piattaforma che gestisce i resi arriva il via libera del fornitore. Al servizio clienti vedono di nuovo le pratiche e chiedono di ricollegare il portale al gestionale. C’è un problema. Mentre l’integrazione era ferma, la contabilità ha emesso a mano alcune note di credito. Se alla riapertura un vecchio reso arriva di nuovo al gestionale, il cliente potrebbe vederselo accreditare due volte.

Si tratta di un caso simulato di ripristino dopo un incidente informatico. Il fornitore può confermare quello che vede nel portale. La persona che risponde degli accrediti in azienda deve capire che cosa partirà al primo scambio di dati. Prima di riaprire chiederei al fornitore fino a che punto ha recuperato i dati, quali eventi sono ancora in coda e se è cambiato qualcosa nel collegamento. Anche «non abbiamo ancora controllato la coda» è un’informazione che cambia la decisione.

## Il primo reso passa in prova

Nel gestionale scelgo un reso fittizio. Con un identificativo in comune, il servizio clienti può indicare la pratica nel portale e la contabilità trovare la registrazione prevista. La prova si svolge in [un ambiente di test separato](/business-continuity/backup-immutabile-ransomware/), con identità di prova e senza effetti sulla contabilità reale. Si ripresenta poi lo stesso evento. La contabilità deve trovare ancora una sola registrazione e il log dell’integrazione deve mostrare che cosa è successo al secondo invio.

### Dal test applicativo al collegamento in produzione

Questa prova riguarda il flusso applicativo. Sul collegamento in produzione, prima di aprirlo, chi gestisce gli accessi verifica quale identità userà l’integrazione e che cosa potrà fare. Chi segue l’integrazione controlla a quale servizio si collegherà il gestionale e se potrà seguire gli scambi dai log. Se durante l’incidente è stata [revocata una credenziale](/notizie/connectwise-cloud-backup-attacco-supply-chain/), la configurazione di rientro deve riflettere quel cambiamento. Una variazione del collegamento che il fornitore non sa spiegare lascia la riapertura sospesa.

## Le pratiche già lavorate

Il servizio clienti e la contabilità mettono a confronto la coda del portale con le pratiche gestite a mano durante il fermo. Dove trovano lo stesso reso sui due elenchi, verificano se la nota di credito è già stata emessa. Se non riescono ad abbinare una pratica con sufficiente certezza, la tengono fuori dal primo gruppo. Anche dopo un buon test sui duplicati resta da fare questo controllo. L’elaborazione a mano può essere avvenuta senza che il portale ne abbia traccia.

Nel [Cybersecurity Framework 2.0](https://doi.org/10.6028/NIST.CSWP.29), il NIST include fra gli esiti della [funzione Recover](/cyber-security/risposta-agli-incidenti-nist-800-61/) la verifica dell’integrità dei sistemi ripristinati e la conferma che i servizi funzionino. Indica anche di comunicare l’avanzamento ai referenti designati, dentro e fuori l’organizzazione. Nel nostro esempio di ripristino dopo un incidente informatico il fornitore indica il perimetro del ripristino e l’azienda controlla gli esiti che vedrebbe chi lavora un reso.

## Scheda per il ripristino

La scheda del ripristino dopo un incidente informatico elenca, per ogni controllo, il referente, ciò che resta agli atti e l’esito che blocca la riapertura.

* **Stato del portale.** Referente: referente del fornitore. Che cosa resta agli atti: risposta sul recupero dei dati, sulla coda e sulle modifiche al collegamento. Esito che blocca: il fornitore non riesce a delimitare ciò che è stato ripristinato.
* **Collegamento in produzione.** Referente: responsabili di identità e integrazione. Che cosa resta agli atti: identità attesa, permessi approvati, endpoint di destinazione e log disponibili. Esito che blocca: identità inattesa, permessi eccedenti o scambio privo di log.
* **Reso fittizio.** Referente: responsabile applicativo e contabilità. Che cosa resta agli atti: identificativo seguito fino alla nota di credito di prova. Una sola registrazione anche dopo la ripetizione. Esito che blocca: nota assente, doppia o associata alla pratica sbagliata.
* **Pratiche in coda.** Referente: servizio clienti e contabilità. Che cosa resta agli atti: elenco delle pratiche riconciliate e di ...