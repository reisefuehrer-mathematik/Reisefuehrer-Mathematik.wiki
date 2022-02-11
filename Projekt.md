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
``TODO``

### Korrektor
``TODO``

### Autor
#### Arbeitsumgebung aufsetzen und kompilieren
Wenn du das Projekt selbst kompilieren und bearbeiten möchtest, solltest du deine Arbeitsumgebung entsprechend aufsetzen.
Hier findest du sowohl die minimalen Requirements als auch empfohlene Tools.
Insbesondere benötigst du in jedem Fall texlive (<https://tug.org/texlive/>). Wir haben MiKTeX nicht getestet.
Es ist möglich aber nicht garantiert, dass es funktioniert.

##### VSCode (Empfohlen) ``TODO: Ja?``
Benötigt:
 1. VSCode (<https://code.visualstudio.com/Download>)
 1. Die Extension `james-yu.latex-workshop` (in VSCode unter `View > Extensions` nach der Extension suchen)

Kompilieren:
 1. Öffne die Datei, die du kompilieren möchtest
 2. `Strg+Shift+P > LaTeX Workshop: Build with recipe > pdflatex ➞ bibtex ➞ pdflatexd × 2`
 3. Wenn du gefragt wirst `Which file to build?` wähle `Subfiles package root file`
 4. Die kompilierte PDF liegt in `out/<pfad>/<dateiname>.pdf` wobei `<pfad>/<dateiname>.tex` die geöffnete Datei ist.

##### Makefile
Benötigt:
 1. Gnu Make: `TODO: Instruktionen`

Kompilieren:
 1. `make book` aus dem root-Verzeichnis des Repos aufrufen
 2. Das Kompilat liegt in dem Verzeichnis `out`

##### Andere (TeXworks, Texmaker, TeXstudio, ...)
`TODO: Instruktionen`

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
