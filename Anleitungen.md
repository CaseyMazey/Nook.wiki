# Anleitungen

Dein persönliches Wissensarchiv mit voller Markdown-Unterstützung — gedacht zum strukturierten Nachschlagen, nicht zum Lernen durch Wiederholung (dafür gibt es die [Karteikarten](Karteikarten)). Das Design orientiert sich bewusst an einem kleinen, gemütlichen **Bücherregal** statt an technischer Dokumentationssoftware.

## Bücher & Kapitel

Ein **Buch** ist deine oberste Organisationsebene, mit eigener Einbandfarbe und beliebig vielen **Kapiteln**. Alle Bücher stehen als Buchrücken im Bücherregal, wahlweise auch als Liste. Name und Farbe lassen sich jederzeit über **Buch bearbeiten** ändern — dort kannst du ein Buch auch löschen. Vorher wird dir angeboten, es als Backup zu exportieren, danach wirst du noch einmal gefragt, ob du wirklich löschen willst.

Farben werden dauerhaft in deiner persönlichen Bibliothek gespeichert und lassen sich für weitere Bücher wiederverwenden.

In der Kapitelübersicht kannst du Kapitel direkt bearbeiten, exportieren, löschen oder favorisieren und ihre **Reihenfolge per Drag & Drop** am Griff (⋮⋮) ändern — mit Maus, Touch oder den Pfeiltasten. Über das Kapitelmenü lassen sich Kapitel außerdem **duplizieren** und **in ein anderes Buch verschieben**.

Ohne gewähltes Buch zeigt die Bibliothek deine **Favoriten** und **zuletzt geöffneten Kapitel**. Nach dem Neuladen geht es dort weiter, wo du zuletzt gelesen hast.

## Kapitel schreiben

Der Editor bietet drei Ansichten: **Bearbeiten**, **Geteilt** (Editor und Live-Vorschau nebeneinander) und **Vorschau**. Schnellbausteine fügen Überschriften, Listen, Codeblöcke, Markierungen und Querverweise ein — markierter Text wird dabei eingerahmt. Ungespeicherte Änderungen gehen beim Schließen nicht versehentlich verloren, und nach einem Absturz wird dir dein Entwurf zum Wiederherstellen angeboten.

Tastenkürzel: **Strg+B** fett, **Strg+I** kursiv, **Strg+K** Link, **Strg+S** speichern, **Tab / Shift+Tab** ein- und ausrücken.

Unterstützt werden unter anderem:

- Überschriften, verschachtelte Listen, Tabellen (inkl. Spaltenausrichtung), Zitate, Links, Fett/Kursiv/Durchgestrichen, Markierungen `==so==`
- **Checklisten** `- [ ]`, die du beim Lesen direkt abhaken kannst
- Codeblöcke mit **Syntax-Highlighting**, Kopieren-Button, Bookmarks und Featured Snippet
- **Querverweise** zwischen Kapiteln: `[[Kapitel]]`, `[[Buch/Kapitel]]` oder `[[Kapitel|Anzeigetext]]`

## Lesen

- **Inhaltsverzeichnis** aus den Überschriften des Kapitels
- **Code-Bookmarks** zum schnellen Springen innerhalb langer Kapitel
- **Featured Snippet** pro Buch dauerhaft in der Seitenleiste
- **Drucken / PDF** über das Kapitelmenü — gedruckt wird nur der Kapitelinhalt

## Wiederfinden

- **Favoriten** für häufig gebrauchte Kapitel
- **Volltextsuche** über alle Bücher hinweg, nach Relevanz sortiert und mit Textauszug — die Seitenleiste zeigt dabei Treffer je Buch und passende Codeblöcke zum direkten Kopieren
- **Tags** sind überall anklickbar und zeigen alle Kapitel mit diesem Tag

## Export & Import

Einzelne Kapitel lassen sich als Markdown-Datei exportieren, inklusive Titel, Beschreibung, Tags, Favorit und Datumsangaben im Front Matter. Beim Import (auch mehrere Dateien auf einmal) werden diese Angaben wieder übernommen.

**Ganze Bücher** sicherst du über **Buch exportieren** als Backup-Datei (`.nook-buch.json`) mit allen Kapiteln, Bookmarks und Featured Snippet. Über **Buch importieren** in der Bibliotheksleiste wird daraus wieder ein Buch — immer als neues Buch, ein vorhandenes wird nicht überschrieben.

## Ideal für

- Git-Befehle, Linux-Kommandos
- Programmiernotizen
- Dokumentationen und Tutorials
