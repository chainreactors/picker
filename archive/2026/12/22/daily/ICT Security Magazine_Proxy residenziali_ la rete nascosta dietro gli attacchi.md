---
title: Proxy residenziali: la rete nascosta dietro gli attacchi
url: https://www.ictsecuritymagazine.com/articoli/proxy-residenziali-attacchi-informatici/
source: ICT Security Magazine
date: 2026-12-22
fetch_date: 2026-12-23T08:03:26.835962
---

# Proxy residenziali: la rete nascosta dietro gli attacchi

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

# Proxy residenziali: la rete nascosta dietro gli attacchi

Un indirizzo IP italiano può portare alla casa giusta e alla persona sbagliata: i casi SocksEscort e NetNut e i dati sull’Italia mostrano come le connessioni di casa finiscono in vendita.

A cura di:[Redazione](https://www.ictsecuritymagazine.com/author/redazione/)  Ore Pubblicato il22 Dicembre 202622 Dicembre 2026  Condividi

![Proxy residenziali: la rete nascosta dietro gli attacchi: Plastico notturno di una palazzina: dal router del soggiorno parte un filo luminoso su cui camminano figurine in fila](https://www.ictsecuritymagazine.com/wp-content/uploads/proxy-residenziali-palazzina-router-filo-luminoso.webp)

In sintesi

* Un proxy residenziale fa passare il traffico di estranei da un router, uno smartphone o una smart TV di casa, spesso all'insaputa del proprietario.
* In 67 giorni IPGeolocation.io ha contato 1.008.344 indirizzi IPv4 italiani nell'offerta di 57 fornitori di proxy residenziali e mobili.
* Il 2 luglio 2026 Google, con FBI e Lumen, è intervenuta contro NetNut, una rete stimata in almeno due milioni di dispositivi.

Il 4 marzo 2026 SocksEscort pubblicizzava **695 proxy residenziali in Italia**. A chi li prendeva a noleggio prometteva banda illimitata e indirizzi IP assenti da qualsiasi lista nera. Una settimana dopo, l’11 marzo, [Europol](https://www.europol.europa.eu/media-press/newsroom/news/europol-and-international-partners-disrupt-socksescort-proxy-service) e le forze di polizia di diversi Paesi hanno messo fuori uso il servizio con [Operation Lightning](/articoli/operation-power-off-europol/).

Nel comunicato del 12 marzo, [ripreso da Lexbase](https://www.lexbase.fr/article-juridique/132501900-depeches-demantelement-cyber-des-proxies-socksescort), la Procura di Parigi cita le cifre pubblicate sul sito di SocksEscort e ricostruisce il modo in cui il gestore si procurava le connessioni. Il malware AVrecon infettava i modem di privati e organizzazioni, trasformandoli in punti di passaggio per il traffico di estranei, all’insaputa dei proprietari.

Sulla stessa linea potevano così esserci due clienti. Uno pagava il canone al proprio operatore. L’altro pagava SocksEscort per presentarsi su Internet con l’indirizzo del primo.

## Come funzionano i proxy residenziali

Quando si visita un sito attraverso un proxy residenziale, la richiesta passa per un dispositivo collegato a una rete domestica. Può essere un router, uno smartphone o persino un televisore. Quel dispositivo fa da **nodo di uscita** perché apre la connessione verso il sito e inoltra la risposta a chi l’ha richiesta. Nei registri del sito compare l’indirizzo IP pubblico della linea di casa.

La possibilità di scegliere da dove collegarsi ha diversi impieghi legittimi. Un’azienda, per esempio, può verificare come appare una sua pubblicità all’estero o controllare la disponibilità di un servizio in un determinato mercato.

Chi ha rubato i dati di una carta di credito può sfruttare la stessa funzione per rendere più credibile un acquisto.

### Carte rubate e geolocalizzazione dei proxy

Su un server accessibile a chiunque, gli analisti di [Black Lotus Labs](https://www.lumen.com/blog/en-us/symbiotic-parasites-the-modern-proxy-ecosystem), il gruppo di ricerca di Lumen, hanno trovato un archivio con oltre duemila righe di dati rubati ai titolari di carte di credito, codici di sicurezza CVV compresi.

Accanto ai dati delle vittime c’erano cartelle dedicate ai singoli servizi di proxy. Al loro interno, programmi per verificare la posizione geografica degli indirizzi IP e il rischio di frode che i sistemi di controllo attribuivano a ciascuno.

Chi gestiva l’archivio operava dal Vietnam. Per le carte statunitensi selezionava gli indirizzi in base al singolo Stato, arrivando a raccogliere informazioni sulla città di provenienza della connessione. Nell’esempio proposto da Lumen, per una frode in Texas avrebbe privilegiato una connessione texana.

La scelta dell’indirizzo IP faceva parte della preparazione della frode, insieme alla verifica della validità della carta e alla raccolta delle informazioni personali del titolare.

Nel caso di SocksEscort, il [Dipartimento di Giustizia degli Stati Uniti](https://www.justice.gov/usao-edca/pr/authorities-dismantle-global-malicious-proxy-service-deployed-malware-and-defrauded) ha documentato l’uso dei proxy per prendere il controllo di conti bancari e di conti in criptovalute, oltre che per presentare false richieste di indennità di disoccupazione. Le frodi hanno provocato perdite per milioni di dollari negli Stati Uniti.

## Come un’app di streaming trasforma la TV in un proxy

Per entrare nella disponibilità di una connessione domestica, i gestori delle reti di proxy possono sfruttare le vulnerabilità di un router oppure affidarsi al software che gli utenti installano volontariamente sui propri dispositivi.

Su smart TV e apparecchi per lo streaming, il programma che inoltra il traffico di estranei può arrivare insieme a un’applicazione o essere già presente al momento dell’acquisto.

I gestori di **IPIDEA**, la rete [colpita da Google il 28 gennaio 2026](https://cloud.google.com/blog/topics/threat-intelligence/disrupting-largest-residentia...