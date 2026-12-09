---
title: Enabling post-quantum key exchange for SSH on macOS Golden Gate
url: https://derflounder.wordpress.com/2026/12/08/enabling-post-quantum-key-exchange-for-ssh-on-macos-golden-gate/
source: Der Flounder
date: 2026-12-08
fetch_date: 2026-12-09T13:49:47.326424
---

# Enabling post-quantum key exchange for SSH on macOS Golden Gate

# [Der Flounder](https://derflounder.wordpress.com/)

Seldom updated, occasionally insightful.

* [Home](https://derflounder.wordpress.com/ "Home")
* [About](https://derflounder.wordpress.com/about-2/)
* [Contact](https://derflounder.wordpress.com/contact/)

[Home](https://derflounder.wordpress.com/ "Go to homepage")
> [Mac administration](https://derflounder.wordpress.com/category/mac-administration/), [macOS](https://derflounder.wordpress.com/category/macos/) > Enabling post-quantum key exchange for SSH on macOS Golden Gate

## Enabling post-quantum key exchange for SSH on macOS Golden Gate

December 8, 2026
[rtrouton](https://derflounder.wordpress.com/author/rtrouton/) [Leave a comment](#respond)
[Go to comments](#comments)

Over the past week, warnings about the need to move to post-quantum encryption have been posted by the [US National Security Agency](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) as well as concerned parties like [Amazon, Apple, Anthropic, OpenAI and others](https://openai.com/index/joint-statement-post-quantum-cryptography/).

Apple has [adopted a hybrid approach to quantum-secure cryptography](https://support.apple.com/guide/security/quantum-secure-cryptography-apple-devices-secc7c82e533/web), combining established classical cryptographic algorithms with new post-quantum cryptographic algorithms. This approach allows Apple devices, including Macs, to maintain compatibility with existing services that rely on conventional cryptographic protocols while also supporting quantum-secure protocols when the necessary support is available on both the client and server sides. By combining classical and post-quantum algorithms, Apple aims to introduce protection against future quantum-computing threats without compromising the security provided by its existing cryptographic implementations.

One macOS service which can use post-quantum cryptographic algorithms is [SSH](https://support.apple.com/guide/mac-help/allow-a-remote-computer-to-access-your-mac-mchlp1066/mac), which is a network protocol and service that allows users to securely connect to and manage another computer or server remotely over a network. Apple refers to this service on macOS as **Remote Login** when referring to the SSH server service, which is the service which allows remote computers to connect to your Mac via SSH. The **Remote Login** service does not need to be turned on to allow you to remotely connect to other computers using SSH.

On macOS, the [open source OpenSSH](https://www.openssh.org/) service is being used both for SSH server and client services, which means it is providing both the SSH server used by the **Remote Login** service and the SSH client you would use when connecting to other computers using SSH. As of macOS 27.2.1 Golden Gate, **OpenSSH\_10.5p1** is the version of OpenSSH which Apple installs on macOS. You can verify this by running the following command:

This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
[Learn more about bidirectional Unicode characters](https://github.co/hiddenchars)

[Show hidden characters](%7B%7B%20revealButtonHref%20%7D%7D)

|  |  |
| --- | --- |
|  | ssh -V |

[view raw](https://gist.github.com/rtrouton/b9903779bc4d8e3dedaebe854b8bed6e/raw/8ef2efc503072794b3a16d49d28a0f73b8d7a223/gistfile1.txt)
[gistfile1.txt](https://gist.github.com/rtrouton/b9903779bc4d8e3dedaebe854b8bed6e#file-gistfile1-txt)
hosted with ❤ by [GitHub](https://github.com)

When you run this command, you should see output like this:

This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
[Learn more about bidirectional Unicode characters](https://github.co/hiddenchars)

[Show hidden characters](%7B%7B%20revealButtonHref%20%7D%7D)

|  |  |
| --- | --- |
|  | username@computername ~ % ssh -V |
|  | OpenSSH\_10.5p1, LibreSSL 3.3.6 |
|  | username@computername ~ % |

[view raw](https://gist.github.com/rtrouton/35d89ffa89dbad91a766ee9afe24c22f/raw/dcd336393a832b8493e465aef11ee74c2ae4a50a/gistfile1.txt)
[gistfile1.txt](https://gist.github.com/rtrouton/35d89ffa89dbad91a766ee9afe24c22f#file-gistfile1-txt)
hosted with ❤ by [GitHub](https://github.com)

Beginning with OpenSSH 9.x, the OpenSSH project maintainers began adding support for post-quantum cryptographic algorithms. [In OpenSSH 9.0](https://www.openssh.org/releasenotes.html#9.0), they added [the following algorithm for SSH key exchange](https://datatracker.ietf.org/doc/html/rfc9941):

This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
[Learn more about bidirectional Unicode characters](https://github.co/hiddenchars)

[Show hidden characters](%7B%7B%20revealButtonHref%20%7D%7D)

|  |  |
| --- | --- |
|  | sntrup761x25519-sha512@openssh.com |

[view raw](https://gist.github.com/rtrouton/02472fd0743c6ffa394a5588adae9907/raw/9fcbe3b7b46e475585724bf136d17f1c1d16c57a/gistfile1.txt)
[gistfile1.txt](https://gist.github.com/rtrouton/02472fd0743c6ffa394a5588adae9907#file-gistfile1-txt)
hosted with ❤ by [GitHub](https://github.com)

**Note:** The **@openssh.com** suffix marks it as a vendor-specific (non-standard) algorithm name defined by OpenSSH rather than one standardized in an [official IETF RFC](https://www.ietf.org/process/rfcs/). At the time of OpenSSH 9.0’s release, there was no RFC providing guidance with regards to the **sntrup761x25519-sha512** algorithm so OpenSSH added the **@openssh.com** suffix to indicate this. [RFC 9941](https://www.rfc-editor.org/info/rfc9941/), published after OpenSSH 9.0’s release, specifies the algorithm as **sntrup761x25519-sha512**. OpenSSH continues to accept using the **@openssh.com** alias, which RFC 9941 recommends accepting for compatibility with earlier implementations.

[In OpenSSH 9.9](https://www.openssh.org/txt/release-9.9), another post-quantum algorithm for SSH key exchange was added, where this algorithm was standardized in [RFC 10042](https://www.rfc-editor.org/info/rfc10042/):

This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
[Learn more about bidirectional Unicode characters](https://github.co/hiddenchars)

[Show hidden characters](%7B%7B%20revealButtonHref%20%7D%7D)

|  |  |
| --- | --- |
|  | mlkem768x25519-sha256 |

[view raw](https://gist.github.com/rtrouton/020851d2f2797762dc6d80d67ecf67be/raw/99fd2d45a2425881880f57a36be2e3365a49e469/gistfile1.txt)
[gistfile1.txt](https://gist.github.com/rtrouton/020851d2f2797762dc6d80d67ecf67be#file-gistfile1-txt)
hosted with ❤ by [GitHub](https://github.com)

Since macOS 27.2.1 Golden Gate is running **OpenSSH\_10.5p1**, that means macOS also includes support for both post-quantum algorithms when [negotiating SSH key exchange](https://goteleport.com/blog/ssh-handshake-explained/) with a remote computer:

This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
[Learn more about bidirectional Unicode characters](https://github.co/hiddenchars)

[Show hidden characters](%7B%7B%20revealButtonHref%20%7D%7D)

|  |  |
| --- | --- |
|  | sntrup761x25519-sha512 |
|  | mlkem768x25519-sha256 |

[view raw](https://gist.github.com/rtrouton/f8680f33b235187e83c176c795e39bcb/raw/1a86e544a35bdde510cc67c1a4287475188608ee/gistfile1.txt)
[gistfile1...