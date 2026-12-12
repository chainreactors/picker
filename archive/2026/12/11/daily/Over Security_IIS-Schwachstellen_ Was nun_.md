---
title: IIS-Schwachstellen: Was nun?
url: https://blog.compass-security.com/2026/12/iis-schwachstellen-was-nun/
source: Over Security
date: 2026-12-11
fetch_date: 2026-12-12T16:13:42.509212
---

# IIS-Schwachstellen: Was nun?

## [Compass Security Blog](https://blog.compass-security.com "Compass Security Blog — Offensive Defense")

### Offensive Defense

* [Home](https://blog.compass-security.com/)
* [Archive](https://blog.compass-security.com/archive/)
* [Contact](https://blog.compass-security.com/contact/)
* [Newsletter](https://blog.compass-security.com/mailing-list-tigerinfo/)

* [Home](https://blog.compass-security.com/)
* [Archive](https://blog.compass-security.com/archive/)
* [Contact](https://blog.compass-security.com/contact/)
* [Newsletter](https://blog.compass-security.com/mailing-list-tigerinfo/)

# [IIS-Schwachstellen: Was nun?](https://blog.compass-security.com/2026/12/iis-schwachstellen-was-nun/ "IIS-Schwachstellen: Was nun?")

[December 11, 2026](https://blog.compass-security.com/2026/12/iis-schwachstellen-was-nun/ "IIS-Schwachstellen: Was nun?")
 /
[Cyrill Brunschwiler](https://blog.compass-security.com/author/cbrunsch/)
 /
[0 Comments](https://blog.compass-security.com/2026/12/iis-schwachstellen-was-nun/#respond)

**Eine Checkliste für IT-Administratoren – Stand 11. Dezember 2026**

Innerhalb weniger Tage wurden drei schwerwiegende Sicherheitslücken im Umfeld von Microsoft Internet Information Services (IIS) bekannt. Zwei davon werden aktiv ausgenutzt.

Betroffen sind potenziell zahlreiche Webanwendungen, darunter Exchange Outlook Web Access, SharePoint, Remote Desktop Web Access.

| Schwachstelle | Auswirkung | Aktive Ausnutzung |
| --- | --- | --- |
| NemesIIS (CVE-2026-142748) | Schadcodeausführung | Ja |
| iis2bleed (CVE-2026-145705) | Informationsdiebstahl, mögliche Schadcodeausführung | Nicht bestätigt |
| Authentication Bypass (CVE-2026-105519) | Zugriffsumgehung, mögliche Schadcodeausführung | Ja |

Wer bisher noch keine Patches einspielen konnte, wurde mit hoher Wahrscheinlicheit bereits angegriffen. Cyber Versicherungen und Incident Response Firmen sind bereits stark beschäftigt und können möglicherweise nur in Notfällen helfen. Wie weiter?

Mit dieser Checkliste möchten wir IT-Verantwortlichen helfen, die Situation selbstständig abzuklären und die notwendigen Massnahmen einzuleiten.

## 1. Identifikation

Identifizieren Sie zunächst sämtliche Windows-Server mit IIS, insbesondere diejenigen, die aus dem Internet erreichbar sind.

Mit folgendem PowerShell-Befehl lässt sich auf einem Windows-Server überprüfen, ob die IIS-Webserverrolle installiert ist:

`Get-WindowsFeature Web-Server`

## 2. Systeme schützen und Beweise sichern

War ein verwundbares System aus dem Internet erreichbar, muss eine mögliche Kompromittierung in Betracht gezogen werden.

* **Zugriff aus dem Internet vorübergehend unterbinden oder einschränken.**
* Neustarts, Updates und Bereinigungsarbeiten bis zur notwendigen Beweissicherung vermeiden.
* Virtuelle Server: Snapshots inklusive Arbeitsspeicher erstellen.
* Bestehende Backups überprüfen und vor Überschreiben schützen.
* Verfügbare Logdateien auf einem separaten, geschützten System sichern.
* Durchgeführte Massnahmen und deren Zeitpunkt dokumentieren.

Folgende Daten sind besonders relevant:

| Protokoll / Daten | Standardpfad bzw. Quelle |
| --- | --- |
| IIS-Zugriffsprotokolle | C:\inetpub\logs\LogFiles |
| HTTP-Fehlerprotokolle | C:\Windows\System32\LogFiles\HTTPERR |
| Windows Event Logs | C:\Windows\System32\winevt\Logs |
| IIS-Konfiguration | C:\Windows\System32\inetsrv\config |
| Antivirus / EDR | Management-Konsole |
| Firewall / WAF / Reverse Proxy | Management-Konsole |

Sichern Sie sämtliche noch verfügbaren Protokolle, insbesondere aus der Zeit vom 08. Dezember 2026 bis jetzt.

## 3. Nach Angriffsspuren suchen

Angriffe auf NemesIIS bereits am 9. Dezember 2026 beobachtet. Typischerweise werden dabei Schadsoftware, Cryptominer und Hintertüren installiert und Zugangsdaten gestohlen.

### IIS-Zugriffsprotokolle

AI kann beim durchsuchen der Logdateien stark unterstützen. Achten Sie insbesondere auf:

* Ungewöhnlich lange URLs mit mehr als 250 Zeichen.
* Auffällige Zugriffe auf Pfade mit Windows/WinSxS/ und aspnet\_webadmin.
* Zugriffe auf Dateien nach dem Namensmuster o\_\*.txt.
* Serien von Anfragen mit HTTP-Statuscode 404, gefolgt von erfolgreichen Anfragen mit Statuscode 200.

Es kommen auch URL-kodierte Anfragen vor. Ein HTTP-Statuscode 404 allein bedeutet nicht, dass ein Angriffsversuch erfolglos war.

### Prozesse und Dateien auf dem Server

Folgende Dateien und Verzeichnisse wurden im Zusammenhang mit Folgende Dateien, Verzeichnisse und Persistenzmechanismen wurden im Zusammenhang mit dokumentierten Angriffen beobachtet:

| Datei / Verzeichnis / Indikator | Beschreibung |
| --- | --- |
| `C:\Windows\Temp\o_*.txt` | Mögliche Ausgaben ausgeführter Befehle |
| `m15.dll` | Schadkomponente zum Diebstahl von ASP.NET Machine Keys |
| `C:\Windows\Temp\gp.exe` | Mögliche Schadsoftware zur Rechteausweitung |
| `C:\Windows\Temp\svchost.exe` | Verdächtige Datei ausserhalb des regulären Systemverzeichnisses |
| `nm-helper.exe` | Im Zusammenhang mit Angriffen beobachtete Datei |
| `C:\ProgramData\netsvc\` | Im Zusammenhang mit Angriffen beobachtetes Verzeichnis |
| `_vti_*.aspx` | Beobachtete Webshells mit sechs Hexadezimalzeichen im Dateinamen |
| `%TEMP%\EdgeComponentStaging\` | Verzeichnis mit eingeschleuster Python-Umgebung |
| `MicrosoftEdgeUpdate.cmd` | Beobachteter Autostart-Eintrag zur Persistenz |
| `MicrosoftEdgeUpdateTask*` | Beobachtete geplante Aufgaben zur Persistenz |
| `*_svc.cmd` | Im Zusammenhang mit Hintertüren beobachtete Skriptdateien |

**Zusätzliche Verzeichnisse, die auf unbekannte oder kürzlich veränderte ASPX-, DLL- und Skriptdateien untersucht werden sollten:**

| Verzeichnis | Beschreibung |
| --- | --- |
| `aspnet_client` | Möglicher Ablageort für Webshells |
| `system_web` | Möglicher Ablageort für Webshells |
| `Config` | Möglicher Ablageort für Webshells |
| `App_Start` | Möglicher Ablageort für Webshells |
| `C:\Windows\Microsoft.NET\Framework\*\Temporary ASP.NET Files\` | Temporäre ASP.NET-Quellcode- und DLL-Dateien |
| `C:\Windows\Microsoft.NET\Framework64\*\Temporary ASP.NET Files\` | Temporäre ASP.NET-Quellcode- und DLL-Dateien (64-Bit) |

Die Liste ist nicht abschliessend. Einige der aufgeführten Dateinamen und Verzeichnisse können auch legitime Ursachen haben. Ihre Existenz allein ist kein Beweis für eine Kompromittierung.

Verdächtige Dateien sollten gesichert und nicht gelöscht oder ausgeführt werden.

**Auch das Fehlen sämtlicher aufgeführter Indikatoren schliesst eine Kompromittierung nicht aus.**

Überprüfen Sie die Prozesshistorie Ihrer EDR-Lösung auf folgende Auffälligkeiten:

* IIS-Prozess w3wp.exe startet cmd.exe oder powershell.exe.
* IIS-Prozess w3wp.exe startet whoami.exe oder hostname.exe.
* Auffällige oder wiederholte Aufrufe des Visual-Basic-Compilers vbc.exe durch w3wp.exe.
* Unbekannte oder kürzlich veränderte ASPX- und DLL-Dateien in den Verzeichnissen der Webanwendungen.
* Unbekannte IIS-Module, Benutzerkonten, Dienste oder geplante Aufgaben.
* Auffällige ausgehende Netzwerkverbindungen.

**Bei konkretem Verdacht auf eine Kompromittierung: System vom Netzwerk isolieren, eingeschaltet lassen und wenn möglich professionelle Hilfe beiziehen.**

### Windows-Ereignisprotokolle

Folgende Windows Event IDs können bei der Untersuchung helfen. Nicht alle Ereignisse werden standardmässig protokolliert.

| EventID | Ereignis | Voraussetzung |
| --- | --- | --- |
| 4688 | Erstellung neuer Prozesse | Audit Process Creation muss aktiviert sein. Die Aufzeichnung der Kommandozeile muss zusätzlich aktiviert werden. |
| 4104 | Inhalt von PowerShell-Skriptblöcken | Vollständige Protokollierung setzt aktiviertes PowerShell Script Block Logging voraus. |
| 7045 | Installation neuer Windows-Dienste | Wird standardmässig im System-Ereignisprotokoll erfasst. |
| 4698 | Erstellung geplanter Aufgaben | Audit Other Object Access Events muss aktiviert sein. |

### Weiterführende Anleitungen zur Untersuchung

* [NemesIIS – Hunting Guides](https://nemesiis.eu/)
* [Huntress – Beobachtete Angri...