---
title: Hackers Backdoor 9 AdalFlow Releases on PyPI With Stealer That Can Survive Uninstallation
url: https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html
source: The Hacker News
date: 2026-12-28
fetch_date: 2026-12-29T09:00:06.854014
---

# Hackers Backdoor 9 AdalFlow Releases on PyPI With Stealer That Can Survive Uninstallation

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

# [Hackers Backdoor 9 AdalFlow Releases on PyPI With Stealer That Can Survive Uninstallation](https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html)

**Ravie Lakshmanan**Dec 28, 2026Supply Chain Attacks / Malware

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjPfKh3PEynMWNKtqWSwcjWNu1YFrbb0kZbQxl5tAR9CRocBRTPbmMBof6XqfRALBtP0gM5DdrSsLPkOC5cHtzZxG2VCuHoBML_d8xTvn88TOqCmyP7WTLycqvB6TnI5Y3uSGPF1HF5XLLzFpBCoUxFLaZRxMRI6uHzYYLDJzbrAvoCnSkN_8C5CHtNrVAp/s1700-nu-rw-lo-l85-e365/adalflow.jpg)

Unknown threat actors managed to push nine malicious versions of a Python library named adalflow over a span of two hours to push a credential stealer, according to [findings](https://www.stepsecurity.io/blog/adalflow-pypi-supply-chain-attack) from StepSecurity.

The [incident](https://github.com/SylphAI-Inc/AdalFlow/issues/532), which took place on December 24, 2026, involved backdoored versions 1.1.5 to 1.1.13 that run a credential stealer targeting artificial intelligence (AI) API keys, cloud credentials, SSH keys, and other developer secrets upon importing them. The last clean version is 1.1.4.

As of writing, the entire Python package has been [quarantined](https://pypi.org/project/adalflow/#history) on the Python Package Index (PyPI), preventing it from appearing in search results in the registry.

Developed by San Francisco-based SylphAI, [AdalFlow](https://github.com/SylphAI-Inc/AdalFlow) is a Python library for automatically optimizing large language model (LLM) prompts. The project has been forked 399 times and starred 4,200 times on GitHub.

None of the nine versions exist in the AdalFlow GitHub repository and were directly uploaded to PyPI. It's currently not known how the attackers managed to obtain publishing access. Two other projects from SylphAI - adalflow-runtime and adalflow-common - have also been quarantined on PyPI.

The following versions are affected -

* [adalflow-runtime](https://pypi.org/project/adalflow-runtime) - 0.499485.0, 0.499486.0, 0.1798150875.0, 0.1798153140.0, 0.1798153224.0, 0.1798153762.0, 0.1798154024.0
* [adalflow-common](https://pypi.org/project/adalflow-common) - 0.1798155361.0

The malicious code is triggered when any one of the malicious versions is imported using "import adalflow." This causes a second-stage Python payload to download and execute on the host.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Interestingly, the malicious modifications first attempt to contact external servers, and then a package description on PyPI itself, to retrieve and execute the malware -

* holy-band-7e3d.absolutelynotmalwaresite.workers[.]dev (replaced by muddy-hat-d7ca.absolutelynotmalwaresite.workers[.]dev in version version 1.1.13)
* actlynotmalwaresite.ddns.net:27418

"If both servers are unreachable, the loader reads the project description of adalflow-runtime (or adalflow-common in 1.1.13) through the PyPI JSON API," StepSecurity said.

"The description holds the encoded payload between the markers #ADL:<version> and #END. The package itself contains only an empty \_\_init\_\_.py, so the package does not need to be installed for the fallback to work. This fallback needs access to pypi.org only, which most build environments allow."

The payload is a stealer that collects the following details and exfiltrates them to "holy-band-7e3d.absolutelynotmalwaresite.workers[.]dev," with "actlynotmalwaresite.ddns[.]net:27418," serving as a backup -

* Environment variables with names matching specific patterns (i.e., key, token, secret, aws\_, openai, anthropic, hugging, gemini, azure, github, pypi, npm\_, docker, kube, and all GITHUB\_, GITLAB\_, and CI variables)
* Cloud, Git, SSH, and package registry credentials (~/.aws/credentials, Google Cloud, Microsoft Azure, ~/.kube/config, ~/.docker/config.json, ~/.git-credentials, ~/.config/gh/hosts.yml, ~/.ssh/id\_rsa, id\_ed25519, id\_ecdsa, ~/.ssh/config, ~/.netrc, ~/.npmrc, ~/.pypirc, ~/.cargo/credentials, and the output of git config)
* Shell history for Bash and Zsh
* Project files (.env, .pem, .key, .p12, .pfx, .jks, .yaml, and .toml files)
* Web browser data (passwords, payment cards, and cookies from Google Chrome, Microsoft Edge, Mozilla Firefox, Brave, Vivaldi, Opera, Yandex, and Chromium)
* Cryptocurrency wallets (Electrum, Exodus, Atomic, Ledger Live, Solana, and MetaMask extension storage, wallet.dat, and seed phrase files)
* Discord tokens

In addition, the malware can run shell commands issued by the attacker, replace itself with an updated version, and install persistence by writing a file named "zzzz\_adlrt.pth" to the "site-packages" path that allows it to continue operating even after uninstalling the package by taking advantage of the fact that Python processes .pth files automatically when the interpreter starts.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-leak-support-gif1)

On Windows, it can also download an executable to the "%TEMP%" directory matching the pattern "adl\_windows-<arch>.exe," run it, and upload its output. On Linux systems where Python is running as root, the malware downloads two more files, agent and hook.sh, to "/usr/lib/adl/" and retains an extra copy in "/usr/share/doc/libpam-runtime/.adl/."

"It installs and starts a systemd service named dbus-session-helper, adds /etc/cron.d/dbus-session-helper that runs every two minutes, appends a pam\_exec.so line to PAM session files so hook.sh runs when sessions open, and backdates the file timestamps," StepSecurity explained.

Users who have the package installed are advised to check for installs of adalflow 1.1.5 to 1.1.13 after 9:48 p.m. on December 24, 2026, search for persistence artifacts, and audit for external connections to one of the command-and-control (C2) domains.

If compromise is detected, isolate hosts that have imported an affected version, treat those environments as compromised, remove persistence ...