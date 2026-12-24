---
title: Gemello digitale e agenti AI: AgentTwin anticipa gli attacchi
url: https://www.ictsecuritymagazine.com/articoli/gemello-digitale-agenti-ai-agenttwin/
source: ICT Security Magazine
date: 2026-12-23
fetch_date: 2026-12-24T08:05:14.598785
---

# Gemello digitale e agenti AI: AgentTwin anticipa gli attacchi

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

# Gemello digitale e agenti AI: AgentTwin anticipa gli attacchi

Dal Forum ICT Security 2026 l’intervento di Vincenzo Sammartino dell’Università di Pisa: la sonda passiva NotLine, gli agenti LLM di AgentTwin e il passaggio dai percorsi simulati alle regole del SOC.

A cura di:[Redazione](https://www.ictsecuritymagazine.com/author/redazione/)  Ore Pubblicato il23 Dicembre 202623 Dicembre 2026  Condividi

![Gemello digitale e agenti AI: AgentTwin anticipa gli attacchi Vincenzo Sammartino parla al leggio davanti al pannello con il logo del Forum ICT Security](https://www.ictsecuritymagazine.com/wp-content/uploads/vincenzo-sammartino-gemello-digitale-agenttwin-forum-ict-security-2026.webp)

In sintesi

* AgentTwin affida ad agenti basati su modelli linguistici gli attacchi simulati sul gemello digitale della rete, senza toccare i sistemi in produzione.
* Secondo le sperimentazioni del gruppo di Pisa, gli agenti trovano il 34% di percorsi d'attacco in più rispetto alla migliore strategia fissa.
* Ogni percorso simulato corrisponde a tecniche MITRE ATT&CK e diventa per il SOC un'ipotesi di hunting, poi una regola di detection.

*Un gemello digitale della rete, attaccato da agenti AI al posto dei sistemi reali. Al Forum ICT Security 2026 Vincenzo Sammartino (Università di Pisa) ha presentato AgentTwin e il suo impiego nel SOC.*

Il gemello digitale di un’infrastruttura informatica, in inglese *digital twin*, è una copia software della rete su cui si possono simulare attacchi senza toccare i sistemi in produzione. Su questa base Vincenzo Sammartino, dottorando in Intelligenza Artificiale all’Università di Pisa, ha costruito AgentTwin, presentato al [Forum ICT Security 2026](/notizie/forum-ict-security-2026-24a/) di Roma. Nel sistema gli attacchi simulati sono condotti da agenti basati su modelli linguistici.

Il progetto è nato con il professor Fabrizio Baiardi, coordinatore del gruppo ICT Risk Assessment and Management dell’ateneo pisano e supervisore del dottorato di Sammartino, scomparso a ottobre. I due avrebbero dovuto presentarlo insieme, e il relatore ha dedicato l’intervento al suo ricordo.

## Che cos’è un gemello digitale per la sicurezza

Il modello descritto da Sammartino rappresenta l’infrastruttura, ICT oppure OT, come un grafo in cui i nodi sono i sistemi e gli archi le loro connessioni. È l’approccio su cui il gruppo di Pisa lavora da anni e che Baiardi aveva illustrato al Forum con il nome di [Security Twin](/articoli/security-twin-cybersec/).

### Le informazioni contenute nel gemello

Il grafo riunisce quattro tipi di dati: la topologia della rete, i servizi in esecuzione, le vulnerabilità note e gli utenti con i rispettivi privilegi. Di ogni servizio viene registrata anche la versione, dalla quale dipende l’associazione corretta con le vulnerabilità censite nel National Vulnerability Database.

### NotLine: il gemello costruito dal traffico di rete

I modelli di questo tipo partono in genere da un inventario dei dispositivi. Il gruppo pisano ricava invece le informazioni dal traffico, con uno strumento chiamato [NotLine](https://link.springer.com/article/10.1007/s11227-026-08454-0), da *non-intrusive pipeline*. È una sonda passiva che si collega a una porta SPAN dello switch, riceve una copia del traffico e non trasmette alcun pacchetto.

Poiché il contenuto delle comunicazioni è spesso cifrato, NotLine esamina soltanto i metadati. Dagli indirizzi IP e MAC e da parametri come il TTL riconosce i dispositivi e il loro sistema operativo. Nei dati presentati la sonda raggiunge il 99,9% dei dispositivi in sette giorni di monitoraggio, mentre per i restanti occorre una scansione attiva. Lo stesso strumento aggiorna il gemello quando la rete cambia.

## Perché attaccare il gemello digitale e non la rete reale

Un test di sicurezza sui sistemi veri occupa pochi giorni all’anno e interviene sulla produzione, che può risentirne. Tra un test e il successivo la rete si modifica e compaiono percorsi d’attacco che nessuno verifica.

La replica non pone questi vincoli. Gli attacchi si possono ripetere a piacere e ogni percorso individuato resta riproducibile, quindi verificabile.

 ![Gemello digitale e agenti AI: AgentTwin anticipa gli attacchi: Slide sul gemello digitale: l'agente avanza dal servizio web al database nella replica, mentre la produzione resta intatta](https://www.ictsecuritymagazine.com/wp-content/uploads/gemello-digitale-attacco-sulla-replica-700x394.webp)

L’attacco si svolge sulla replica, la produzione resta ferma · Vincenzo Sammartino, Forum ICT Security 2026

C’è poi una ragione che riguarda gli avversari. Chi attacca ricorre sempre più spesso a modelli linguistici open source privi di filtri, e il gruppo di ricerca impiega gli stessi modelli sulla replica per misurare fin dove arrivano.

## AgentTwin: agenti AI all’attacco del gemello digitale

### Ruoli, conoscenza e memoria

In AgentTwin il lavoro è diviso tra più agenti. La ricognizione iniziale, il movimento all’interno della rete e l’azione finale, ad esempio l’accesso a un database con credenziali rubate, sono affidati ad agenti diversi. Un orchestratore li coordina dal punto di ingresso fino all’obiettivo.
...