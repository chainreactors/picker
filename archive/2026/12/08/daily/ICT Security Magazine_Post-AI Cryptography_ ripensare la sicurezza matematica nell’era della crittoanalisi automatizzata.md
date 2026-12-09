---
title: Post-AI Cryptography: ripensare la sicurezza matematica nell’era della crittoanalisi automatizzata
url: https://www.ictsecuritymagazine.com/articoli/post-ai-cryptography/
source: ICT Security Magazine
date: 2026-12-08
fetch_date: 2026-12-09T13:51:24.555021
---

# Post-AI Cryptography: ripensare la sicurezza matematica nell’era della crittoanalisi automatizzata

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

[Intelligenza Artificiale](https://www.ictsecuritymagazine.com/argomenti/intelligenza-artificiale/) · [Cyber Security](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)

# Post-AI Cryptography: ripensare la sicurezza matematica nell’era della crittoanalisi automatizzata

La Post-AI Cryptography propone di misurare la sicurezza degli algoritmi anche in base alla velocità con cui l’IA scopre attacchi migliori: che cosa dimostra il preprint e che cosa resta aperto.

A cura di:[Redazione](https://www.ictsecuritymagazine.com/author/redazione/)  Ore Pubblicato il8 Dicembre 20269 Dicembre 2026  Condividi

![Post-AI Cryptography: Reticolo cristallino a maglie cubiche diviso da un piano speculare corallo, con una chiave d'ottone sospesa al centro](https://www.ictsecuritymagazine.com/wp-content/uploads/post-ai-cryptography-reticolo-chiave.webp)

In sintesi

* Un preprint del 1° dicembre 2026 propone la Post-AI Cryptography: valutare i sistemi crittografici contro avversari che usano l'IA per scoprire e mettere in opera nuovi attacchi.
* Gli autori definiscono il Cryptanalytic Discovery Gap, il Confidence Premium e il Discovery-Aware Security Level; il testo non è ancora sottoposto a revisione paritaria.
* I casi del 2026 citati sono HAWK, ritirato dal NIST il 29 luglio, e AES ridotto a sette round; AES completo e gli standard NIST post-quantistici non risultano colpiti.

La Post-AI Cryptography è il nome che un [preprint del 1° dicembre 2026](https://arxiv.org/abs/2612.00760) dà a un problema nuovo per chi valuta gli algoritmi. La sicurezza di un cifrario dipende dalla durezza del problema matematico sottostante e dalla velocità con cui si scoprono attacchi migliori. Finora quella velocità era bassa e dettata dai tempi umani. Gli autori, Ali Mohammadi Ruzbahani, Abbas Yazdinejad e Hadis Karimipour, delle università di Calgary e di Regina, sostengono che l’intelligenza artificiale ne faccia una variabile da misurare.

Il testo è un preprint, quindi non una pubblicazione sottoposta a revisione paritaria. Questo articolo non ripercorre i risultati già raccontati nella notizia su [HAWK e AES ridotto](/notizie/claude-crittanalisi-hawk-post-quantum/) né il rischio di conservazione dei dati cifrati, trattato nell’articolo su [Harvest Now Decrypt Later](/articoli/harvest-now-decrypt-later-hndl/).

## Che cos’è la Post-AI Cryptography

Il preprint la definisce come un paradigma di ricerca per progettare, valutare e gestire nel tempo i sistemi crittografici. L’avversario considerato usa l’intelligenza artificiale per scoprire, ottimizzare e rendere eseguibili nuovi metodi di crittoanalisi. La scoperta produce un’idea strutturale nuova, come una simmetria della chiave non sfruttata prima. L’ottimizzazione abbassa il costo di un attacco già noto. La messa in opera trasforma un attacco teorico in uno che gira su istanze reali.

Gli autori leggono il prefisso come in «post-quantistica»: una crittografia per un mondo in cui l’IA partecipa alla scoperta matematica. Non indica un’epoca successiva all’IA né una nuova classe di problemi resistenti all’IA. Il paradigma resta distinto dalla crittografia che protegge i sistemi di apprendimento automatico e dall’IA usata per controllare il software crittografico.

Il termine non nasce con questo preprint: il testo cita Kristin Lauter, che nel 2024 parlava di un’era «post-AI», e una nota della Cloud Security Alliance dell’ottobre 2026.

### Il rapporto con la crittografia post-quantistica

La crittografia post-quantistica chiede quali problemi restano difficili per un avversario dotato di computer quantistici. La Post-AI Cryptography chiede quanta fiducia meritino quelle risposte e con quale rapidità il settore possa reagire quando cambiano. Le due prospettive si sovrappongono: la seconda eredita il modello di calcolo della prima, quantistico compreso, e vi aggiunge la dinamica della scoperta.

La minaccia considerata è, nella post-quantistica, la potenza di calcolo quantistica e, nella Post-AI Cryptography, la velocità con cui si trovano attacchi migliori. La prima riguarda gli algoritmi che sostituiscono RSA ed ECC e dispone di standard NIST pubblicati. La seconda riguarda potenzialmente ogni famiglia crittografica ed è una proposta di ricerca.

## I fondamenti matematici della fiducia crittografica

Gli autori partono da una distinzione che di solito resta implicita. Un sistema poggia su un’assunzione di durezza, cioè sull’affermazione che un problema non ammetta algoritmi efficienti. Poggia anche sulla fiducia che la comunità ripone in quell’assunzione, e questa deriva quasi interamente dal fallimento di sforzi esperti nel trovare un attacco. I parametri concreti si scelgono sulla seconda base. Un insieme di parametri offre 128 bit di sicurezza quando il miglior attacco noto costa circa 2^128 operazioni, e l’aggettivo «noto» regge gran parte dell’affermazione.

### Sicurezza dimostrabile, stimata ed effettiva

La sicurezza dimostrabile non viene toccata dall’IA. Una riduzione valida contro ogni algoritmo probabilistico a tempo polinomiale copre anche gli algoritmi prodotti da un sistema di IA, e il preprint lo dimostra come proprietà del suo modello di avversario. Cambia il rapporto tra sicurezza stimata, ricavata dal miglior attacco pubblico, e sicurezza effettiva, quella dell’attacco ottimo che nessuno ha ancora trovato. Il cos...