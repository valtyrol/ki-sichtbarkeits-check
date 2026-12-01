# KI-Sichtbarkeits-Check

Ein Werkzeug für Tourismusbetriebe und Tourismusverbände: Es zeigt, wie kostenlose KI-Assistenten wie ChatGPT einem Gast einen Betrieb beschreiben. Es liefert eine erste Einschätzung als Arbeitsgrundlage. Eine Note oder ein Ranking vergibt es nicht.

**Entwickelt von VALTYROL FlexCo im Auftrag der Tirol Werbung · CC BY 4.0**

Herausgeberin dieses Verzeichnisses: VALTYROL FlexCo, Kufstein · [www.valtyrol.com](https://www.valtyrol.com) · office@valtyrol.com

## So verwenden Sie das Werkzeug

**Direkt im Browser, ohne Download:** [Werkzeug starten](https://valtyrol.github.io/ki-sichtbarkeits-check/)

Am besten am Computer. Das Werkzeug arbeitet mit privaten Fenstern und kopierten Texten, am Handy ist das mühsam.

Oder als Datei zum Speichern auf Ihrem Gerät:

1. Laden Sie die aktuelle Fassung herunter: [`fassungen/v1.4/ki-sichtbarkeits-check-v1.4.html`](fassungen/v1.4/ki-sichtbarkeits-check-v1.4.html). Auf der Dateiseite oben rechts auf das Download-Symbol klicken.
2. Öffnen Sie die Datei mit einem Doppelklick. Sie läuft in Ihrem Browser, ohne Installation und ohne Konto.
3. Beginnen Sie mit dem **Startcheck**: vier kurze Schritte, am Ende Ihr Startpunkt. Den vollständigen Test erreichen Sie von dort aus jederzeit.

**Empfohlene Browser:** Brave, Chrome, Firefox und Vivaldi, am Mac auch Safari und DuckDuckGo. In Microsoft Edge läuft das Werkzeug nicht immer einwandfrei.

**Weitergeben:** am besten per Link auf diese Seite. Als Mailanhang landet die Datei oft im Spamfilter oder löst eine Warnung aus.

## So sieht es aus

Die Bilder zeigen Fassung v1.4 an erfundenen Musterbetrieben.

![Startcheck, Schritt 2: Google-Profil](dokumente/bilder/startcheck-google-profil.png)

*Startcheck, Schritt 2: drei kurze Fragen zum Google-Profil. Darunter steht der Befund mit der Stelle im Leitfaden, an der es weitergeht.*

![Startcheck: Ihr Startpunkt](dokumente/bilder/startcheck-startpunkt.png)

*Am Ende des Startchecks: der Startpunkt mit höchstens drei nächsten Schritten. Fragen an den Webdienstleister sind zum Kopieren vorbereitet.*

![Vollständiger Test: Betrieb und Fragen](dokumente/bilder/test-betriebsdaten.png)

*Der vollständige Test, Schritt 1: Angaben zum Betrieb. Die Felder mit Stern werden in die Gästefragen eingesetzt. Danach wählen Sie bis zu drei Fragen aus dem Fragenpool der Tirol Werbung oder formulieren eine eigene.*

![Vollständiger Test: eine Frage an ChatGPT](dokumente/bilder/test-frage.png)

*Der vollständige Test, Schritt 2: Das Werkzeug setzt die Gästefrage zusammen. Sie kopieren sie in den KI-Assistenten und fügen die Antwort wieder ein. Die beiden Haken stellen sicher, dass mit Websuche und im privaten Fenster getestet wird.*

![Vollständiger Test: Plattformvergleich](dokumente/bilder/test-plattformvergleich.png)

*Der vollständige Test: dieselben Gästefragen an vier KI-Assistenten. Die Werte stehen nebeneinander, weil die Systeme verschieden arbeiten. Sie sind kein Ranking. Logos und Werte sind im Bild unkenntlich gemacht.*

## Ihre Daten

Das Werkzeug arbeitet ausschließlich in Ihrem Browser. Es sendet nichts an einen Server und lädt nichts nach. Ihr Arbeitsstand bleibt auf Ihrem Gerät und lässt sich über „Neuer Test“ löschen. Es gibt keine Benutzerkonten. VALTYROL erhält Ihre Eingaben nicht. Eine Frage geht erst dann an einen KI-Anbieter, wenn Sie sie selbst dort einfügen. Ab dann gelten die Datenschutzbestimmungen dieses Anbieters.

Im Startcheck liest das Werkzeug die Kennung Ihres Browsers aus (Browser und Betriebssystem), um die passende Tastenkombination zu zeigen. Sie wird weder gespeichert noch übertragen. Eine eingefügte robots.txt wertet das Werkzeug ebenfalls nur in Ihrem Browser aus. Seiten wie die Google-Suche öffnet es erst, wenn Sie auf den Knopf klicken. Was Sie dort sehen, liest das Werkzeug nicht mit.

Öffnen Sie das Werkzeug über den Link „Werkzeug starten“, liefert GitHub die Seite aus. GitHub sieht dabei den Seitenaufruf wie bei jeder Website, Ihre Eingaben sieht es nicht. Wer auch das vermeiden will, lädt die Datei herunter.

## Fassungen

| Fassung | Datum | Kern der Änderung |
|---|---|---|
| [v1.4](fassungen/v1.4/) | 30.11.2026 | Startcheck als Einstieg, Browsererkennung mit Anleitung für das private Fenster, Verweise auf die Leitfäden |
| [v1.3](fassungen/v1.3/) | 24.11.2026 | Fehlerbehebungen in Erkennung und Bewertung, neue Bewertungsregeln bei nicht genannten Betrieben |
| [v1.2](fassungen/v1.2/) | 26.08.2026 | Lizenzhinweis vervollständigt |

Je Fassung liegen die ausführbare HTML-Datei und die Quelldatei (`.jsx`) bereit. Die Einzelheiten stehen in der [Änderungshistorie](dokumente/Aenderungshistorie_v1.4.pdf). Welche Zusagen das Werkzeug einhält und wie sie geprüft werden, beschreibt die [Wertedokumentation](dokumente/Wertedokumentation_EVR_v1.4.pdf).

Gespeicherte Sitzungen aus früheren Fassungen werden weiter gelesen. Stammen Bewertungen aus v1.2 oder früher, weist der Bericht darauf hin.

## Wertebasiert entwickelt (IEEE 7000)

Das Werkzeug beschreibt, wie KI-Systeme über Betriebe sprechen. Ohne geklärte Werte entsteht dabei schnell ein Ranking, das bloßstellt. Deshalb wurde es nach Value-based Engineering entwickelt, dem Vorgehen der Norm ISO/IEC/IEEE 24748-7000:2022, bekannt als IEEE 7000:

- **Beteiligte erfasst:** Gäste, Betriebe, Tirol Werbung, Fachleute, andere Anbieter am Markt und die KI-Plattformen.
- **Neun Grundwerte abgeleitet:** Authentizität, Fairness, Transparenz, Respekt vor Fachwissen, Verhältnismäßigkeit, Datensouveränität, Wertschätzung, Faktentreue und Quellentransparenz.
- **In 15 überprüfbare Anforderungen übersetzt** (Ethical Value Requirements, EVR), dazu ein Prüfverfahren mit 25 Punkten.

So wurden Werte zu Entscheidungen im Werkzeug:

| Wert | Entscheidung im Werkzeug |
|---|---|
| Datensouveränität | Alles läuft im Browser. Kein Server, keine nachgeladenen Dateien (EVR-07, EVR-15). |
| Fairness | Keine KI bewertet ihre eigene Antwort. Die Einordnung kommt immer von einer anderen Plattform (EVR-14). |
| Wertschätzung | Bewertet wird die Darstellung in der KI, nie der Betrieb. Kein Ranking, keine Mitbewerber (EVR-06, EVR-08). |
| Authentizität | Die Testfragen sind wie echte Gästefragen formuliert. Sie verraten nicht, dass getestet wird (EVR-01). |

Entstanden ist das Werkzeug 2026 in einem Pilot mit drei Tiroler Partnern auf drei Ebenen: Kleinbetrieb, Hotel, Tourismusverband. Ein externes Fachreview ist eingeflossen. Jede Anforderung steht mit Umsetzung und Prüfkriterium in der [Wertedokumentation](dokumente/Wertedokumentation_EVR_v1.4.pdf). Das Werkzeug ist nach diesem Vorgehen entwickelt. Eine Zertifizierung des Werkzeugs ist damit nicht verbunden.

## Was das Werkzeug leistet und was nicht

Das Werkzeug liefert eine erste Einschätzung als Arbeitsgrundlage. KI-Antworten ändern sich laufend, zwei Durchläufe derselben Frage können verschieden ausfallen. Für Ergebnisse gibt es keine Garantie. Das Werkzeug ist keine Rechts-, Steuer- oder Fachberatung. Die Nutzung erfolgt auf eigene Verantwortung.

## Lizenz und Namensnennung

Das Werkzeug steht unter der Lizenz [Creative Commons Namensnennung 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.de). Sie dürfen es weitergeben und bearbeiten, auch kommerziell. Bedingung ist die Namensnennung in dieser Form:

> „Entwickelt von VALTYROL FlexCo im Auftrag der Tirol Werbung“

dazu ein Hinweis auf die Lizenz samt Link. Bei Veränderungen geben Sie an, dass Änderungen vorgenommen wurden. Marken- und Namensrechte sind nicht mitlizenziert: Die Bezeichnung „VALTYROL“ darf nicht zur Kennzeichnung bearbeiteter Fassungen verwenden werden. Einzelheiten in [`NOTICE.md`](NOTICE.md).
