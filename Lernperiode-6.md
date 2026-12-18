# Lern-Periode 6
<!--
**ANLEITUNG**

Dies ist die Vorlage für die Dokumentation einer Lernperiode. Hinweise an Sie
als Lernende:n stehen in solchen HTML-Kommentaren. Sie sind nur in der
Quellcode-Ansicht sichtbar.
Diese Blöcke können Sie entfernen oder zur Orientierung stehen lassen.

1.  Passen Sie die Nummer der Lernperiode an.
2.  Passen Sie den Namen an.
3.  Passen Sie den Zeitraum an. Achten Sie auf das Datumsformat tt.mm.jjjj
4.  Füllen Sie die Grobplanung aus in den Abschnitten Noten, Veränderungen,
    Projekte und Generelle Ziele. Behalten Sie alle Abschnitte bei.
5.  Erstellen Sie Platzhalter für die Tagesplanungen der Lernperiode.
6.  Planen Sie den ersten Arbeitstag.
7.  Löschen Sie allfällige Anweisungs-Blöcke, die Sie nicht mehr haben wollen.
8.  Speichern Sie die Datei und publizieren Sie sie (`git push`).
-->

- Name: Timon Studer
- Zeitraum: 23.10.2026 bis 18.12.2026

## Grob-Planung

### Noten
<!--
Wo stehen Sie mit Ihren Noten? In welchen Modulen waren Sie besonders stark;
in welchen sind die ungenügend? Welche davon sind besonders wichtig?
-->

Ich stehe gut mit meinen Noten. Die Note, die ich bereits zurückerhalten habe, war sehr gut. Bei den anderen LBs habe ich ebenfalls ein gutes Gefühl.

### Veränderungen
<!--
Was möchten Sie generell im Vergleich zur letzten Lernperiode anpassen?
-->

Ich möchte versuchen, generell weniger KI zu nutzen.

### Projekte / neue Technologien
<!--
Was für Projekte/neue Technologien möchten Sie gerne in dieser Lernperiode lernen?
Verlinken Sie zu den GitHub Repos Ihrer Projekte.
(Können Sie später nach und nach einfügen.)
-->

Repo: [Taviro42/maze-solver](https://github.com/Taviro42/maze-solver)

Das Projekt schreibe ich in C# als Console-App. Das Labyrinth speichere ich als 2D-Array, und den kürzesten Weg suche ich mit einer Breitensuche (BFS), die mit einer Queue arbeitet. Mein Ziel ist, dass ich am Ende einen funktionierenden Solver habe und verstehe, wie BFS funktioniert und warum sie den kürzesten Weg findet.

### Generelle Ziele
<!--
Was haben Sie für klare und messbare Ziele in dieser Lernperiode?
-->

- Das Programm liest ein Labyrinth aus einer Textdatei in ein 2D-Array ein und gibt es im Terminal aus
- Eine selbst geschriebene Breitensuche findet den kürzesten Weg vom Start zum Ziel
- Die Ausgabe zeigt das Labyrinth mit dem markierten kürzesten Weg und die Länge des Wegs
- Der Solver funktioniert mit mindestens 5 verschiedenen Test-Labyrinthen, darunter eines ohne Lösung, bei dem eine verständliche Meldung erscheint
- Ich kann im README in eigenen Worten erklären, wie BFS funktioniert und warum sie den kürzesten Weg findet
- Den gesamten Code schreibe ich selbst, ohne KI-generierten Code zu übernehmen

## Tagesplanungen
<!--
Planen Sie die Lernperiode. Dazu planen Sie Arbeitspakete (jeweils für den
kommenden Arbeitstag) und erstellen am Ende jedes Tages eine kurze Reflexion.

Wenn Sie an einem Tag gefehlt haben, schreiben Sie direkt unter die
Tagesüberschrift eines dieser Schlüsselwörter allein auf eine Zeile:
absence, absent, Absenz, abwesend, krank, Krankheit.
-->

### Planung 23.10.2026
<!--
Planen Sie 3 bis 5 **klar messbare** Arbeitspakete.
Umfang: ca. 30 - 60 Minuten je Arbeitspaket
Markieren Sie beendete Arbeitspakete mit einem x.

Beispiele:
- [ ] noch nicht erledigte Aufgabe
- [x] erledigte Aufgabe
-->

- [x] Das neue Projekt grob planen
- [x] Die Test-Labyrinthe erstellen
- [ ] Einlesen der Dateien, Speichern als 2D-Array und Ausgabe im Terminal


#### Tagesreflexion
<!--
Mögliche Themen: Was lief erstaunlich gut/schlecht? Wo ging der Plan nicht auf
und wieso? Was konnten Sie daraus für Ihr Vorgehen lernen?
Nicht wiederholen, was die Checkboxen schon aussagen.
Umfang: 50 - 100 Wörter (ungefähr 3 - 6 Sätze)
-->

Die Test-Labyrinthe sind erstellt. Ich habe mit der Funktion ReadMazeFile() begonnen, komme aber bei der Konvertierung zu einem 2D-Array nicht weiter. Der aktuelle Fehler ist: System.IndexOutOfRangeException.

### Planung 30.10.2026

- [x] Konvertierung zum 2D-Array fertigstellen
- [ ] Recherche, um die Frage "Ist BFS der Algorithmus, den ich für dieses Projekt nutzen möchte?" zu beantworten
- [ ] Recherche, um die Frage "Wie funktioniert der Algorithmus, den ich für dieses Projekt nutzen möchte, und wie implementiere ich ihn in .NET?" zu beantworten
- [ ] Die Ergebnisse der Recherche in eigenen Worten aufschreiben

- [x] Unit-Test für die ReadMazeFile()-Methode


#### Tagesreflexion

Die ReadMazeFile()-Methode funktioniert. Die Solution ist nun in ein App- und ein Test-Projekt aufgeteilt. Ausserdem habe ich die '.gitignore' geschrieben und einen Unit-Test für ReadMazeFile(maze1.txt) erstellt.

Der Unit-Test hat ziemlich lange gedauert: zum einen wegen des Setups der Solution, damit die beiden Projekte richtig referenziert sind, und zum anderen, um herauszufinden, wie ich die beiden Arrays in der Test-Methode richtig vergleiche (Assert.AreSequenceEqual()).

Mit der Recherche bin ich noch nicht fertig geworden. Ich setze sie nächstes Mal fort.

### Planung 06.11.2026

- [x] Recherche, um die Frage "Ist BFS der Algorithmus, den ich für dieses Projekt nutzen möchte?" zu beantworten
- [x] Recherche, um die Frage "Wie funktioniert der Algorithmus, den ich für dieses Projekt nutzen möchte, und wie implementiere ich ihn in .NET?" zu beantworten
- [x] Vollständige Planung, wie ich den Algorithmus im Code implementiere
- [x] Die Ergebnisse der Recherche in eigenen Worten aufschreiben

#### Tagesreflexion

**Breadth-First Search:**
Er besteht aus drei Teilen:

1. Die Queue: Das sind die Zellen, die gerade darauf warten, erkundet zu werden.
2. Die Visited-Liste: Sie sorgt dafür, dass Zellen nicht mehr als einmal erkundet werden.
3. Die Came-from-Liste: Sie ist dafür da, dass der Weg zurückgebaut werden kann, wenn das Ende gefunden wurde.

Der Algorithmus geht systematisch und zuerst horizontal durch alle Zellen und dann von denen aus zu den verbundenen Zellen.

Der Plan zur Implementierung steht in Form eines Pseudocodes, der den Algorithmus Schritt für Schritt spezifisch für meine Labyrinth-Anwendung beschreibt.

### Planung 20.11.2026

- [x] Implementierung des Algorithmus nach dem Plan vom letzten Mal
- [ ] Unit-Test für ein lösbares Labyrinth, bei dem eine Liste mit dem Pfad zurückgegeben wird
- [ ] Unit-Test für ein unlösbares Labyrinth, bei dem null zurückgegeben wird

#### Tagesreflexion

Heute habe ich die Implementierung des Algorithmus abgeschlossen. Ich brauchte nochmals Zeit, um meinen Plan von vor zwei Wochen zu verstehen. Ich habe die Methode und ihren Unit-Test ebenfalls geändert, damit die Aussenwände nicht mit ausgelesen werden. Das Testing der Algorithmus-Methode ist noch Work in Progress.

### Planung 27.11.2026

- [ ] Unit-Test für ein lösbares Labyrinth, bei dem eine Liste mit dem Pfad zurückgegeben wird
- [ ] Unit-Test für ein unlösbares Labyrinth, bei dem null zurückgegeben wird
- [ ] Eine Methode zum Ausgeben des Labyrinths in der Konsole


#### Tagesreflexion

Heute habe ich nicht am Projekt gearbeitet, sondern die Zeit für Arbeiten in anderen Modulen genutzt. Deshalb sind die geplanten Arbeitspakete noch offen. SolveBfs() ist noch nicht fertig: Es gibt erst die Queue und den Startpunkt. Die Schleife, die Prüfung der Nachbarn und das Zurückbauen des Pfads fehlen noch. Die Unit-Tests kann ich erst schreiben, wenn die Methode fertig ist. Deshalb plane ich für nächstes Mal zuerst den Abschluss von SolveBfs() ein und schiebe die Ausgabe-Methode nach hinten.


### Planung 04.12.2026

- [x] SolveBfs() fertigstellen: While-Schleife mit Prüfung der Nachbarn (Rand, Wand, Visited) und Came-from-Liste
- [x] Den Pfad über die Came-from-Liste zurückbauen und zurückgeben, null wenn E nicht erreicht wird
- [ ] Unit-Test für maze1: SolveBfs() gibt einen Pfad mit 13 Zellen zurück
- [ ] Unit-Test für maze3 (unlösbar): SolveBfs() gibt null zurück


#### Tagesreflexion

SolveBfs() ist fertig, hat aber die ganze Zeit gebraucht. Die Methode war viel grösser und schwieriger zu verstehen, als ich gedacht hatte. Vor allem das Zurückbauen des Pfads über die Came-from-Liste habe ich lange nicht verstanden. Ich habe mir deshalb mehrmals von der KI erklären lassen, wie die Teile zusammenspielen. Das widerspricht etwas meinem Ziel, weniger KI zu nutzen, aber den Code habe ich selbst geschrieben. Ich merke, dass ich mich mit dem Projekt etwas überschätzt habe. Für die letzten zwei Termine plane ich deshalb kleinere Schritte und konzentriere mich auf die wichtigsten Ziele.


### Planung 11.12.2026

- [x] Brainstorming zu einem neuen Projekt: natives Overlay unter Linux (Wayland)
- [x] Über Tools, Sprachen usw. entscheiden, die ich für das Projekt nutze
- [ ] Mit einem einfachen Projekt in QML (Quickshell) anfangen

#### Tagesreflexion

Heute habe ich nicht am Maze-Solver gearbeitet, sondern ein neues Projekt geplant: ein eigenes Tool zum Auswählen eines Bildschirmbereichs, ähnlich wie das Snipping Tool, als Overlay unter Wayland. Eigentlich wollte ich das Backend in C# schreiben. Dabei habe ich gelernt, dass C# nicht direkt im QML von Quickshell laufen kann, sondern nur als separater Prozess. Deshalb nehme ich vorerst Python als Backend und baue es so auf, dass ein späterer Wechsel zu PySide6 wenig Aufwand ist. Ein Referenzprojekt, das ich gefunden habe, ist vermutlich grösstenteils KI-generiert, darum nutze ich es nur als Hinweis. Die Recherche hat die ganze Zeit gebraucht, mit dem Programmieren habe ich noch nicht angefangen.


### Planung 18.12.2026

- [ ] Unit-Test für maze1: SolveBfs() gibt einen Pfad mit 13 Zellen zurück
- [ ] Unit-Test für maze3 (unlösbar): SolveBfs() gibt null zurück
- [ ] Eine Methode, die das Labyrinth mit dem markierten Pfad und der Weglänge in der Konsole ausgibt

#### Tagesreflexion

Heute habe ich ebenfalls am neuen Projekt vom letzten Mal weitergearbeitet. Ich habe vor allem die Dokumentation und den Code des Referenzprojekts gelesen und mir selbst Übungsprobleme gestellt. Auch am Maze-Solver habe ich gearbeitet, bin aber noch nicht ganz fertig. Ich habe vor, ihn in den Ferien fertigzustellen. Es ist nur noch etwa eine Stunde Arbeit, deshalb denke ich trotzdem, dass ich gut vorangekommen bin.

<!--
Fügen Sie hier die weiteren Tage der Lernperiode ein.
-->

## Lernperiode Reflexion
<!--
Am Ende der Lernperiode schreiben Sie eine Reflexion über die gesamte Lernperiode.
Mögliche Themen: Wie gut passt Ihr Endresultat zu dem, was Sie sich vorgenommen
hatten? Unterm Strich, was ist Ihr grösstes Lernresultat? Was nehmen Sie für die
Zukunft mit aus dieser Lernperiode?
Umfang: 100 - 200 Wörter (ungefähr 6 - 12 Sätze)
-->

Mein Ziel war ein funktionierender Maze-Solver mit einer selbst geschriebenen Breitensuche. Das Einlesen der Labyrinthe und die Methode SolveBfs() sind fertig, es fehlen aber noch die Unit-Tests für den Algorithmus und die Ausgabe in der Konsole. Ganz erreicht habe ich mein Ziel also nicht, ich möchte das Projekt aber in den Ferien abschliessen.

Die Zeit für die einzelnen Arbeitspakete konnte ich diesmal gut abschätzen. Wenn etwas länger gedauert hat, habe ich die Planung für den nächsten Termin angepasst.

Das Projekt selbst war aber etwas zu schwierig für mich. Vor allem SolveBfs() und das Zurückbauen des Pfads haben viel mehr Zeit gebraucht als gedacht. Den Code habe ich selbst geschrieben, für Erklärungen habe ich aber ab und zu KI genutzt. Mein grösstes Lernresultat ist, dass ich jetzt verstehe, wie die Breitensuche funktioniert und warum sie den kürzesten Weg findet.

Für die Zukunft nehme ich mit, dass es schlau wäre, an mehreren verschiedenen Projekten zu arbeiten. So hätte ich jeden Tag eine Auswahl und würde nicht die Motivation verlieren, wenn ich bei einem Projekt nicht weiterkomme. Mit dem Overlay-Projekt habe ich gegen Ende schon damit angefangen.
