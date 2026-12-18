---
title: VMware vCenter sotto attacco: l’AI aiuta i criminali a compromettere il Single Sign-On
url: https://www.securityinfo.it/2026/12/16/vmware-vcenter-sotto-attacco-lai-aiuta-i-criminali-a-compromettere-il-single-sign-on/?utm_source=rss&utm_medium=rss&utm_campaign=vmware-vcenter-sotto-attacco-lai-aiuta-i-criminali-a-compromettere-il-single-sign-on
source: Over Security
date: 2026-12-17
fetch_date: 2026-12-18T07:28:21.469796
---

# VMware vCenter sotto attacco: l’AI aiuta i criminali a compromettere il Single Sign-On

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

## VMware vCenter : l’AI aiuta i criminali a compromettere il Single Sign-On

Dic 16, 2026  [Giancarlo Calzetta](https://www.securityinfo.it/author/giancarlo_security/ "Articoli scritti da Giancarlo Calzetta")
 [Attacchi](https://www.securityinfo.it/category/news/attachi/), [In evidenza](https://www.securityinfo.it/category/in-evidenza/), [News](https://www.securityinfo.it/category/news/), [RSS](https://www.securityinfo.it/category/rss/)
 [0](https://www.securityinfo.it/2026/12/16/vmware-vcenter-sotto-attacco-lai-aiuta-i-criminali-a-compromettere-il-single-sign-on/#respond)

---

**La vulnerabilità critica CVE-2026-123903 è stata sfruttata a soli cinque giorni dalla pubblicazione della patch. In 69 secondi, l’attaccante è riuscito a creare un account amministrativo e a sottrarre oltre 1.500 voci della directory SSO.**

È bastato meno di un secondo per ottenere privilegi amministrativi su un’istanza vulnerabile di VMware vCenter e poco più di un minuto per comprometterne il sistema di gestione delle identità. A ricostruire l’attacco, condotto con il supporto dell’intelligenza artificiale, sono stati i ricercatori di Hive Pro, che hanno documentato la compromissione di un’organizzazione giapponese.

La vulnerabilità, identificata come **CVE-2026-123903**, interessa il VMware Directory Service (vmdir) e permette di aggirare i meccanismi di autenticazione della piattaforma. Classificata con un punteggio CVSS di 9,8 su 10, è stata corretta da Broadcom il 24 novembre scorso. Il 15 dicembre, la CISA l’ha inserita nel catalogo delle vulnerabilità attivamente sfruttate (Known Exploited Vulnerabilities), imponendo alle agenzie federali statunitensi di intervenire entro il 18 dicembre.

![](https://www.securityinfo.it/wp-content/uploads/2026/12/La-chiave-estratta-dall’infrastruttura_secinfo-1024x576.png)

**L’intelligenza artificiale trasforma il proof of concept in uno strumento di attacco**

Uno degli aspetti più interessanti dell’incidente riguarda il ruolo degli agenti AI nella preparazione dell’exploit. Secondo la ricostruzione di Hive Pro, l’attaccante è partito da un proof of concept (PoC) pubblicato su GitHub, originariamente concepito per dimostrare l’esistenza della vulnerabilità senza apportare modifiche permanenti al sistema.

Con il supporto dell’intelligenza artificiale, il codice è stato rielaborato per consentire operazioni di compromissione persistente, eliminando i controlli di sicurezza e i meccanismi di ripristino previsti dagli autori del PoC.

Il caso evidenzia come **l’AI possa ridurre non soltanto il tempo necessario allo sviluppo degli exploit, ma anche quello che intercorre tra la pubblicazione di un codice dimostrativo e il suo impiego in un attacco reale**. L’identità dell’attaccante non è stata accertata.

**La compromissione del sistema di gestione delle identità**

La falla risiede nella gestione dello stato di autenticazione delle connessioni LDAP da parte del VMware Directory Service. In determinate circostanze, il servizio mantiene erroneamente i privilegi associati a un’identità amministrativa anche quando il tentativo di autenticazione viene respinto.

Nel caso analizzato dai ricercatori, il criminale ha creato un account amministrativo abusivo, denominato *Service Monitor*, ottenendo così una modalità di accesso indipendente dalla vulnerabilità e destinata a sopravvivere all’installazione della patch.

L’attaccante ha quindi acquisito oltre 1.500 voci della directory SSO, contenenti informazioni relative a utenti, gruppi, account di servizio, certificati, configurazioni dei provider di identità e chiavi di licenza.

**Il rischio di un attacco Golden SAML**

Particolarmente grave è il furto della chiave privata utilizzata dal Security Token Service (STS) per firmare i token SAML, oltre alla sottrazione della chiave master di Kerberos.

**Il possesso della chiave privata di firma SAML permette potenzialmente di impersonare qualsiasi utente di vCenter**, aggirando sia la richiesta della password sia l’autenticazione a più fattori, attraverso una tecnica conosciuta come Golden SAML.

I ricercatori hanno inoltre rilevato la sottrazione dei verificatori crittografici delle password di 28 account, che potrebbero essere sottoposti successivamente ad attacchi offline. Non sono state tuttavia osservate attività di falsificazione dei token SAML né compromissioni delle password attraverso i verificatori sottratti.

**Per mettere in sicurezza vCenter non basta installare la patch**

Broadcom ha corretto la vulnerabilità nelle versioni **vCenter 9.1.2, 9.0.2.0300 e 8.0 Update 3m**. Non sono disponibili workaround ufficiali. Per le installazioni della versione 7.0 coperte da un contratto di supporto esteso, il produttore invita a contattare direttamente l’assistenza.

L’installazione dell’aggiornamento, tuttavia, non elimina gli effetti di un’eventuale compromissione già avvenuta. Hive Pro raccomanda quindi alle organizzazioni che hanno avuto istanze vulnerabili esposte su Internet di verificare la presenza di account amministrativi non autorizzati, sostituire i certificati e le chiavi private utilizzati per la firma dei token SAML e procedere alla rotazione delle credenziali di vCenter ed ESXi. È inoltre opportuno effettuare un’analisi dei log alla ricerca di accessi anomali e limitare la raggiungibilità dei servizi di amministrazione alle reti dedicate.

L’incidente rappresenta un ulteriore esempio di come l’intelligenza artificiale stia comprimendo le finestre temporali a disposizione dei team di cybersecurity. Tecniche di attacco già note, combinate con la capacità degli agenti AI di adattare il codice e automatizzare le operazioni, consentono ai criminali di sfruttare con crescente rapidità le vulnerabilità appena rese pubbliche.

Condividi l'articolo

* [Tweet](https://twitter.com/share)

---

* [AI agentica](https://www.securityinfo.it/tag/ai...