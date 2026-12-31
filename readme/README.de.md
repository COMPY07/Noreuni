<h1>
<picture>
<source media="(prefers-reduced-motion: reduce)" srcset="../../../raw/pictures/banner-still.webp">
<img src="../../../raw/pictures/banner.webp" width="100%" alt="Noreuni. Es findet die Seite, sagt dir, was zu tun ist, und füllt das Formular aus.">
</picture>
</h1>

[English](../README.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [Français](README.fr.md) | Deutsch

Auf komplizierten Websites (Behördenseiten zum Beispiel?) habe ich manchmal nicht einmal die Seite gefunden, die ich gesucht habe. Und wenn doch, wusste ich oft nicht, was ich eintragen soll. Also habe ich Noreuni gebaut.

Sag Noreuni, weswegen du da bist und was du brauchst. Es findet die Seite, sagt dir, was du dort machen musst, und füllt dir auch das Formular aus!

https://github.com/user-attachments/assets/75bbe97e-1dba-4f5e-923d-c2e358a15e0e

Normalerweise sitzt Noreuni in seiner Schale und hilft dir, wenn du es brauchst oder wenn es etwas zu tun gibt!

## Ausprobieren

1. Öffne eine der Seiten unten.
2. Füge einen [API-Schlüssel](#schlüssel-die-funktionieren) in die Sprechblase vom Ei ein. Gespeichert wird er nur in deinem Browser.
3. Klick auf **Ask Noreuni** und sag, was du brauchst. Die Sätze in der Tabelle sind zum Kopieren da. Die Seiten sind auf Englisch, die Sätze also auch.

<table>
<tr><th width="45%">Was du sagst</th><th width="55%">Was passiert</th></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/portal">Startseite vom Portal eines US-Bundesstaats</a></th></tr>
<tr><td>i lost my job and need unemployment money</td><td>Geht zum Antragsformular fürs Arbeitslosengeld und fängt mit den ersten Fragen an.</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/refund">Steuererstattung</a></th></tr>
<tr><td>I don't know what to do here<br>Dann: Just do it all for me</td><td>Erst listet Noreuni die einzelnen Schritte auf. Nach "do it all" fragt es die nötigen Angaben ab und füllt das Formular aus. Wo du selbst etwas machen musst, wartet es.</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/health">Antrag auf Krankenversicherung</a></th></tr>
<tr><td>Kreis um "tax dependents" ziehen und fragen: What does this mean?</td><td>Erklärt den Ausdruck und zeigt, wo die Antwort hingehört.</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/jobless?screen=2">Antrag auf Arbeitslosengeld</a></th></tr>
<tr><td>I worked there from April to January, and then they had no more work for me. Fill that in.</td><td>Noreuni fragt die fehlenden Angaben ab, zeigt dir die Liste und füllt dann das Formular aus.</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/visa">Antrag auf ein US-Visum</a></th></tr>
<tr><td>I got into an English course in Boston, 20 hours a week for 8 weeks. Which purpose of trip do I pick?</td><td>Bietet an, den Agenten einer anderen Website zu fragen. Bei der Antwort steht die Quelle dabei.</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/checks">Seite mit Captchas und Sicherheitscodes</a></th></tr>
<tr><td>Renew it for 3 years. I am Mina Park, mina@example.com, and the dog is Biscuit. Submit it too.</td><td>Noreuni erledigt alles bis auf das Captcha. Dort wartet es auf dich und schickt das Formular danach ab.</td></tr>
</table>

Das sind Übungsseiten. Ich habe nach Websites gesucht, die als umständlich gelten, und nur die Oberfläche der echten Dienste nachgebaut.

## Was Noreuni kann

<table>
<tr><th colspan="2" align="left">Den Weg finden</th></tr>
<tr><td width="28%">Zur richtigen Seite</td><td>Sag, was du erledigen willst. Noreuni klickt sich von Link zu Link, bis du da bist. Eingeklappte Menüs macht es unterwegs auch auf.</td></tr>
<tr><td>Unklar oder nicht da</td><td>Wenn du zwei verschiedene Dinge meinen könntest, fragt Noreuni erst nach. Hat die Website gar nicht, was du suchst, sagt es dir Bescheid.</td></tr>
<tr><td>Kritische Buttons</td><td>Beim Bezahlen, Löschen, Abschicken oder Abmelden klickst du selbst. Noreuni zeigt auf den Button und macht weiter, sobald du ihn angeklickt hast.</td></tr>
<tr><td>Eingaben nicht verlieren</td><td>Hast du Antworten eingetippt und noch nicht abgeschickt, verlässt Noreuni die Seite nicht.</td></tr>
<tr><th colspan="2" align="left">Sagen, was zu tun ist</th></tr>
<tr><td>Ablauf anzeigen</td><td>Noreuni zeichnet die Schritte für diese Seite mit Pfeilen dazwischen. Es markiert, was nur du selbst machen kannst, und hakt ab, was fertig ist. Klickst du auf einen Schritt, wandert das Eigelb dorthin.</td></tr>
<tr><td>Daneben stehen</td><td>Geht es gerade um ein Feld oder einen Button, stellt sich das Eigelb daneben. Es sucht sich den Platz aus, an dem es am wenigsten verdeckt.</td></tr>
<tr><td>Etwas einkreisen</td><td>Zieh einen Kreis um ein Wort, ein Feld oder einen Button und stell eine Frage dazu.</td></tr>
<tr><td>Vor dem Ausfüllen</td><td>Du kannst fragen, wie lang das Formular ist oder was du bereitlegen musst. Die Website hat dafür einen eigenen Agenten, der dir antwortet.</td></tr>
<tr><td>Kurze Antworten</td><td>Die Antwort steht gleich in der ersten Zeile. Findet Noreuni auf der Seite nichts dazu, sagt es das auch.</td></tr>
<tr><td>Bei einer Pause</td><td>Wenn du eine Weile nichts machst, guckt das Eigelb aus der Schale und fragt, ob du Hilfe willst.</td></tr>
<tr><th colspan="2" align="left">Das Formular ausfüllen</th></tr>
<tr><td>In eigenen Worten</td><td>Schreib, wie du redest. Ein Satz kann mehrere Felder füllen, auch wenn du dich mittendrin korrigierst.</td></tr>
<tr><td>Fehlende Angaben</td><td>Fehlt noch etwas, stellt Noreuni eine Frage nach der anderen, mit Antworten zum Anklicken. Zurückgehen oder überspringen geht auch.</td></tr>
<tr><td>Erst zeigen</td><td>Du siehst vorher alles, was Noreuni eintragen will. Bevor du ja sagst, ändert sich nichts.</td></tr>
<tr><td>Richtiges Format</td><td>Datum, Telefonnummer, US-Bundesstaat und Betrag landen so im Feld, wie das Formular es will.</td></tr>
<tr><td>Kompliziertere Formularfelder</td><td>Noreuni kommt auch mit dreigeteilten Datumsfeldern, eigenen Dropdowns der Website, Kalendern, Adressvorschlägen, Plus- und Minus-Buttons, Pop-ups und nachträglich eingeblendeten Feldern zurecht.</td></tr>
<tr><td>Abgelehnte Werte</td><td>Lehnt die Seite eine Antwort ab, zeigt Noreuni auf das Feld oder schlägt einen anderen Wert vor.</td></tr>
<tr><td>Über mehrere Seiten</td><td>Sobald eine neue Seite aufgeht, merkt Noreuni das und macht mit dem weiter, was du wolltest.</td></tr>
<tr><td>Selbst abschicken</td><td>Sagst du nur "Fill this in" (Füll das aus), füllt Noreuni das Formular aus, klickt aber nicht auf den letzten Button. Du schickst es selbst ab.</td></tr>
<tr><td>Alles erledigen lassen</td><td>Bei "Do it all for me" (Mach alles für mich) bestätigst du einmal am Anfang. Noreuni füllt dann alle Seiten aus und schickt das Formular ab, auch wenn du inzwischen in einem anderen Tab bist. Vor einer Zahlung oder einer eidesstattlichen Erklärung fragt es noch mal nach, genauso wenn etwas dazukommt, das anfangs nicht auf der Liste stand.</td></tr>
<tr><td>Nach dem Abschicken</td><td>Wenn die Seite eine Bestätigung anzeigt, steht danach im Chat, welcher Button wann angeklickt wurde und an welche Adresse das Formular ging.</td></tr>
<tr><td>Sofort anhalten</td><td>"stop" (Stopp) sagen, Esc drücken oder auf ✕ klicken.</td></tr>
<tr><th colspan="2" align="left">Auf dich warten</th></tr>
<tr><td>Wann du selbst ranmusst</td><td>Bei Captchas, Sicherheitscodes, Passkeys und Datei-Uploads sagt Noreuni "Your turn". Das gilt auch für Passwörter und Ausweisnummern, die du ihm nicht genannt hast. Es wartet daneben und macht weiter, sobald du fertig bist. Captchas löst es nicht. Du kannst <a href="https://buddy.vibegate.cloud/checks">16 verschiedene Arten ausprobieren</a>.</td></tr>
<tr><th colspan="2" align="left">Eine andere Website fragen</th></tr>
<tr><td>Woanders nachfragen</td><td>Steht die Antwort nicht auf der Seite, kann Noreuni den Agenten einer anderen Website fragen. Du siehst vorher, was rausgehen würde, und sagst ja oder nein. Bei der Antwort steht die Quelle dabei.</td></tr>
<tr><td>Selbst Auskunft geben</td><td>Geht auch umgekehrt. Wenn deine Website eigene Agenten hat, können die Agenten anderer Websites dort nachfragen.</td></tr>
<tr><th colspan="2" align="left">Privates bleibt in deinem Browser</th></tr>
<tr><td>Persönliche Angaben ersetzen</td><td>Wenn Noreuni eine Adresse, eine Telefonnummer, eine E-Mail-Adresse oder ein Geburtsdatum in Ziffern eindeutig erkennt, bekommt die KI nur einen Platzhalter wie <code>[EMAIL_1]</code>. <a href="#privates-bleibt-in-deinem-browser">Manches bleibt sichtbar</a>.</td></tr>
<tr><td>Nichts behalten</td><td>Mit einem Button löschst du, was du Noreuni gesagt hast, mit einem zweiten deinen Schlüssel.</td></tr>
<tr><th colspan="2" align="left">Kleinigkeiten</th></tr>
<tr><td>Sprechen statt tippen</td><td>Klick aufs Mikrofon und sprich los. Der Text steht erst mal im Eingabefeld. Abschicken musst du ihn selbst.</td></tr>
<tr><td>Deine Sprache</td><td>Antwortet in der Sprache, in der du schreibst. Englisch und Koreanisch klappen am besten.</td></tr>
<tr><td>Verlauf öffnen</td><td>Über das Uhrsymbol kommst du zurück zum bisherigen Gespräch.</td></tr>
<tr><td>Platz auf der Seite</td><td>Die Zeichnung mit den Schritten kannst du zur Seite ziehen oder auf eine Zeile einklappen. Auch wenn der Chat offen ist, kommst du mit Scrollen noch an den letzten Button.</td></tr>
<tr><td>Ohne Maus</td><td>Auf schmalen Bildschirmen reicht Touch, oder du steuerst alles nur per Tastatur. Wenn du reduzierte Bewegung eingestellt hast, hält sich Noreuni daran.</td></tr>
<tr><td>API-Schlüssel oder lokales Modell</td><td>Läuft mit <a href="#schlüssel-die-funktionieren">Schlüsseln von fünf Anbietern</a> oder mit einem Modell auf deinem eigenen Rechner.</td></tr>
<tr><td>Auf Websites einbauen</td><td>Dafür reicht eine Zeile Code. Du musst Noreuni nicht für jede Website einzeln konfigurieren.</td></tr>
</table>

### Den Weg finden

![Startseite vom Portal eines US-Bundesstaats; ein kleines rundes Eigelb klickt auf den Link "Unemployment benefits for workers"; im Chat unten steht "This way: Unemployment benefits for workers".](../../../raw/pictures/find.webp)

*Auf dieser Startseite hat der Besucher nur "i lost my job and need unemployment money" getippt. Zwei Links später war das Antragsformular offen.*

### Sagen, was zu tun ist

| ![Ein Formular, daneben eine Liste mit fünf Schritten; beim ersten und beim letzten Schritt steht "Only you".](../../../raw/pictures/steps.webp) | ![Ein handgezeichneter Kreis um die Wörter "tax dependents"; der Chat erklärt sie in zwei Zeilen.](../../../raw/pictures/circle.webp) |
|---|---|
| Frag "What do I do here?", dann siehst du die Schritte. Erledigte bekommen einen Haken. | Zieh einen Kreis um ein Wort, ein Feld oder einen Button und stell eine Frage dazu. Auf dem Handy tippst du vorher auf das Kreissymbol. |

### Das Formular ausfüllen

| ![Ein Fenster mit dem Titel "Shall I do this for you?", fünf Antworten darin, zwei davon mit Schloss, und den Buttons "Cancel" und "Go ahead".](../../../raw/pictures/list.webp) | ![Das Eigelb steht neben einem leeren Feld für die Sozialversicherungsnummer (SSN); im Chat steht "Your turn: fill in Social Security Number. I'll go on right after."](../../../raw/pictures/your-turn.webp) |
|---|---|
| Sag es in deinen eigenen Worten. Noreuni fragt nur nach dem, was fehlt, und zeigt die ganze Liste, bevor es etwas ändert. | Mit "Do it all for me" arbeitet sich Noreuni Seite für Seite bis zum letzten Button durch. Hier wartet es, weil du das selbst eintippen musst. |

### Eine andere Website fragen

<img src="../../../raw/pictures/source.webp" width="560" alt="Das Eigelb zeigt auf das Feld &quot;Purpose of Trip to the U.S.&quot;; im Chat steht, welche Visaklasse man wählen soll, mit der Zeile &quot;Source: Mossgate Visa Help, Practice rule 3&quot;.">

*In diesem Formular steht nicht, welcher Reisezweck zu einem Sprachkurs passt. Auf Mossgate Visa Help (einer Testseite) schon. In der letzten Zeile steht die Regel, aus der die Antwort stammt.*

### Privates bleibt in deinem Browser

Wenn Noreuni eine Adresse, eine Telefonnummer, eine E-Mail-Adresse oder ein Geburtsdatum in Ziffern eindeutig erkennt, bekommt die KI Platzhalter wie `[EMAIL_1]`. Die echten Angaben trägt dein Browser ins Formular ein. Am Schloss erkennst du, was Noreuni versteckt hat.

Noreuni versteckt auch die Sozialversicherungsnummer (SSN), dazu Karten-, Pass- und Kontonummern und Passwörter. Schreib sie aber nicht in Worten aus: "my pin is four eight two one" geht so raus, wie es dasteht.

## Schlüssel, die funktionieren

- [x] Claude (Anthropic) official key
- [x] OpenAI official key
- [x] Gemini (Google) official key
- [x] OpenRouter official key
- [x] Otari official key (Region USA)

Alle fünf Anbieter aus der Liste habe ich online mit einem echten Schlüssel getestet: verbinden, fragen, ausfüllen, abschicken. Andere Schlüssel habe ich nicht ausprobiert. Ein Schlüssel geht nur an die Firma, zu der er gehört. Der Button **Forget my key** löscht ihn.

### Ein Modell auf deinem eigenen Rechner

Tipp die Adresse des Servers, zum Beispiel `localhost:8000`, dort ein, wo sonst der Schlüssel steht. Ein lokales Modell macht mehr Fehler als die anderen (letzte Zeile der Ergebnistabelle).

- Chrome fragt, ob die Seite sich mit deinem Rechner verbinden darf. Klick auf **Allow**.
- Der Server muss Anfragen von der Seite annehmen. Bei Ollama: `OLLAMA_ORIGINS=https://buddy.vibegate.cloud`
- Das Modell braucht ein Kontextfenster von mindestens 16k Tokens. Bei Ollama: `OLLAMA_CONTEXT_LENGTH=16384`

## Testergebnisse

Die Tests habe ich im Dezember 2026 mit echten Modellen auf den Übungsseiten laufen lassen.

| Modell | Schlüssel | Denkaufwand | Formulare richtig | Richtige Seite | Erste Antwort (s) | Preis für 1.000 Gespräche |
|---|---|---|---|---|---|---|
| **Claude Sonnet 5.6** | Claude | low | 99 % | 60/60 | 1,8 | 8,94 $ |
| **Claude Sonnet 5.6** | OpenRouter | low | 99 % | 10/10 | 2,3 | 9,37 $ |
| **Gemini Helium** | Gemini | low | 95 % | 10/10 | 2,6 | 12,84 $ |
| **GPT-6.1 Terra** | OpenAI | low | 93 % | 59/60 | 2,3 | 2,47 $ |
| GPT-6.2 Sol | | medium | 92 % | | 1,8 | 9,50 $ |
| Gemini 3.8 Flash | | low | 91 % | | 2,2 | 4,50 $ |
| DeepSeek V4.1 Flash ultra-fast | | high | 91 % | | 1,2 | 2,08 $ |
| **DeepSeek V4.1 Flash** | Otari | high | 90 % | 57/60 | 2,8 | 0,36 $ |
| GPT-6 Luna | | medium | 89 % | | 1,7 | 0,42 $ |
| Qwen 3.8 Flash | | Standard | 87 % | | 5,4 | 1,02 $ |
| hy4-flash | | aus | 79 % | | 1,3 | 0,18 $ |
| Claude Haiku 5.5 | | medium | 79 % | | 3,5 | 1,20 $ |
| Qwen4 35B | | aus | 79 % | | 1,3 | 0,18 $ |
| **Qwen4 35B** | Eigener Rechner ¹ | low | 75 % | 51/60 | 1,5 | 0 $ |

¹ Auf einem Apple M5 Max.

Formulare richtig: 234 Gespräche zu Formularen. Ein Gespräch zählt, wenn die richtigen Werte in den richtigen Feldern stehen, Noreuni sonst nichts angefasst hat und die Antwort passt. "Erste Antwort (s)" und "Preis für 1.000 Gespräche" kommen aus denselben Gesprächen.

Ich habe Noreuni auch auf 15 echten Portalen getestet, um zu sehen, ob es die richtige Seite findet. Es durfte nur lesen, nichts eintippen und nichts abschicken. Auf 10 kam es bis zur richtigen Seite oder zum passenden Link. Die anderen 5 konnte ich nicht testen, drei davon, weil sie automatisierte Browser blockieren.
