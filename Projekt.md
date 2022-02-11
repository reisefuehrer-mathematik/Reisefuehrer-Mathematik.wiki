# Zum Reiseführer Mathematik beitragen
Zuerst möchten wir uns ganz herzlich für dein Interesse am Reiseführer Mathematik bedanken.

Im Folgenden stehen ein paar Leitlinien dafür, wie du dich am besten und schnellsten in das Projekt einlebst und produktiv mitarbeiten kannst.
Die Leitlinien sind dabei lediglich als Hinweise zu verstehen. Wenn du mit bestimmten Sachen schon Erfahrung hast und weißt,
wie es für dich am besten geht, dann kannst du diese Stellen natürlich überspringen.


## Wie kann ich Helfen?
Nicht jeder wird auf dieselbe Weise an diesem Projekt arbeiten, daher haben wir die Leitlinien grob geteilt in Autoren, Lehrer, Korrektoren und andere.
Gehe einfach zu dem Unterkapitel, dass dir entspricht. Wenn du mehrere Rollen übernehmen willst, ist das natürlich auch möglich.

*In **keiner** dieser Rollen erwarten oder gar verlangen wir, dass du regelmäßig Arbeit in das Projekt steckst. Es handelt sich selbstverständlich um ein privates Freizeitprojekt. Aber jedwede Form von Unterstützung ist sehr gerne gesehen.*

Rolle                   | Beschreibung
------------------------|--------------
[Lehrer](#lehrer)       | Als Lehrer sind wir gespannt auf deine Erfahrungen damit, den Stoff zu unterrichten. Welche Erklärungen verstehen Schüler, welche eher nicht? Anmerkungen, wenn wir Schulstoff vergessen haben oder unzureichend erklären sollten, sind natürlich ebenfalls gerne gesehen.
[Korrektor](#korrektor) | Korrektoren können über das Buch und dazugehörige Aufgaben lesen und jedwede Fehler oder Unklarheiten anmerken.
[Autor](#autor)         | Autoren schreiben die Inhalte des Buches und denken sich die Aufgaben dazu aus. Du kannst entweder ein (Unter-/) Kapitel für dich selbst übernehmen oder mit anderen Autoren zusammen arbeiten.

### Lehrer
Mögliche Aufgaben:
 * Feedback zu Kapitelplanung geben (für die geplanten Inhalte siehe [[hier|Lehrbuch]])
 * Beratung während des Schreibens
 * Über den neuesten Release lesen und Probleme mit den aktuellen Erläuterungen ansprechen
     - Was ist noch nicht gut genug erklärt?
     - Was ist zu ausführlich erklärt?
     - Was ist zu abstrakt / nicht anschaulich genug?
     - In welchen Bereichen könnten Schüler Probleme beim lesen haben (z. B. zu schwere Sprache oder fälschlich vorausgesetztes Wissen)
     - ...
 * Aufgaben in den Aufgabenblöcken schwer / leichter als angemerkt
 * Aufgaben in den Aufgabenblöcken üben den gelehrten Stoff nicht gut genug / zu ausführlich
 * Aufgaben der Vorbereitungsblätter unpassend / eine sinnvolle Aufgabe fehlt zu einem bestimmten Punkt
 * Feedback darüber, ob der gewählte Aufgabentyp (Freitext, Lückentext, Ankreuzaufgabe, ...) für jeweilige Vorbereitungsaufgaben passend ist

Relevante Links:
 * [[Wie merke ich Fehler/Probleme/Ideen an? | Anmerkungen]]

### Korrektor
Mögliche Aufgaben:
 * Über den neuesten Release lesen und Probleme mit den Texten ansprechen
     - Rechtschreib- und Grammatikfehler
     - Verwendet ein Kapitel Vorwissen, dass in den Kapiteln davor noch nicht eingeführt wurde?
     - Fehlerhafte Verweise
     - ...

Relevante Links:
 * [[Wie merke ich Fehler/Probleme/Ideen an? | Anmerkungen]]

### Autor
Mögliche Aufgaben:
 * Entwurf und Planung von Kapiteln
 * Ausformulierung geplanter Kapitel (bzw. Unterkapitel) -- dies geht alleine oder in einem Team
 * Anmerkungen der Korrektoren und Lehrer prüfen und einpflegen (ggf. unter Absprache mit andern Autoren)
 * Stellen von sinnvollen Aufgaben für die Vorbereitungsblätter (typischer Weise nachdem das entsprechende Kapitel geschrieben und Reviewed wurde)
 * Stellen von Aufgaben für die Aufgabenblöcke (typischer Weise nachdem das entsprechende Kapitel geschrieben und Reviewed wurde)

Relevante Links:
 * [Wie setze ich meine Arbeitsumgebung auf?](#arbeitsumgebung-aufsetzen-und-kompilieren)
 * [Erste Schritte, wenn die Arbeitsumgebung aufgesetzt ist](#erste-schritte)
 * [Woher weiß ich, woran ich arbeiten kann?]()
 * [Wie ist das Projekt strukturiert?](#projektstruktur)
 * [[Code Guidelines | Code-Guidelines]]

#### Arbeitsumgebung aufsetzen und kompilieren
Wenn du das Projekt selbst kompilieren und bearbeiten möchtest, solltest du deine Arbeitsumgebung entsprechend aufsetzen.
Hier findest du sowohl die minimalen Requirements als auch empfohlene Tools.
Insbesondere benötigst du in jedem Fall texlive (<https://tug.org/texlive/>). Wir haben MiKTeX nicht getestet.
Es ist möglich aber nicht garantiert, dass es funktioniert.

<table> <tbody> <tr> <td rowspan="2">VSCode<br>(Empfohlen)</td> <td> Benötigt:<br> <ol> <li>VSCode (<a href="https://code.visualstudio.com/Download">https://code.visualstudio.com/Download</a>)</li> <li>Die Extension <code>james-yu.latex-workshop</code> (in VSCode unter <code>View > Extensions</code> nach der Extension suchen)</li> </ol> </td> </tr> <tr> <td> Kompilieren:<br> <ol> <li>Öffne die Datei, die du kompilieren möchtest</li> <li>Wenn du sie änderst und die Änderungen speicherst, wird sie neu kompiliert.</li> <li>Die kompilierte PDF liegt in <codeout/&lt;pfad&gt;/&lt;dateiname&gt;.pdf</code> wobei <code>&lt;pfad&gt;/&lt;dateiname&gt;.tex</code> die geöffnete Datei ist.</li> </ol> </td> </tr> <tr> <td rowspan="2">Makefile</td> <td> Benötigt:<br> <ol> <li>Gnu Make: <code>TODO: Instruktionen</code></li> </ol> </td> </tr> <tr> <td> Kompilieren:<br> <ol> <li><code>make book</code> aus dem root-Verzeichnis des Repos aufrufen</li> <li>Das Kompilat liegt in dem Verzeichnis <code>out</code></li> </ol> </td> </tr> <tr> <td>Andere</td> <td> Beachte:<br> <ol> <li>Die Umgebungsvariable <code>TEXINPUTS</code> muss das Repo und den Ordner <code>buch</code> beinhalten</li> </ol> </td> </tr> </tbody> </table>

# Projektstruktur
Die Ordnerstruktur ist so gewählt, dass sie die Projektstruktur nachempfindet.
## Buch
`TODO`

## Aufgabenblöcke
Aufgabenblöcke zu den jeweiligen Kapitel finden sich im Ordner `aufgabenbloecke`. Hier liegt eine Datei mit dem Namen des Kapitels,
die das Gesamtdokument für den Aufgabenblock bildet. In dem Ordner, der ebenfalls den Namen des Kapitels trägt, findet man dann die
Aufgaben selbst nach den Vorbereitungsblättern gruppiert.
_Zum Beispiel_ ist der Aufgabenblock zum Kapitel Abbildungen in `aufgabenbloecke/abbildungen.tex` definiert. Diese fasst allerdings
lediglich die Dateien `aufgabenbloecke/abbildungen/blattXX.tex` zusammen.
`TODO`
