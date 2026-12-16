---
title: 19 Malicious Firefox Extensions Target Corporate Banking Passwords, Cookies, and One-Time Codes
url: https://thehackernews.com/2026/12/19-malicious-firefox-extensions-target.html
source: The Hacker News
date: 2026-12-15
fetch_date: 2026-12-16T13:05:48.313529
---

# 19 Malicious Firefox Extensions Target Corporate Banking Passwords, Cookies, and One-Time Codes

#1 Trusted Cybersecurity News Platform

Followed by 5.80+ million[**](https://twitter.com/thehackersnews)
[**](https://www.linkedin.com/company/thehackernews/)
[**](https://www.facebook.com/thehackernews)

[![The Hacker News Logo](data:image/png;base64...)](/)

**

**

[Get Updates](#email-outer)

* [Home](/)
* [Newsletter](#email-outer)
* [Webinars](/p/upcoming-hacker-news-webinars.html)

* [Home](/)
* [Threat Intelligence](/search/label/Threat%20Intelligence)
* [Vulnerabilities](/search/label/Vulnerability)
* [Cyber Attacks](/search/label/Cyber%20Attack)
* [Webinars](/p/upcoming-hacker-news-webinars.html)
* [Expert Insights](https://thehackernews.com/expert-insights/)
* [Awards](https://awards.thehackernews.com/)

**

**

**

Resources

* [Webinars](/p/upcoming-hacker-news-webinars.html)
* [Awards](https://awards.thehackernews.com/)
* [Free eBooks](https://thehackernews.tradepub.com)

About Site

* [About THN](/p/about-us.html)
* [Jobs](/p/careers-technical-writer-designer-and.html)
* [Advertise with us](/p/advertising-with-hacker-news.html)

Contact/Tip Us

[**

Reach out to get featured—contact us to send your exclusive story idea, research, hacks, or ask us a question or leave a comment/feedback!](/p/submit-news.html)

Follow Us On Social Media

[**](https://www.facebook.com/thehackernews)
[**](https://twitter.com/thehackersnews)
[**](https://www.linkedin.com/company/thehackernews/)
[**](https://www.youtube.com/c/thehackernews?sub_confirmation=1)
[**](https://www.instagram.com/thehackernews/)

[** RSS Feeds](https://feeds.feedburner.com/TheHackersNews)
[** Email Alerts](#email-outer)

[![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEin47hMwgY4UBy7fbwE3SsXxhhF4eRAEP5nksyD_C2sFvN_LI3F7yhaqBxTXm-wGzk9VvEhXVWwmov-Ip2LKOvcKmmzv629BiqPobp9N4eNhKnsNZ-26NUZ_GbAJLBL3ObFKq0goxR-haG8KNpN1NVGShJFzsqVNMo7jtad5XeDQpZL1Enh754bMBqgcA7l/s727-nu-rw-lo-l85-e365/ThreatLocker-d.jpg)](https://thehackernews.uk/zero-trust-world-d)

# [19 Malicious Firefox Extensions Target Corporate Banking Passwords, Cookies, and One-Time Codes](https://thehackernews.com/2026/12/19-malicious-firefox-extensions-target.html)

**Ravie Lakshmanan**Dec 15, 2026Browser Security / Malware

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgORTbmcy7dgZ2SWIc3xUqA-fbcJNza8i-a6JFY9wSp9R_BhLIp0-g7hCbgrrhtZAsO3RXvdhKJ_JHf658CSSUTyn50AW1o1UE1Ny8vyqu4wCIV6A074_SnMEpM9H2h2fxdRoNDKadvLkYQ0GDEFHaWpkW5mXmJtSZjbbGjFfbSkJPx08KJ-rAOuwM7KdBZ/s1700-nu-rw-lo-l85-e365/firefox-malware.jpg)

Cybersecurity researchers have discovered a set of 19 malicious add-ons for Mozilla Firefox that's designed to steal banking credentials from Banco do Brasil corporate customers.

The add-ons, available on the official add-ons site, pose as diagnostic tools to trick users into installing them, according to Socket. Once installed, the extensions are capable of harvesting internet banking credentials, session cookies and one-time codes from corporate customers of the bank ("autoatendimento.bb.com[.]br").

The extensions were published from 19 throwaway developer accounts in 89 public versions between February 11 and December 7, 2026. The list of add-ons, which have 53 average daily users, is below -

* verificacao-chavej@chavejverificacao[.]com: Verificação Completa Chave
* chavej-verificacao-completa@chavejverificacao[.]com: Verificação
* diagnostico-usuario@chavejverificacao[.]com: Diagnostico Usuario
* diagnostico-usuarios@websessiondiagnostic[.]com: GF Diagnostico Usuarios
* cliente-usuario@chavejverificacao[.]com: Diagnostico Usuario, slug diagnostico-cliente
* empresas@diagnosticoweb[.]com: Diagnostico Empresas
* cliente@chronvera[.]com: Chronvera Diagnostico
* chronverasedan@unosedan[.]com: SedanChronvera Diagnostico
* corsasedan@corsasedan[.]com: corsasedan Diagnostico
* cliente@bb[.]com[.]br: Analistas Diagnostico
* auditoria@bb[.]com[.]br: Analista Diagnostico
* portal@bb[.]com[.]br: Cliente Juridica
* gestor@bb[.]com[.]br: Gestor Juridica
* parte@bb[.]com[.]br: Modulo Juridica
* juridica@bb[.]com[.]br: Gerenciador Juridica
* aporte@bb[.]com[.]br: Modulo Empresas
* grupo@bb[.]com[.]br: Diagnosticoseg Cliente
* seg@bb[.]com[.]br: segModulo Clientes
* portalcliente@bb[.]com[.]br: BBModulo Gerente
* diagnostico-usuario@websessiondiagnostic[.]com: Diagnostico Usuarios (Blocked by Mozilla in August 2026)

"Over nine months, the code grew from a login-request sniffer into a remote-controlled man-in-the-browser trojan," Socket security researcher Kush Pandya [said](https://socket.dev/blog/malicious-firefox-add-ons-banco-do-brasil).

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The timeline of the malware's evolution is as follows -

* **March 2026** - Inject a replica of Banco do Brasil's "Selecione uma conta e informe a senha" (meaning "Select an account and enter the password" in Portuguese) dialog on the bank's corporate self-service pages, while hiding the bank's real password box to send the branch, account, and 8-digit account password to the threat actor.
* **August 2026** - Capture data entered by the victim in every form field, including passwords, along with cookies, localStorage, and sessionStorage from the web browser.
* **September 2026** - Push full-screen HTML overlays into the victim's active tab and transmit a one-time code the victim types into it.
* **October 2026** - Poll for commands every 1.5 seconds from a remote server.
* **November 2026** - Add an "UNINSTALL\_EXTENSION" command that causes the add-on to clear its storage and remove itself from the host without a confirmation dialog.

"A threat actor who already holds the victim's cookies, storage and login traffic can display a dialog that asks for the code needed to approve an operation, and receive it while the victim's session is still open," Socket said.

According to a blog post [published](https://blog.bb.com.br/como-as-empresas-podem-se-prevenir-de-golpes/) by the bank, the attacks involve the criminals approaching targets via email, SMS, WhatsApp, or a phone call to get them to install malware or a browser extension by pretending to be support personnel.

"Fraudulent emails targeting corporate accounts can mimic messages from corporate servers, utilities, or banks," Banco do Brasil said. "Scammers try to make these emails as convincing as possible, using logos, headers, footers, links to official sources, and a design very similar to the original."

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiDcmOiQJG-fKDxPIe2NYBZxDe7f00YiOy7gHFlmrpAp0HMUUEaXxSP7I6BY5SFCPrGYRBNHzpsiKE2jTLMxlP_KBp6NoCd4zo4iKN9K5lPwbBKSAubsI2SIfW-Dre97Jq_iOtQ2Yn74kv9YRnhQ70cybVuCB5t3z_SUeHJ8DaGm2tk16AvGr_7mupNcrdq/s1700-nu-rw-lo-l85-e365/firefox.jpg)

"Just like with emails, scammers try to replicate real websites. The domains use names similar to legitimate ones, such as 'bbsupport,' 'bbrelationship,' and 'bbcustomer service.'"

Attackers also employ scare tactics, threatening recipients with account closure or deletion within 24 hours if they fail to follow the instructions. In some instances where the threat actor impersonates the bank, the victim is instructed to provide an activation code to authorize a new device.

These codes are typically sent when a customer needs to authorize a new computer to access BB Digital PJ, the company's business internet banking and self-service platform that allows corporate clients to check balances, move funds, and manage business finances online.

The support-oriented theme also extends to the new campaign highlighted by Socket, wherein the attackers instruct users to install the Firefox add-on to address a purported problem with BB Digital PJ and then are persuaded to enter a six-digit activation code supplied by technical support to trigger the data collection process.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-gui...