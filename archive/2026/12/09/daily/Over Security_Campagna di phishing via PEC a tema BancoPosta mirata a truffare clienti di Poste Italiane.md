---
title: Campagna di phishing via PEC a tema BancoPosta mirata a truffare clienti di Poste Italiane
url: https://cert-agid.gov.it/news/campagna-di-phishing-via-pec-a-tema-bancoposta-mirata-a-truffare-clienti-di-poste-italiane/
source: Over Security
date: 2026-12-09
fetch_date: 2026-12-10T16:07:24.560443
---

# Campagna di phishing via PEC a tema BancoPosta mirata a truffare clienti di Poste Italiane

* [Vai al contenuto](#main)
* [Vai alla navigazione del sito](#menu "accedi al menu")

[![Logo CERT-AGID](/wp-content/themes/cert-agid/assets/images/cert-agid-logo-white.svg)](https://cert-agid.gov.it/)

# [CERT-AGID Computer Emergency Response Team AGID](https://cert-agid.gov.it/)

[Agenzia per
l'Italia Digitale](https://www.agid.gov.it)

[![Logo AgID - Agenzia per l'Italia Digitale](/wp-content/themes/cert-agid/assets/images/logo-agid.svg)](https://www.agid.gov.it)

Seguici su

* [RSS](https://cert-agid.gov.it/feed/ "RSS")
* [Telegram](https://t.me/certagid "Telegram")
* [X / Twitter](https://twitter.com/agidcert "X / Twitter")

cerca nel sito

[Menu](#menu "accedi al menu")

![Logo del CERT-PA](/wp-content/themes/cert-agid/assets/images/cert-agid-logo-black.svg)
CERT-AGID

<https://cert-agid.gov.it/>

## Menu di navigazione

* Documentazione
  + [Documenti AGID](https://cert-agid.gov.it/documenti-agid/)
  + [Pillole informative](https://cert-agid.gov.it/pillole-informative/)
  + [Flusso IoC](https://cert-agid.gov.it/scarica-il-modulo-accreditamento-feed-ioc/)
  + [Simulazioni Phishing PA](https://cert-agid.gov.it/news/suggerimenti-per-le-amministrazioni-che-conducono-simulazioni-di-campagne-di-phishing/)
* [Chi siamo](https://cert-agid.gov.it/chi-siamo/)
* [Contatti](https://cert-agid.gov.it/contatti/)
* [Strumenti](https://cert-agid.gov.it/strumenti/)
  + [hashr](https://cert-agid.gov.it/hashr/)
  + [Verifica HTTPS e CMS](https://cert-agid.gov.it/verifica-https-cms/)
  + [Statistiche sulle campagne italiane di malware e phishing](https://cert-agid.gov.it/statistiche/)
* [Glossario](https://cert-agid.gov.it/glossario/)
  + [0day](https://cert-agid.gov.it/glossario/0day/)
  + [Botnet](https://cert-agid.gov.it/glossario/botnet/)
  + [Data breach](https://cert-agid.gov.it/glossario/data-breach/)
  + [DDOS-DOS](https://cert-agid.gov.it/glossario/ddos-dos/)
  + [Deep-Dark web](https://cert-agid.gov.it/glossario/deep-dark-web/)
  + [Defacing](https://cert-agid.gov.it/glossario/defacing/)
  + [Exploit](https://cert-agid.gov.it/glossario/exploit/)
  + [MITM](https://cert-agid.gov.it/glossario/mitm/)
  + [OSINT-CLOSINT](https://cert-agid.gov.it/glossario/osint-closint/)
  + [Phishing](https://cert-agid.gov.it/glossario/phishing/)
  + [Privilege escalation](https://cert-agid.gov.it/glossario/privilege-escalation/)
  + [Spam](https://cert-agid.gov.it/glossario/spam/)
  + [Spoofing](https://cert-agid.gov.it/glossario/spoofing/)
  + [SQLi-SQL Injection](https://cert-agid.gov.it/glossario/sqli-sql-injection/)
  + [XSS](https://cert-agid.gov.it/glossario/xss/)
* Link utili
  + [Agenzia per l’Italia Digitale](https://www.agid.gov.it/)
  + [CSIRT Italia](https://csirt.gov.it)
  + [CERT-GARR](https://www.cert.garr.it/)
  + [CNAIPIC](https://www.commissariatodips.it/profilo/cnaipic/index.html)
  + [CERT-DIFESA](https://www.difesa.it/smd/cor/cert-difesa/25338.html)

* [Home](https://cert-agid.gov.it/)
* [Notizie](https://cert-agid.gov.it/category/news/)
* Campagna di phishing via PEC a tema BancoPosta mirata a truffare clienti di Poste Italiane

# Campagna di phishing via PEC a tema BancoPosta mirata a truffare clienti di Poste Italiane

09/12/2026

 [PEC](https://cert-agid.gov.it/tag/pec/)
[phishing](https://cert-agid.gov.it/tag/phishing/)
[poste](https://cert-agid.gov.it/tag/poste/)

Il CERT-AGID ha avuto evidenza di una campagna di phishing attiva almeno dal 30 novembre 2026, veicolata **tramite account PEC compromessi**, che sfrutta il nome e il marchio di Poste Italiane per indurre i destinatari a fornire le proprie credenziali di accesso.

A partire dalle prime ore della mattinata odierna, è stata rilevata una nuova ondata della medesima campagna, veicolata attraverso una casella PEC compromessa riconducibile a una Pubblica Amministrazione.

![Mail di phishing](https://cert-agid.gov.it/wp-content/uploads/2026/12/image-2.png)

Il messaggio, con oggetto **“[ BancoPosta ] Operazione ricevuta: bonifico in attesa di conferma”**, informa il destinatario di una presunta disposizione di bonifico effettuata tramite l’app BancoPosta, indicando la data e l’orario dell’operazione.

Con il pretesto di consentire la verifica e l’eventuale annullamento della transazione, il messaggio invita il destinatario ad accedere alla propria area riservata attraverso un apposito pulsante, al quale è associato un URL abbreviato. Nel corso delle campagne sono stati utilizzati diversi URL abbreviati, mentre il dominio di destinazione è rimasto invariato.

## La pagina di phishing

![](https://cert-agid.gov.it/wp-content/uploads/2026/12/Schermata-del-2026-12-09-10-24-27-1.png)

Il collegamento presente nella PEC reindirizza il destinatario verso una pagina fraudolenta che riproduce l’interfaccia di autenticazione di Poste Italiane.

Con il pretesto di verificare la presunta operazione bancaria, la pagina richiede l’inserimento del nome utente e della password, con l’obiettivo di **sottrarre le credenziali di accesso delle vittime**.

## Attività di contrasto

Il CERT-AGID ha informato le Pubbliche Amministrazioni coinvolte e ha attivato la collaborazione con i Gestori PEC interessati per la messa in sicurezza delle caselle di posta elettronica certificata compromesse.

Già dal 30 novembre, gli indicatori di compromissione (IoC) relativi alla campagna sono stati condivisi con tutte le Pubbliche Amministrazioni accreditate al **[Flusso IoC del CERT-AGID](https://cert-agid.gov.it/scarica-il-modulo-accreditamento-feed-ioc/)**, al fine di consentire l’adozione tempestiva delle misure di protezione.

È stata inoltre richiesta la dismissione del dominio utilizzato per ospitare le pagine di phishing, con l’obiettivo di interrompere la campagna fraudolenta e limitare il rischio di ulteriori compromissioni.

## Conclusioni

Si raccomanda di prestare particolare attenzione a comunicazioni di questo tipo, anche quando provengono da indirizzi PEC. L’utilizzo della posta elettronica certificata non costituisce, infatti, una garanzia di legittimità del contenuto del messaggio. È pertanto opportuno verificare che l’indirizzo del mittente sia effettivamente riconducibile all’organizzazione citata nella comunicazione, in questo caso Poste Italiane, evitando di accedere ai servizi attraverso i collegamenti presenti nel messaggio e utilizzando esclusivamente i canali ufficiali.

Taggato
[PEC](https://cert-agid.gov.it/tag/pec/)
[phishing](https://cert-agid.gov.it/tag/phishing/)
[poste](https://cert-agid.gov.it/tag/poste/)

## Navigazione articoli

[Notizia precedente Crittografia post-quantistica: prepararsi oggi alle minacce di domani. Impatto sui servizi fiduciari in Italia](https://cert-agid.gov.it/news/crittografia-post-quantistica-prepararsi-oggi-alle-minacce-di-domani/)

![Logo del CERT-PA](/wp-content/themes/cert-agid/assets/images/cert-agid-logo-white.svg)
CERT-AGID

cerca nel sito

* [Contatti](https://cert-agid.gov.it/contatti/)
* [Privacy](https://cert-agid.gov.it/privacy/)
* [Note legali](https://cert-agid.gov.it/note-legali/)

#### Seguici su

* [RSS](https://cert-agid.gov.it/feed/ "RSS")
* [Telegram](https://t.me/certagid "Telegram")
* [X / Twitter](https://twitter.com/agidcert "X / Twitter")

![Logo del CERT-PA](/wp-content/themes/cert-agid/assets/images/cert-agid-logo-black.svg)
CERT-AGID

<https://cert-agid.gov.it/>