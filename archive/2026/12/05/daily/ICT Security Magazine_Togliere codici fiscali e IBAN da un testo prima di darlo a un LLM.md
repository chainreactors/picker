---
title: Togliere codici fiscali e IBAN da un testo prima di darlo a un LLM
url: https://www.ictsecuritymagazine.com/articoli/pseudonimizzazione-iban-llm/
source: ICT Security Magazine
date: 2026-12-05
fetch_date: 2026-12-06T09:37:01.938578
---

# Togliere codici fiscali e IBAN da un testo prima di darlo a un LLM

[Salta al contenuto](#main)

[![ICT Security Magazine](https://www.ictsecuritymagazine.com/wp-content/uploads/logo-ict-security-trasparente-1.webp)](https://www.ictsecuritymagazine.com/)

Cerca nel magazine

* Argomenti

  [Cyber Security: tutti gli articoli 1.377 articoli](https://www.ictsecuritymagazine.com/argomenti/cyber-security/)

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

# Togliere codici fiscali e IBAN da un testo prima di darlo a un LLM

Come sostituire codici fiscali e IBAN con etichette prima di inviare un testo a un LLM e rimetterli a posto nella risposta, e perché il GDPR continua ad applicarsi.

A cura di:[Joaquin Trapero](https://www.ictsecuritymagazine.com/author/joaquin-trapero/)  Ore Pubblicato il5 Dicembre 20263 Dicembre 2026  Condividi

![Pseudonimizzazione: codici fiscali e IBAN prima di un LLM: Lettera con due campi coperti da etichette numerate: i dati originali restano in una busta, al chatbot vanno le etichette](https://www.ictsecuritymagazine.com/wp-content/uploads/togliere-codici-fiscali-iban-llm-copertina.webp)

In sintesi

* Secondo l'autore, codici fiscali e IBAN si sostituiscono con etichette sul proprio computer e si rimettono al loro posto nella risposta.
* La pseudonimizzazione non toglie quei dati dal campo del GDPR: per chi conserva la tabella restano personali, come ha confermato la Corte di giustizia.
* Nome, data e luogo di nascita vanno tolti insieme al codice fiscale, perché il codice si ricalcola dai dati anagrafici che gli stanno accanto.

*Si possono sostituire con etichette sul proprio computer e rimettere al loro posto nella risposta, ma la pseudonimizzazione non toglie quei dati dal campo del GDPR.*

Uno studio incolla in ChatGPT un sollecito di pagamento perché lo renda più cortese. Nella lettera ci sono il nome del debitore, il suo codice fiscale e l’IBAN su cui pagare, tutte cose di cui il modello può fare a meno. Basta scrivere [CF\_1] al posto del codice e rimettere il dato vero quando torna la risposta, tenendo sul proprio computer la tabella che collega etichette e dati. È la logica della [pseudonimizzazione, che l’articolo 4 del GDPR](https://www.ictsecuritymagazine.com/articoli/il-ruolo-della-pseudonimizzazione-nel-gdpr/) lega alla condizione che le informazioni per tornare indietro siano «conservate separatamente» e che senza di esse i dati non si possano più attribuire a nessuno [[1]](https://eur-lex.europa.eu/eli/reg/2016/679/oj?locale=it), cosa che con un testo libero non riesce quasi mai del tutto.

## Riconoscere i codici

La struttura del codice fiscale è fissata da un decreto del 1976 [[2]](https://www.gazzettaufficiale.it/atto/serie_generale/caricaArticolo?art.progressivo=0&art.idArticolo=1&art.versione=1&art.codiceRedazionale=099A3188&art.dataPubblicazioneGazzetta=1999-04-27&art.idGruppo=0&art.idSottoArticolo1=10&art.idSottoArticolo=1&art.flagTipoArticolo=6). L’ultimo dei sedici caratteri serve da controllo. Quelli in posizione dispari si convertono con una tabella, quelli in posizione pari valgono la cifra stessa o il posto della lettera nell’alfabeto contato da zero, e il resto della divisione della somma per 26 dà la lettera. L’IBAN italiano ha ventisette caratteri, il formato sta nel registro tenuto da SWIFT [[3]](https://www.swift.com/standards/data-standards/iban-international-bank-account-number) e il controllo è il resto della divisione per 97.

```
import re
DISPARI = dict(zip("0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ",
[1,0,5,7,9,13,15,17,19,21, 1,0,5,7,9,13,15,17,19,21,
2,4,18,20,11,3,6,8,12,14,16,10,22,25,24,23]))
def pulisci(s):
return re.sub("[^0-9A-Z]", "", s.upper())
def cf_valido(s):
s = pulisci(s)         # indice 0 = prima posizione, cioè dispari
tot = sum(int(c, 36) - 10 * (c > "9") if i % 2 else DISPARI[c]
for i, c in enumerate(s[:15]))
return len(s) == 16 and chr(65 + tot % 26) == s[15]
def iban_valido(s):
s = pulisci(s)
return int("".join(str(int(c, 36)) for c in s[4:] + s[:4])) % 97 == 1
```

Il carattere di controllo serve a scoprire gli errori di trascrizione e verrebbe da usarlo anche per decidere che cosa togliere. Però un codice con una lettera sbagliata continua a dire quando e dove è nata una persona, e quindi qui si sostituisce tutto ciò che ha più o meno quella forma. Il controllo resta per segnalare i casi dubbi.

```
A, L, D = "[0-9A-Za-z]", "[A-Za-z]", "[0-9OoIl]"
N = "[0-9L-NP-Vl-np-v]"                  # cifra o lettera di omocodia
SEP = r"[s.-]{0,3}"                    # spazi, punti, trattini, a capo
def regex(*parti):
return re.compile(f"(?<!{A})(?:" + "".join(parti) + f")(?!{A})")
RE_CF = regex(SEP.join([L + "{3}", L + "{3}",
N + "{2}[A-EHLMPRSTa-ehlmprst]" + N + "{2}",
L + N + "{3}", L]),
f"|{L}{{5}}(?=(?:{L}*[0-9]){{4}}){A}{{10,12}}")
RE_IBAN = regex("(?:IT|SM|it|sm)", f"(?:{SEP}{D}){{1,2}}{SEP}{L}",
f"(?:{SEP}{D}){{9,10}}(?:{SEP}{A}){{11,12}}")
```

N serve per l’omocodia, cioè per i casi in cui due persone avrebbero lo stesso codice e una o più cifre, a partire da destra, vengono cambiate in lettere. I codici omocodici erano 74.193 nel 2015 e l’Agenzia delle Entrate raccontava in audizione che non di rado siti e procedure informatiche non ne tengono conto [[4]](https://www.agenziaentrate.gov.it/portale/documents/20143/318757/Audizione%2Bdel%2BDirettore%2Bdell%2BAgenzia%2Bdelle%2BEntrate%2B10%2B02%2B2016_Audizione%2B-%2BCodice%2BFiscale%2Be%2BOmocodie%2B-%2B10%2Bfeb%2B2016%2Bdf.pdf/202e5395-f622-62e5-219a-7ce894d538a4?t=1486649697117). Chi va a leggersi la tabella delle lettere nel decreto guardi la ristampa in Gazzetta del 1999, perché in quella del 1997 al pos...