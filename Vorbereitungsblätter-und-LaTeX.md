Im Folgenden sei beschrieben, wie der LaTeX-Code für Vorbereitungsblätter aussieht und welche Befehle dafür relevant sind.
Dabei bezeichnet `<Kapitel>` das Kapitel, für das das Vorbereitungsblatt ist und `<kapitel>` ist der Name des Kapitels in Snake-Case und mit bereinigten Umlauten. Schrieben wir also das Kapitel "Einführung in Funktionen", so wäre im folgenden `<Kapitel>` gleich "Einführung in Funktionen" und `<kapitel>` gleich "einfuehrung_in_funktionen". Des Weiteren bezeichne `<Nr>` die _zweistellige_ Blattnummer des Vorbereitungsblattes. Für Vorbereitungsblatt 2 wäre `<Nr>` also 02.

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

# Lösungsdokumente
Wer Aufgaben schreibt möchte sicher auch die Lösungen verfassen. In unserem Fall ist es dank LaTeX-Magie (:magic_wand:) trivial.
Der Dokumentenklasse muss lediglich der Parameter `solution` übergeben werden:
```latex
\documentclass[solution]{uebungsblatt}
```

# Text-Kästen (mir fällt gerade kein besserer Name an, darf gerne angepasst werden)
 - **Inhaltsangabe**
    ```latex
    \begin{contents}
        Von diesem Block sollte es nur einen ganz am Anfang des Dokumentes geben.
    \end{contents}
    ```
    ![inhaltsbox](https://user-images.githubusercontent.com/10571857/164975463-6d0ec31a-b83c-4acf-8a48-897a2174090a.png)
    
 - **Video**
    ```latex
    \video{Titel des Videos}{X}{Kapitel \ref{ext:sec:<name>} (ab Seite \pageref{ext:sec:<name>})}{<url>}
    ```
   ![videobox](https://user-images.githubusercontent.com/10571857/164975474-a3559944-d5a8-4394-b84a-0ecfb4bdd91d.png)

 - **Definition**
    ```latex
    \begin{definition}
        Definition wie sie im Buche steht.
    \end{definition}
    ```
    ![definitionbox](https://user-images.githubusercontent.com/10571857/164975485-65d8645c-0ac6-45ce-8069-b3a0c350ceba.png)

 - **Theorem**
    ```latex
    \begin{theorem}
        Lemma wie es im Buche steht.
    \end{theorem}
    ```
    ![theorembox](https://user-images.githubusercontent.com/10571857/164975496-60501cad-8b3b-4e68-b639-096b6e572368.png)


 - **Bemerkung**
    ```latex
    \begin{remark}
        Beispiel wie es im Buche steht.
    \end{remark}
    ```
   ![bemerkungbox](https://user-images.githubusercontent.com/10571857/164975505-e8ef49d2-b8ec-47bf-a2c8-89618a3ae270.png)


# Aufgabentypen
Um eine Aufgabe zu definieren, muss diese in einer `exercise`-Umgebung stehen.
Nachfolgend findet sich eine Auflistung aller vordefinierten Aufgabentypen mit Beispielen.

 1. **Textaufgaben**
    ```latex
    \begin{exercise}
        Beschreibe die Aufgabe hier.
        \begin{answerbox}[.5in]
            Und hier kommt dann die Lösung rein
        \end{answerbox}
    \end{exercise}
    ```
    Aufgabe | Lösung
    --------|-------
    ![textaufgabe](https://user-images.githubusercontent.com/10571857/164974743-9865c9f5-6293-4875-83b8-9c43884a03ea.png) | ![textaufgabe_loesung](https://user-images.githubusercontent.com/10571857/164974742-6c3b2631-24bb-4d95-8c81-b92d593d8bee.png)
    
 1. **Fließtext mit Auswahl**
    ```latex
    \begin{exercise}
        Dies ist ein \textchoice[1]{Waschbär, Lückentext}.
    \end{exercise}
    ```
    Aufgabe | Lösung
    --------|-------
    ![fliesstext_auswahl](https://user-images.githubusercontent.com/10571857/164974736-0390e5d4-9a52-42a1-9407-8c2d2a6c11f9.png) | ![fliesstext_auswahl_loesung](https://user-images.githubusercontent.com/10571857/164974737-357e8e22-317d-47c5-998d-2b99c15a942f.png)

 1. **Lückentext**
    ```latex
    \begin{exercise}
        \begin{blanktext}
            Dies ist ein \blank{4cm}{Lückentext}.
            \phony{Waschbär}
        \end{blanktext}
    \end{exercise}
    ```
    Aufgabe | Lösung
    --------|-------
    ![lueckentext_loesung](https://user-images.githubusercontent.com/10571857/164974698-b7a3c0c5-9935-451d-84b4-f30f41aa9d97.png) | ![lueckentext](https://user-images.githubusercontent.com/10571857/164974699-7d3210c3-620c-4a71-969c-eea31811db87.png)

 1. **Multiple Choice**
    ```latex
    \begin{exercise}
        Welche der folgenden Aussagen stimmen?
        \begin{multiplechoice}
            \item Alle
            \citem Diese
            \item Keine
            \item Alle drei
        \end{multiplechoice}
    \end{exercise}
    ```
    Aufgabe | Lösung
    --------|-------
    ![multichoice](https://user-images.githubusercontent.com/10571857/164974623-514820c8-7321-4448-a64b-754c121ebde1.png) | ![multichoice_loesung](https://user-images.githubusercontent.com/10571857/164974624-e711e281-7685-4668-b766-9051823f3a66.png)

