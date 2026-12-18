---
title: Banche sudcoreane sotto attacco: il ruolo di ARTEX e dell’AI
url: https://www.securityinfo.it/2026/11/25/banche-sudcoreane-sotto-attacco-il-ruolo-di-artex-e-dellai/?utm_source=rss&utm_medium=rss&utm_campaign=banche-sudcoreane-sotto-attacco-il-ruolo-di-artex-e-dellai
source: Over Security
date: 2026-12-17
fetch_date: 2026-12-18T07:28:19.558967
---

# Banche sudcoreane sotto attacco: il ruolo di ARTEX e dell’AI

Aggiornamenti recenti Dicembre 16th, 2026 4:00 PM

* [Registrati](https://www.securityinfo.it/registrazione/)
* Login
* Filtro

# [![](https://securityinfo.it/wp-content/uploads/2016/08/LogoSquadrato_750px-1.jpg)](https://www.securityinfo.it)

### partner

[![In collaborazione con](https://www.securityinfo.it/wp-content/uploads/2025/06/Security_empty-1.jpg)](https://securityinfo.it/partner "partner")

### News Recenti

* [Transparency Center Initiative di Kaspersky Lab: cosa significa per l’Italia](https://www.securityinfo.it/2019/01/18/transparency-center-initiative-di-kaspersky-lab-cosa-significa-per-litalia/)
* [VMware vCenter : l’AI aiuta i criminali a compromettere il Single Sign-On](https://www.securityinfo.it/2026/12/16/vmware-vcenter-sotto-attacco-lai-aiuta-i-criminali-a-compromettere-il-single-sign-on/)
* [Banche sudcoreane sotto attacco: il ruolo di ARTEX e dell’AI](https://www.securityinfo.it/2026/11/25/banche-sudcoreane-sotto-attacco-il-ruolo-di-artex-e-dellai/)
* [PHP2Shell, gli attacchi precedono la patch: cosa cambia per i difensori](https://www.securityinfo.it/2026/10/28/php2shell-gli-attacchi-precedono-la-patch-cosa-cambia-per-i-difensori/)
* [PHP2Shell,milioni di siti Web a rischio e la disclosure diventa un caso](https://www.securityinfo.it/2026/10/23/php2shellrischio-milioni-di-siti-web-a-rischio-e-la-disclosure-diventa-un-caso/)
* [Midnight Mimosa, ancora malware Android installato prima dell’acquisto](https://www.securityinfo.it/2026/10/09/midnight-mimosa-ancora-malware-android-installato-prima-dellacquisto/)

* [Home](https://www.securityinfo.it)
* [News](https://www.securityinfo.it/category/news/)
* [Approfondimenti](https://www.securityinfo.it/category/approfondimenti/)
* [Opinioni](https://www.securityinfo.it/category/opinioni/)
* [Top Malware](https://www.securityinfo.it/top-malware-page/)
* [Minacce](https://www.securityinfo.it/category/minacce-2/)
* [Guide alla sicurezza](http://www.securityinfo.it/guide-alla-sicurezza/)
* [Podcast](https://www.securityinfo.it/podcast-page/)
* [Strumenti Utili](https://www.securityinfo.it/category/strumenti-utili/)

* Search for:

## Banche sudcoreane sotto attacco: il ruolo di ARTEX e dell’AI

Nov 25, 2026  [Giancarlo Calzetta](https://www.securityinfo.it/author/giancarlo_security/ "Articoli scritti da Giancarlo Calzetta")
 [Approfondimenti](https://www.securityinfo.it/category/approfondimenti/), [Attacchi](https://www.securityinfo.it/category/approfondimenti/attacchi/), [Attacchi](https://www.securityinfo.it/category/news/attachi/), [In evidenza](https://www.securityinfo.it/category/in-evidenza/), [News](https://www.securityinfo.it/category/news/), [RSS](https://www.securityinfo.it/category/rss/)
 [0](https://www.securityinfo.it/2026/11/25/banche-sudcoreane-sotto-attacco-il-ruolo-di-artex-e-dellai/#respond)

---

Un servizio per consultare lo stato delle richieste di prestito è diventato il punto d’ingresso per sottrarre i dati di migliaia di clienti di **Shinhan Bank**. Nello stesso periodo, altri istituti sudcoreani hanno subito intrusioni nei propri sistemi. L’analisi di CrowdStrike collega parte dell’attività all’impiego di **ARTEX**, uno strumento di penetration testing agentico, e di diversi modelli di intelligenza artificiale.

Il bilancio si è ampliato dopo la pubblicazione del rapporto: il **14 ottobre 2026**, le autorità hanno comunicato incidenti presso **16 società finanziarie**, con circa **100.000 record contenenti dati personali esposti**. Questo conteggio descrive l’insieme degli incidenti sotto indagine: non certifica che siano tutti opera dello stesso attaccante.

![](https://www.securityinfo.it/wp-content/uploads/2026/12/Pinguino-hacker-contro-le-banche-di-Seoul-1024x576.png)

**Shinhan: l’ingresso dal servizio per gli intermediari**

Il caso Shinhan offre la ricostruzione pubblica più dettagliata del percorso seguito dall’attaccante. Secondo quanto riferito dalla banca alla stampa sudcoreana, l’attività è iniziata nelle prime ore del **29 settembre** ed è proseguita fino al giorno successivo. L’istituto ha individuato l’attacco intorno alle 9:30 del 29 settembre e lo ha segnalato alle autorità il 30 settembre.

Il bersaglio era un servizio del sito mobile utilizzato dagli **intermediari che raccolgono richieste di prestito**, per verificare l’avanzamento delle pratiche dei propri clienti. L’accesso prevedeva una procedura semplificata, senza un certificato digitale separato. La banca ha spiegato che un soggetto esterno è riuscito ad accedere aggirando le verifiche di identità. Il dettaglio tecnico completo di questo aggiramento non è stato reso pubblico nei resoconti disponibili.

La ricostruzione di Yonhap descrive interrogazioni con valori variabili per individuare **identificativi validi dei clienti**, poi utilizzati per ottenere altre informazioni. SBS aggiunge che gli identificativi recuperati sarebbero stati impiegati in altre cinque o sei funzioni di consultazione semplificata della stessa banca, ampliando i dati estraibili. È questo il concatenamento documentato: **da una funzione vulnerabile ad altri servizi di interrogazione dell’istituto**.

Sono stati esposti dati relativi a circa **25.000 clienti**, inclusi nomi, numeri di telefono, redditi annui e limiti di finanziamento calcolati. Per una parte dei soggetti risultano coinvolti anche numeri identificativi nazionali e codici di identificazione online. Shinhan ha precisato che l’incidente riguardava questi servizi web e che le applicazioni bancarie utilizzate direttamente dai clienti non erano state compromesse.

**Come sono state coinvolte le altre banche**

Le comunicazioni successive hanno delineato un problema più ampio. Il **2 ottobre**, KB Kookmin Bank ha dichiarato la fuoriuscita di informazioni su **119 clienti**, attraverso un sistema mobile di supporto al lavoro dei dipendenti. Hana Bank ha comunicato l’esposizione dei dati di **89 clienti**, riconducendola all’accesso abusivo a un sistema per le attività commerciali svolte fuori sede.

Nei giorni seguenti sono emersi incidenti anche presso **BNK Busan Bank, Yegaram Savings Bank, Welcome Savings Bank e Hyundai Capital**. Il quadro iniziale comprendeva quindi banche commerciali, casse di risparmio e società di credito al consumo.

**Le fonti non documentano una propagazione dalla rete di Shinhan alle altre banche**, né consentono di stabilire con certezza quale istituto sia stato attaccato per primo. Descrivono accessi a sistemi distinti. CrowdStrike segnala sovrapposizioni fra gli indirizzi IP associati a diversi episodi, ma il comunicato ufficiale del 14 ottobre mantiene aperte le verifiche sui collegamenti, sull’eventuale autore comune e sull’impiego dell’AI nei singoli incidenti.

**Le tracce lasciate dall’attaccante raccontano il ruolo dell’AI**

Nel rapporto del **7 ottobre**, CrowdStrike descrive directory lasciate accessibili sull’infrastruttura dell’attaccante. Contenevano **cronologie di Claude Code, configurazioni di ARTEX e file di memoria**, che hanno permesso ai ricercatori di osservare parte dell’attività operativa.

ARTEX è uno strumento di penetration testing agentico. Nell’istanza analizzata utilizzava **DeepSeek v4.1-flash**; altre sessioni impiegavano **GLM-5.3 e Grok 4.6**. Nei log compaiono anche richieste su dove vendere informazioni sottratte in Corea e su gruppi Telegram dedicati alla compravendita di dati.

CrowdStrike valuta con **confidenza moderata** che l’autore sia di lingua cinese e motivato dal profitto. L’identità resta non confermata. Le evidenze sostengono l’uso dell’AI nell’operazione, ma non permettono di attribuire ogni passaggio degli attacchi a un’esecuzione autonoma dei modelli.

**Le conseguenze: dati esposti, servizi sospesi e rischio di frodi**

Shinhan ha bloccato indirizzi IP, sospeso i servizi interessati e introdotto nuove misure di sicurezza. Ha inoltre attivato strumenti per verificare l’eventuale coinvolgimento dei clienti e promesso il **risarcimento integrale dei danni riconducibili all’inci...