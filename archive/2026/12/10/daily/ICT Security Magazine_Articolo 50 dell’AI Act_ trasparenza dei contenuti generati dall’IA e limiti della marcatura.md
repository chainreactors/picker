---
title: Articolo 50 dell’AI Act: trasparenza dei contenuti generati dall’IA e limiti della marcatura
url: https://www.ictsecuritymagazine.com/articoli/articolo-50-ai-act-trasparenza-contenuti-generati-limiti-marcatura/
source: ICT Security Magazine
date: 2026-12-10
fetch_date: 2026-12-11T17:21:18.370532
---

# Articolo 50 dell’AI Act: trasparenza dei contenuti generati dall’IA e limiti della marcatura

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

[Cyber Law](https://www.ictsecuritymagazine.com/argomenti/cyber-law/) · [Intelligenza Artificiale](https://www.ictsecuritymagazine.com/argomenti/intelligenza-artificiale/)

# Articolo 50 dell’AI Act: trasparenza dei contenuti generati dall’IA e limiti della marcatura

Che cosa prevede l’articolo 50 dell’AI Act, che cosa chiede il codice di buone pratiche e perché la marcatura da sola non basta a difendere dai deepfake lungo la filiera.

A cura di:[Patrick Cioni](https://www.ictsecuritymagazine.com/author/patrick-cioni/)  Ore Pubblicato il10 Dicembre 20264 Dicembre 2026  Condividi

![Articolo 50 dell'AI Act: Tre lastre di vetro in fila con la stessa filigrana ambra che si attenua fino a quasi sparire dalla prima all'ultima](https://www.ictsecuritymagazine.com/wp-content/uploads/articolo-50-ai-act-marcatura-contenuti-copertina-1.webp)

In sintesi

* Dal 2 agosto 2026 l'articolo 50 dell'AI Act impone di marcare i contenuti generati dall'IA e di dichiarare i deepfake.
* Secondo l'autore la marcatura non è un controllo affidabile da sola: può andare persa lungo la filiera, essere rimossa o falsificata.
* La violazione dell'articolo 50 è punita con sanzioni fino a 15 milioni di euro o, se superiore, al 3% del fatturato mondiale annuo.

*L’articolo 50 dell’AI Act impone di marcare i contenuti generati dall’IA, ma la marcatura può andare persa lungo la filiera, essere rimossa o falsificata.*

Dal 2 agosto 2026 si applica l’[articolo 50 dell’AI Act](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50), il Regolamento (UE) 2024/1689, che disciplina la trasparenza dei contenuti generati dall’intelligenza artificiale. La norma divide il compito in due momenti. Il fornitore del sistema marca l’output in un formato leggibile da macchina; il deployer che pubblica un deepfake o un testo di interesse pubblico lo dichiara alle persone. Fra i due momenti c’è però una catena di lavorazione di cui la norma non si occupa: ritocco, esportazione, compressione, caricamento su un CMS o su una piattaforma. Lì la marcatura applicata dal fornitore può andare persa senza che nessuno se ne accorga, oppure essere rimossa o falsificata da chi ha interesse a farlo.

Il [codice di buone pratiche della Commissione](https://digital-strategy.ec.europa.eu/en/policies/code-practice-ai-generated-content) sulla trasparenza dei contenuti generati, arrivato alla versione finale il 10 giugno 2026, parte proprio da questi limiti e ci costruisce sopra requisiti di robustezza e di rilevamento. Dopo un riepilogo degli obblighi e delle date, questo contributo guarda alla marcatura dal punto di vista di chi si occupa di sicurezza, che ha buone ragioni per [non considerarla un controllo affidabile in sé](/notizie/deepfake-il-vero-che-possiamo-negare/).

## Articolo 50 dell’AI Act: obblighi e scadenze

Per l’AI Act è fornitore chi sviluppa o fa sviluppare il sistema e lo immette sul mercato o lo mette in servizio con il proprio nome o marchio; è deployer chi lo usa sotto la propria autorità, escluso l’uso personale non professionale.

Al fornitore spettano due obblighi: avvisare le persone che stanno interagendo con un’IA e marcare i contenuti generati in modo che siano rilevabili.

Al deployer ne spettano altri due: informare chi è esposto a sistemi di riconoscimento delle emozioni o di categorizzazione biometrica, e dichiarare i deepfake e i testi generati pubblicati su questioni di interesse pubblico. L’obbligo è attenuato per le opere artistiche, satiriche o di finzione e non vale per i testi che passano per una revisione umana con un responsabile editoriale. Sono esclusi gli usi autorizzati per legge a fini di contrasto dei reati, salvo, per i chatbot, quelli aperti al pubblico per denunciarli.

Le informazioni vanno date in modo chiaro, al più tardi alla prima interazione o esposizione. Le [linee guida della Commissione](https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems) sull’art. 50, pubblicate il 20 luglio 2026 e oggi nella versione C(2026) 7702 final del 5 novembre 2026, precisano che per l’avviso di interazione un’informativa nei termini d’uso può integrare quella data nel contesto, ma non sostituirla (par. 38). Precisano anche che l’eccezione per l’interazione «evidente» va letta in modo restrittivo (par. 45). Può valere per un assistente di programmazione riservato a sviluppatori professionisti o per un assistente interno usato da personale formato, per esempio nel supporto IT o nella compliance. Non vale per i chatbot di assistenza clienti sulle piattaforme online.

Quanto alle date, il Digital Omnibus, [Regolamento (UE) 2026/1744](https://publications.europa.eu/resource/cellar/b459c07f-86fb-11f1-bf5e-01aa75ed71a1.0006.01/DOC_1), ha rinviato al 2 dicembre 2027 e al 2 agosto 2028 gli obblighi per i sistemi ad alto rischio, ma ha lasciato l’articolo 50 dell’AI Act al 2 agosto 2026. Ai sistemi generativi già sul mercato prima di quella data ha concesso tempo fino al 2 dicembre 2026 per la marcatura (art. 111, par. 4), termine ormai scaduto. Dallo stesso giorno si applicano due nuovi divieti, sui deepfake sessuali non consensuali e sul materiale pedopornografico generato, di cui [la rivista si è già occupata](/notizie/ai-act-2-dicembre-2026-divieto-nudification-watermarking/).

L’Omnibus ha anche cambiato lo statuto del codice ...