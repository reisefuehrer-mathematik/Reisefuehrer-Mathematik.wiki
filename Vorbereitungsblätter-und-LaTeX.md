Im Folgenden sei beschrieben, wie der LaTeX-Code für Vorbereitungsblätter aussieht und welche Befehle dafür relevant sind.
Dabei bezeichnet `<Kapitel>` das Kapitel, für das das Vorbereitungsblatt ist und `<kapitel>` ist der Name des Kapitels in Snake-Case und mit bereinigten Umlauten. Schrieben wir also das Kapitel "Einführung in Funktionen", so wäre im folgenden `<Kapitel>` gleich "Einführung Funktionen" und `<kapitel>` gleich "einfuehrung_in_funktionen". Des Weiteren bezeichne `<Nr>` die _zweistellige_ Blattnummer des Vorbereitungsblattes. Für Vorbereitungsblatt 2 wäre `<Nr>` also 02.

# Dokument
Die LaTeX-Datei ist in dem Ordner `vorbereitungsblaetter/<kapitel>/` mit dem Namen `blatt<Nr>.tex` zu erstellen.
Ausgangspunkt jedes Vorbereitungsblatts ist der Code:
```latex
\def\pathToMain{../../buch/}
\documentclass[]{uebungsblatt}
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage[ngerman]{babel}

\usepackage{mathdef}
\usepackage{tikzdef}

\sheet{Vorbereitungsblatt <Nr>}
\title{<Hier ein Titel für das Vorbereitungsblatt>}
\topic{\getchaptername{<kapitel>}}
\chapternum{\getchapternum{<kapitel>}}

\begin{document}
\maketitle
\begin{contents}
    <Hier eine kurze Zusammenfassung des Inhaltes, der in diesem Blatt behandelt wird.>
\end{contents}

% Hier kommt später der Inhalt rein

\end{document}
```

In diesem Codeabschnitt sind bereits eine Reihe neuer Befehle versteckt, die dazu dienen, uns das Leben einfacher zu machen.
Der Befehl `\def\pathToMain{../../buch/}` **muss** definiert werden **bevor** die Dokumentenklasse gesetzt wird.
Er sagt der Klasse, in welchem Ordner sich die Dateien des Buches befinden. Diese Information verwenden wir unter anderem, um anschließend mit `\getchaptername` und `\getchapternum` den Kapitelnamen und die Kapitelnummer zu laden, wie sie im Buche stehen. Das bedeutet, dass wir, wenn wir die Kapitelstruktur in der Zukunft ändern sollten, die Vorbereitungsblätter nicht anpassen müssen. Sie übernehmen automagisch die korrekte Kapitelnummerierung, wenn sie das nächste mal kompiliert werden.
Damit die Informationen korrekt angezeigt werden können, muss allerdings zuvor das Buch kompiliert werden.

Die Befehle `\sheet` und `\title` setzen lediglich die entsprechenden Informationen, damit `\maketitle` diese im Header anzeigen kann.