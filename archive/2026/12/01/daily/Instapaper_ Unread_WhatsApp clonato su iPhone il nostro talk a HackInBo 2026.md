---
title: WhatsApp clonato su iPhone il nostro talk a HackInBo 2026
url: https://www.forenser.it/whatsapp-clonato-iphone-hackinbo-2026/
source: Instapaper: Unread
date: 2026-12-01
fetch_date: 2026-12-02T23:31:52.889337
---

# WhatsApp clonato su iPhone il nostro talk a HackInBo 2026

Search for:

 Search

Menu

Close

* [Servizi](https://www.forenser.it/servizi-informatica-forense/)
* [Formazione](https://www.forenser.it/formazione/)
* [News](https://www.forenser.it/news/)
* [Staff](https://www.forenser.it/staff/)
* [Press](https://www.forenser.it/press/)
  + [Video e TV](https://www.forenser.it/press/video-tv/)
  + [Radio](https://www.forenser.it/press/radio/)
  + [Quotidiani e Periodici](https://www.forenser.it/press/quotidiani-e-periodici/)
* [Guide](https://www.forenser.it/category/guide/)
* [Contatti](https://www.forenser.it/contatti/)
  + [Cookie Policy](https://www.forenser.it/contatti/cookie-policy/)
  + [Privacy Policy](https://www.forenser.it/contatti/privacy-policy/)

Search for:

 Search

[![Forenser Srl](https://www.forenser.it/wp-content/uploads/forenser-digital-investigations.png)](https://www.forenser.it/)

[Forenser Srl](https://www.forenser.it/)

Studio Informatica Forense

* [Servizi](https://www.forenser.it/servizi-informatica-forense/)
* [Formazione](https://www.forenser.it/formazione/)
* [News](https://www.forenser.it/news/)
* [Staff](https://www.forenser.it/staff/)
* [Press](https://www.forenser.it/press/)
  + [Video e TV](https://www.forenser.it/press/video-tv/)
  + [Radio](https://www.forenser.it/press/radio/)
  + [Quotidiani e Periodici](https://www.forenser.it/press/quotidiani-e-periodici/)
* [Guide](https://www.forenser.it/category/guide/)
* [Contatti](https://www.forenser.it/contatti/)
  + [Cookie Policy](https://www.forenser.it/contatti/cookie-policy/)
  + [Privacy Policy](https://www.forenser.it/contatti/privacy-policy/)

# WhatsApp clonato su iPhone: il nostro talk a HackInBo 2026

[![](https://secure.gravatar.com/avatar/65af508883433ee06fa507bcdcb1e77747fc2aba840a2130e6877e5be7ffdded?s=44&d=mm&r=g)](https://www.forenser.it/author/forenser/ "Posts by forenser")

[forenser](https://www.forenser.it/author/forenser/)
on
30 Novembre 2026

Sabato 21 novembre 2026, a Bologna, abbiamo presentato a HackInBo® Classic Edition Winter 2026 il talk “N-Click N-Day. What’s Up?”, tenuto dal nostro CEO Paolo Dal Checco insieme a Daniele Scanu e Matteo Vinci del team Forenser. Abbiamo raccontato le nostre analisi sulla **truffa dell’account WhatsApp clonato**, che colpisce chi ha un iPhone non aggiornato: partendo dalle prime segnalazioni di maggio e dalle copie forensi dei telefoni, siamo arrivati al reverse engineering dei moduli di **Coruna** e **Darksword** che, una volta dentro WhatsApp, nascondono alla vittima ciò che accade o sottraggono il materiale con cui impersonarla.

Ne riassumiamo qui sotto i contenuti e in fondo alla pagina pubblichiamo le slide, consultabili e scaricabili in formato PDF.

![I relatori del talk “N-Click N-Day. What’s Up?” a HackInBo 2026: Paolo Dal Checco, Matteo Vinci e Daniele Scanu del team Forenser](https://www.forenser.it/wp-content/uploads/relatori-forenser-hackinbo-2026-1.webp)

***I relatori del talk: Paolo Dal Checco, Matteo Vinci e Daniele Scanu***

Table of Contents

Toggle

* [Le prime segnalazioni](#Le_prime_segnalazioni)
* [Le copie forensi e le prime evidenze](#Le_copie_forensi_e_le_prime_evidenze)
* [La chiave “noise” di WhatsApp](#La_chiave_%E2%80%9Cnoise%E2%80%9D_di_WhatsApp)
* [Il reverse engineering dei moduli](#Il_reverse_engineering_dei_moduli)
  + [Coruna e il dispositivo collegato invisibile](#Coruna_e_il_dispositivo_collegato_invisibile)
  + [Variante di Coruna: wap.dylib e il furto della noise key](#Variante_di_Coruna_wapdylib_e_il_furto_della_noise_key)
  + [Darksword P7 e “innominabile.dat”](#Darksword_P7_e_%E2%80%9Cinnominabiledat%E2%80%9D)
* [Cosa fare se WhatsApp è stato clonato](#Cosa_fare_se_WhatsApp_e_stato_clonato)
* [Le slide del talk](#Le_slide_del_talk)

## Le prime segnalazioni

Verso metà maggio 2026 hanno cominciato a rivolgersi al nostro studio persone con lo stesso problema: dal loro numero WhatsApp partivano verso i contatti richieste di denaro che nelle loro chat non comparivano, mentre tra i dispositivi collegati all’account non ce n’era nessuno di estraneo. Come avevamo scritto già allora nell’[articolo sui primi casi](https://www.forenser.it/account-whatsapp-compromessi-su-iphone-con-ios-16/), proprio l’assenza di un dispositivo collegato distingueva questi attacchi dal consueto *ghost pairing*, la tecnica con cui si induce la vittima, ad esempio con una finta votazione online, a collegare il proprio account WhatsApp a un dispositivo dell’attaccante attraverso la funzione “Collega dispositivo”.

Le segnalazioni raccolte avevano in comune alcune caratteristiche:

* iPhone di modelli non recenti, come iPhone X, XR, XS e SE;
* versioni di iOS non aggiornate, nella maggior parte dei casi iOS 16 e, negli ultimi, iOS 18;
* WhatsApp aggiornato, a quanto risultava, all’ultima versione disponibile.

In Italia i casi si sono presentati a ondate, a maggio, luglio, agosto e settembre, e in tutte si ritrovano un sistema operativo obsoleto e un WhatsApp aggiornato. Le prime ipotesi puntavano sulla combinazione di due vulnerabilità note, CVE-2025-43300 nella libreria ImageIO di iOS e CVE-2025-55177 di WhatsApp, di cui avevamo parlato nell’[articolo sulla replica dell’exploit](https://www.forenser.it/clonazione-account-whatsapp-iphone/), mentre le analisi successive ci hanno portato a individuare i malware coinvolti e le vulnerabilità che sfruttano, mettendo un po’ di ordine tra le diverse ondate. Nel frattempo anche la Polizia Postale ha diffuso un’[allerta sugli attacchi zero-click a WhatsApp](https://www.dalchecco.it/polizia-postale-attacchi-0click-whatsapp/) ai danni dei dispositivi Apple.

![Le ondate di casi di WhatsApp clonato](https://www.forenser.it/wp-content/uploads/ondate-compromissione-whatsapp-iphone-2026-1.webp)

***Le ondate di compromissione in Italia nel 2026***

## Le copie forensi e le prime evidenze

Fin dalla prima segnalazione abbiamo raccolto il [sysdiagnose](https://www.forenser.it/sysdiagnose-come-generare-iphone-ipad-ios/), cioè l’insieme dei log diagnostici dei telefoni, e, dove possibile, abbiamo prodotto copie forensi complete FFS (*Full File System*), per rispondere a due domande: con quale metodo fossero stati compromessi i dispositivi e in che modo WhatsApp venisse manipolato per portare a termine la truffa.

Un primo elemento comune è emerso dai log di WhatsApp, che come molte altre applicazioni comunica con i server di Meta attraverso una sessione legata a un materiale crittografico conservato sul telefono: quando lo stesso materiale viene usato da un altro dispositivo, i server se ne accorgono e avvisano il client, che registra l’avviso nei propri log, ma la sessione non viene invalidata.

Nel file system sono poi comparsi file che normalmente non ci sono, come un archivio 7z cifrato nella cartella dell’utente root e un file nominato *“.devcache”* nella cartella di WhatsApp; dagli fsevents, il registro delle modifiche al file system, è emersa la creazione nella sandbox di WhatsApp, in una stessa giornata, di file di testo come *“noise\_priv\_key.txt”*, “*wap\_hook.log”* e “*wap\_verify.log”*. L’archivio cifrato e il file “*.devcache”* sono elementi descritti nelle ricerche su Coruna del [Google Threat Intelligence Group](https://cloud.google.com/blog/topics/threat-intelligence/coruna-powerful-ios-exploit-kit) e di [iVerify](https://www.iverify.com/blog/proliferation-of-coruna-and-darksword). In una delle ultime copie acquisite, invece, abbiamo trovato indicatori di compromissione che rimandano a un altro malware, la [variante P7 di Darksword](https://www.iverify.com/blog/darksword-variant-threat-research), descritta anch’essa da iVerify.

![Il contenuto della cartella di WhatsApp in una copia forense di un iPhone, con il file .devcache, che normalmente non c’è, evidenziato in rosso](https://www.forenser.it/wp-content/uploads/devcache-cartella-whatsapp-copia-forense.webp)

***Il file *“*.devcache*”* nella cartella di WhatsApp***

## La chiave “noise” di WhatsApp

Il nome “*noise\_priv\_key.txt”* richiama la cosiddett...