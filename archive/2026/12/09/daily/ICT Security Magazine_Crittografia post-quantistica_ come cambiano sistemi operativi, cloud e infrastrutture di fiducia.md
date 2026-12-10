---
title: Crittografia post-quantistica: come cambiano sistemi operativi, cloud e infrastrutture di fiducia
url: https://www.ictsecuritymagazine.com/articoli/crittografia-post-quantistica-infrastrutture-digitali/
source: ICT Security Magazine
date: 2026-12-09
fetch_date: 2026-12-10T16:07:35.072868
---

# Crittografia post-quantistica: come cambiano sistemi operativi, cloud e infrastrutture di fiducia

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

[Digital Transformation](https://www.ictsecuritymagazine.com/argomenti/digital-transformation/) · [Cyber Security](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)

# Crittografia post-quantistica: come cambiano sistemi operativi, cloud e infrastrutture di fiducia

A dicembre 2026 la crittografia post-quantistica è documentata in sistemi operativi, librerie, cloud e reti. Lo scambio di chiavi è più avanti di firme e avvio sicuro.

A cura di:[Redazione](https://www.ictsecuritymagazine.com/author/redazione/)  Ore Pubblicato il9 Dicembre 20269 Dicembre 2026  Condividi

![Crittografia post-quantistica: Atomo con orbite luminose e una serratura al posto del nucleo, sopra una piattaforma a reticolo](https://www.ictsecuritymagazine.com/wp-content/uploads/copertina.webp)

In sintesi

* La NSA ha chiesto il 2 dicembre di accelerare la migrazione; i produttori hanno pubblicato indicazioni e stati di avanzamento.
* Lo scambio di chiavi ibrido è documentato in più piattaforme; firme, certificati e Secure Boot hanno tempi più lunghi.
* Dal 15 marzo 2027 Chrome ed Edge intendono smettere di fidarsi delle CA con chiavi ECDSA P-256: servono nuove catene.

Il 2 dicembre 2026 la [National Security Agency](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ha chiesto ai proprietari, agli operatori e ai fornitori dei sistemi di sicurezza nazionale statunitensi di accelerare subito la transizione alla crittografia post-quantistica (PQC). Nei cinque giorni successivi Cisco, Let’s Encrypt, Fastly, Google Cloud, DigiCert, Cloudflare, AWS e Red Hat hanno pubblicato indicazioni o stati di avanzamento. Chrome ed Edge hanno indicato il 15 marzo 2027 come data da cui intendono smettere di fidarsi delle CA con chiavi ECDSA P-256.

L’articolo si basa sulla documentazione di produttori ed enti: funzioni, versioni e date sono quelle dichiarate, senza prove eseguite sulle piattaforme. Per ogni livello della catena, dal dispositivo al data center, distingue tra algoritmo disponibile, attivo per impostazione predefinita, negoziato, interoperabile con l’altra parte e validato. Le valutazioni della redazione stanno sotto il titolo «Lettura della redazione».

## Crittografia post-quantistica a dicembre 2026: l’accelerazione globale

Il comunicato della NSA richiama due fattori. Il primo è la raccolta: gli avversari accumulano già informazioni cifrate da decifrare quando le capacità saranno disponibili, scenario noto come harvest now, decrypt later. Il secondo è la segnalazione, con divulgazione responsabile, di scoperte di società che il comunicato chiama «Frontier SI»: scoperte che incidono sulla sicurezza di alcuni sistemi crittografici in uso. [Apple](https://support.apple.com/it-it/guide/security/secc7c82e533/web), [Microsoft](https://techcommunity.microsoft.com/blog/microsoft-security-blog/preparing-for-a-post-quantum-future-with-tls-in-windows/4572619) e [AWS](https://aws.amazon.com/it/blogs/security/using-ml-kem-keys-in-aws-kms-to-replace-rsa-encryption/) descrivono lo stesso scenario, che il nostro approfondimento sulla [raccolta oggi e decifratura domani](/articoli/harvest-now-decrypt-later-hndl/) tratta per esteso. Apple precisa che i computer quantistici con le capacità necessarie non esistono ancora, ma che chi dispone di molte risorse può già archiviare dati cifrati.

L’[advisory allegato](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF), «Immediate Actions to Push Toward Post-Quantum», elenca sei azioni ordinate dai risultati più rapidi e di più ampia portata: inventariare gli usi della crittografia; portare TLS alla versione 1.3 con profili approvati; predisporre CA e radici di fiducia; sostituire certificati, PKI e firme del codice; aggiornare software e firmware per abilitare la PQC; isolare i sistemi non aggiornabili e rilevare la crittografia debole residua. [Red Hat](https://access.redhat.com/kb/guidance-on-accelerated-post-quantum-migration) ricorda che i requisiti della suite CNSA 2.0, quella approvata per i sistemi di sicurezza nazionale, valgono specificamente per essi. [Fastly](https://www.fastly.com/blog/post-quantum-key-exchange-origins) osserva che la minaccia del traffico raccolto oggi riguarda tutti.

Le fonti si riferiscono a due algoritmi standardizzati dal NIST. Secondo [Oracle](https://blogs.oracle.com/java/post-quantum-cryptography-in-long-term-support-jdk-releases), ML-KEM (FIPS 203) è un meccanismo di stabilimento delle chiavi e ML-DSA (FIPS 204) un algoritmo di firma digitale. Il [NIST](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/Post_Quantum_Cryptography-Standardization) ha pubblicato i FIPS 203, 204 e 205 il 13 agosto 2024; il FIPS 206, per FALCON, è in sviluppo, e l’11 marzo 2025 ha scelto HQC per la standardizzazione.

[Cisco](https://blogs.cisco.com/security/ai-just-stress-tested-post-quantum-cryptography-dont-pause-accelerate) riferisce che il 30 novembre Anthropic ha pubblicato quattro studi su un algoritmo quantistico teorico che prende di mira la matematica di ML-KEM e ML-DSA. Il risultato, scrive Cisco, è emerso durante un ciclo di test con un nuovo modello Claude non ancora rilasciato. Per Cisco non è stato dimostrato alcun compromesso: alle dimensioni di ...