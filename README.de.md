# eReader

[English](README.md) | **Deutsch**

Ein Betrachter für PDF, E-Books und Comics (Lister-Plugin) für den [Total Commander](https://www.ghisler.com), 32 und 64 Bit.
F3 auf einer PDF-, EPUB-, FB2/FB3-, MOBI/AZW3-, DOCX-, ODT-, RTF- oder Comic-Datei (CBZ, CBR, CB7, CBT), und sie lässt sich direkt lesen – schnell und sparsam, mit Inhaltsverzeichnis, Textsuche, Links und dunklem Design.
PDF-Seiten zeichnet Windows selbst, E-Books werden als fließender Text in einer angenehmen Lesespalte gesetzt. Nativ, keine Laufzeitumgebung, nichts zu installieren außer dem Plugin.

![eReader zeigt ein PDF mit seinen Lesezeichen und den Symbolleisten-Buttons für Zoom, Anpassen, Drehen und Abdunkeln](docs/screenshot.de.png)

## Unterstützte Dateien

- **PDF:** `.pdf` – auch kennwortgeschützte und beschädigte Dateien
- **EPUB:** `.epub`, `.kepub`
- **FictionBook:** `.fb2`, `.fbz`, `.fb3`
- **Mobipocket und Kindle:** `.mobi`, `.azw`, `.azw3`, `.prc`, `.pdb` – MOBI 6, KF8, PalmDOC, eReader (ungeschützt, als reiner Text); Bücher mit Kopierschutz (DRM) können nicht angezeigt werden
- **Textdokumente:** `.docx`, `.docm` (Word), `.odt` (OpenDocument), `.rtf` – als fließendes Buch mit Überschriften, Listen, Tabellen, Fußnoten und Bildern; das ist ein Lesewerkzeug, kein Word-Ersatz: die ursprüngliche Formatierung (Seitenlayout, Spalten, Schriften, Kopf- und Fußzeilen) wird nicht nachgebildet
- **HTML-Seiten:** `.html`, `.htm`, `.xhtml` – als fließende Seite mit Überschriften, Listen, Tabellen, Links und Bildern neben der Datei; das ist kein vollwertiger HTML-Renderer: keine Skripte, komplexes CSS (Flexbox, Grid, Positionierung) und Web-App-Seiten werden nicht nachgebildet; Seiten, die ihren Inhalt per JavaScript aufbauen (Single-Page-Apps, gebündelte „Standalone“-Dateien), zeigen nur einen Hinweis, dass sie einen Browser brauchen
- **Comics:** `.cbz`, `.cbr`, `.cb7`, `.cbt` – CBR und CB7 nutzen die UnRAR- und 7-Zip-Bibliotheken des Total Commanders (`UNRAR64.DLL`, `TC7Z64.DLL`; `UNRAR.DLL`, `TC7Z.DLL` für 32 Bit)

## Funktionen

- Inhaltsverzeichnis in einer Seitenleiste: PDF-Lesezeichen, Kapitel und Überschriften von E-Books
- Klickbare Links: Sprünge im Dokument, zurück mit Alt+Links, Webadressen öffnen sich im Browser; in HTML-Seiten öffnen sich Links auf lokale Dateien, die eReader anzeigen kann, direkt im Lister (Alt+Links oder Rücktaste führt zur vorherigen Datei zurück)
- Anhänge in PDFs (im Dokument eingebettete Dateien, z. B. das XML von ZUGFeRD- bzw. Factur-X-Rechnungen): eine Büroklammer oben rechts listet sie auf, ein Klick speichert eine davon (*Speichern unter*); sie stehen auch im Kontextmenü (*Anhänge*) und werden vom Plugin nie geöffnet oder gestartet. Das Symbol lässt sich abschalten (*Büroklammer-Symbol anzeigen* im selben Menü oder `AttachmentIcon=0`)
- Gehe zu Seite oder Kapitel, Seitenzähler in der Werkzeugleiste, Position im Lister-Titel
- PDF: Seitenbreite, ganze Seite, Originalgröße und freier Zoom; unterschiedlich große Seiten werden einzeln eingepasst
- PDF und Comics: aktuelle Seite oder alle Seiten drehen (Strg+R), für gescannte Dokumente, die quer oder auf dem Kopf stehen
- E-Books: größere und kleinere Schrift, wählbare Schriftart, schmale Textspalte, wahlweise Blocksatz und Absatzeinzug, Bilder (auch SVG und Formeln), Tabellen und Fußnoten; Rechtsklick auf ein Bild kopiert es oder speichert es als Datei
- Text markieren und kopieren, auch in PDFs mit Textebene
- Optionales Suchfeld in der Symbolleiste mit Pfeilen für den vorherigen und nächsten Treffer (`Search=1`) oder ein Such-Knopf, der es einblendet (`Search=2`), oder ein kleines Overlay in der oberen rechten Ecke der Seite (`Search=3`; Esc schließt es zuerst, ein zweites Esc den Lister); neben dem Feld stehen die Nummer des aktuellen Treffers und die Zahl aller Treffer („3 / 12“, rot „Nicht gefunden“), und der Suchtext der Total-Commander-Suche wird übernommen; Eingabe = weiter, Umschalt+Eingabe = zurück, Strg+F springt hinein, der `.*`-Knopf sucht mit regulären Ausdrücken (gemerkt als `SearchRegex=`) (andere Taste mit `SearchKey=`, z. B. `SearchKey=Ctrl+Shift+F`; leer = Strg+F bleibt beim Total Commander)
- Merkt sich, wo du aufgehört hast: eine Datei öffnet wieder auf der Seite (PDF, Comics) bzw. im Kapitel (E-Books), die du zuletzt gelesen hast; die Positionen liegen in `eReader_history.ini` neben der `eReader.ini` (verschiebbar mit `HistoryFile=`); abschaltbar mit `RememberPage=0`
- Drucken (Datei > Drucken): PDF- und Comic-Seiten eingepasst aufs Papier, E-Books Kapitel für Kapitel im Drucklayout; Seitenbereiche (z. B. `3-5,9`), bei PDF und Comics mit der angezeigten Seite vorbelegt
- Miniaturansichten für die Thumbnail-Ansicht des Total Commander (Cover oder erste Seite)
- Helles und dunkles Design (automatisch wie Windows, wie Total Commander oder fest) im Windows-11-Look; im dunklen Design lassen sich auch PDF-Seiten abdunkeln, auf Wunsch mit Farbbildern in ihren Originalfarben (`KeepImages=1` oder *Bilder in Originalfarben* im Kontextmenü) oder mit umgekehrten Farben wie in SumatraPDF (`DarkInvert=1` oder *Alle Farben invertieren* im Kontextmenü); *Einstellungen bearbeiten* im Kontextmenü öffnet `eReader.ini` im Editor des Total Commander
- Das markierte Wort auf einer Webseite nachschlagen: *Nachschlagen* im Kontextmenü zeigt die Seiten des Abschnitts `[LookUp]` (Standard: Wiktionary, DuckDuckGo, auf Deutsch auch DWDS); `LookupKey=` (Standard `Ctrl+Shift+W`) öffnet die unter `LookupSite=` genannte. Das Wort wird nur gesendet, wenn du eine Seite wählst
- Die Datei in einem anderen Programm öffnen: *Öffnen mit* im Kontextmenü zeigt die Programme des Abschnitts `[External]`; `ExternalKey=` (Standard `Ctrl+E`, auch eine F-Taste wie `F4`) startet das erste
- Seiten werden im Hintergrund gezeichnet: Der Lister bleibt bedienbar, auch bei großen Büchern
- Buchinfo (Titel, Autor, Reihe, Verlag, Datum, Sprache, ISBN, Beschreibung, Datei) im Info-Dialog (F1) und im Kontextmenü, mit dem Cover des Buchs; bei PDF-Dateien steht dort auch die PDF/A-Stufe, die die Datei angibt, z. B. PDF/A-2b (ohne Prüfung), und ob das PDF signiert ist, auch nach PAdES (die Signatur wird nicht geprüft); der Knopf *Info kopieren* (oder Strg+C) kopiert sie als Text
- Tooltips an allen Symbolleisten-Buttons und an Links; fährt man in einem E-Book über einen Fußnoten-Link, zeigt der Tooltip gleich den Text der Fußnote (`FootnotePreview=0` schaltet das ab), nach einem Klick springt Alt+Links oder die Rücktaste zurück; der Info-Button sitzt in der Symbolleiste, das ganze Fenster dient dem Lesen; die Knöpfe lassen sich auch in eine Statusleiste unten verschieben oder ausblenden (*Knöpfe* im Kontextmenü)
- Oberfläche auf Deutsch und Englisch (richtet sich nach der Windows-Sprache)

![Der Info-Dialog mit Titel, Autor, Reihe, Verlag, ISBN und Beschreibung des Buchs](docs/about.de.png)

![eReader zeigt ein EPUB-Buch mit Inhaltsverzeichnis](docs/epub.de.png)

## Download und Installation

1. **`eReader.zip`** aus der [neuesten Version](https://github.com/naderi/tc-ereader/releases/latest) herunterladen.
2. Die ZIP-Datei im Total Commander öffnen (Enter auf der Datei) und die Frage nach der Installation des Plugins bestätigen.

Die Einstellungen liegen in `eReader.ini` neben dem Plugin (alle Schlüssel stehen im Abschnitt [Einstellungen](#einstellungen) und in der `readme.txt` im ZIP). Voraussetzung ist Windows 10 oder 11 (PDF-Seiten zeichnet die in Windows eingebaute PDF-Engine).

## Tasten

| Taste | Aktion |
|---|---|
| F12 oder Strg+T | *Inhaltsverzeichnis* (Seitenleiste) |
| Strg+G | *Gehe zu Seite…* / *Gehe zu Kapitel…* |
| Alt+Links | *Zurück* |
| Strg+1 / Strg+2 / Strg+0 | PDF: *Seitenbreite* / *Ganze Seite* / *Originalgröße* (die Ziffern des Zahlenblocks gehen auch) |
| Plus / Minus (mit oder ohne Strg, auch Zahlenblock) | PDF: *Vergrößern* / *Verkleinern* (auch Strg+Mausrad); E-Books: *Größere Schrift* / *Kleinere Schrift* |
| Strg+R / Strg+L, mit Umschalt für alle Seiten | PDF und Comics: *Drehen* nach rechts / nach links; `*` und `/` im Zahlenblock drehen die aktuelle Seite (mehr im Menü des *Drehen*-Buttons) |
| Strg+3 | PDF und Comics: *Fortlaufendes Scrollen* ein/aus (auch als Button in der Werkzeugleiste, nicht bei *Seitenbreite*); ausgeschaltet wird eine Seite nach der anderen gezeigt, Zoomen vergrößert oder verkleinert diese Seite, und Mausrad und Pfeiltasten blättern am Seitenrand weiter |
| Strg+D | *Seiten abdunkeln* (PDF im dunklen Design) |
| Strg+A, Strg+C | *Alles markieren*, *Kopieren* |
| Strg+K | *Textcursor* ein/aus (wie Caret-Navigation im Browser): Pfeiltasten, Pos1/Ende, Bild auf/ab und Strg+Pfeile bewegen ihn durch den Text, Umschalt erweitert die Markierung (PDF und E-Books); die Wahl wird gemerkt, Dateien öffnen dann mit Textcursor |
| F7 | Suchen (Suche des Total Commander) |
| F1 | Info |

Weitere Optionen – *Design*, *Knöpfe*, *Schriftart…*, *Schmale Textspalte*, *Blocksatz*, *Absatzeinzug* – stehen im Kontextmenü (Rechtsklick).

## Einstellungen

`eReader.ini` (Abschnitt `[eReader]`) wird beim ersten Start neben dem Plugin angelegt. Die meisten Werte lassen sich auch im Lister ändern und werden dann in die Datei zurückgeschrieben.

| Schlüssel | Werte | Bedeutung |
|---|---|---|
| `Theme` | `0` automatisch (Standard), `1` hell, `2` dunkel, `3` nur wie Total Commander | `0` ist dunkel, wenn Total Commander oder Windows dunkel ist |
| `ZoomMode` | `0` Breite anpassen, `1` Seite anpassen, `2` fester Zoom | PDF-Zoom |
| `Zoom` | `10`–`800` (Standard `100`) | PDF-Zoom in Prozent, gilt bei `ZoomMode=2` |
| `Buttons` | `1` oben (Standard), `2` Statusleiste, `0` ausgeblendet | Wo die Knöpfe der Leiste sitzen |
| `SearchKey` | Buchstabe oder Ziffer (Standard `F`), `Ctrl+Shift+F`, leer = keine | Tastenkürzel, das in das Suchfeld der Leiste springt |
| `Sidebar` | `1` / `0` | Inhaltsverzeichnis anzeigen |
| `DarkPages` | `1` / `0` | PDF-Seiten im dunklen Design abdunkeln |
| `DarkPagesLight` | `1` / `0` (Standard `0`) | PDF-Seiten auch im hellen Design abdunkeln |
| `KeepImages` | `1` / `0` (Standard `0`) | Farbbilder in PDFs behalten auf dunklen Seiten ihre Originalfarben |
| `DarkInvert` | `1` / `0` (Standard `0`) | Dunkle PDF-Seiten kehren alle Farben um, auch die Bilder, wie SumatraPDF (Gelb wird Blau), nicht nur die Helligkeit; hilft bei hellem Text auf farbigen Flächen |
| `DarkBlack` | `1` / `0` (Standard `0`) | Reines Schwarz statt dunklem Grau hinter dem Dokument, für OLED-Bildschirme (*Schwarzer Hintergrund (OLED)* im Kontextmenü) |
| `LookupKey` | z. B. `Ctrl+Shift+W` (Standard), leer = keine | Schlägt das markierte Wort auf der unter `LookupSite` genannten Seite nach |
| `LookupSite` | Name der Seite, leer = die erste | Webseite, die `LookupKey` öffnet |
| `ExternalKey` | z. B. `Ctrl+E` (Standard), `Ctrl+Shift+E`, `F4`; leer = keine | Öffnet die Datei mit dem ersten Programm aus `[External]` (F4 behält Total Commander unter Umständen für seinen eigenen Editor) |
| `AttachmentIcon` | `1` / `0` (Standard `1`) | Büroklammer oben rechts bei PDFs mit Anhängen |
| `BookFont` | Schriftname, leer = Standard | Schrift für E-Books |
| `BookFontSize` | `6`–`40` (Standard `12`) | Textgröße für E-Books in Punkt |
| `BookNarrow` | `1` / `0` | Schmale Textspalte für E-Books |
| `BookNarrowWidth` | `20`–`200` (Standard `38`) | Breite der schmalen Textspalte in em; der Schieberegler und die Knöpfe − / + neben dem Knopf *Volle Breite / Lesespalte* ändern sie mit der Maus |
| `Justify` | `0` wie im Buch (Standard), `1` alles im Blocksatz, `2` nie | Blocksatz in E-Books und Dokumenten (*Blocksatz* im Kontextmenü schaltet zwischen `0` und `1`) |
| `ParaIndent` | `0`–`100` (Standard `0`) | Einzug der ersten Zeile von Absätzen in Zehntel-em, z. B. `15` = 1,5 em (*Absatzeinzug* im Kontextmenü schaltet zwischen `0` und `15`) |
| `FootnotePreview` | `1` / `0` (Standard `1`) | Über einem Link im E-Book (Fußnote) zeigt der Tooltip den Text des Ziels |

### Nachschlagen und Öffnen mit

Zwei weitere Abschnitte der `eReader.ini` füllen die Kontextmenü-Einträge *Nachschlagen* und *Öffnen mit*:

```ini
[LookUp]
DWDS=https://www.dwds.de/wb/%s
Wiktionary=https://de.wiktionary.org/wiki/%s

[External]
Acrobat=%ProgramFiles(x86)%\Adobe\Acrobat Reader DC\Reader\AcroRd32.exe %s
SumatraPDF=%MyDir%\Pdf\SumatraPDF\SumatraPDF.exe %s
```

In `[LookUp]` steht `%s` für das markierte Wort (nur http- und https-Adressen); ohne den Abschnitt werden Wiktionary und DuckDuckGo angeboten. In `[External]` steht `%s` für die geöffnete Datei (fehlt es, wird die Datei angehängt), `%MyDir%` ist der Ordner des Plugins, und Umgebungsvariablen funktionieren; ohne den Abschnitt gibt es keinen Eintrag *Öffnen mit*.

## Sprachen

eReader gibt es auf Englisch, Deutsch, Spanisch, Französisch, Russisch, Ukrainisch, Chinesisch (vereinfacht), Hindi, Portugiesisch und Persisch. Es folgt der Windows-Anzeigesprache; eine andere Sprache wählst du über das Rechtsklick-Menü (*Sprache der Oberfläche*) oder mit `Language=<Name oder Kürzel>` in der `eReader.ini` (zum Beispiel `Persian` oder `fa`; `auto` folgt Windows, `tc` der Sprache von Total Commander – auch als Eintrag *Wie Total Commander*).

Die Texte stehen in einfachen `.lng`-Dateien im Ordner `Languages`. Für eine neue Sprache kopierst du `Languages\Template.lng`, übersetzt die rechten Seiten und speicherst sie unter einem neuen Namen – sie erscheint dann in der Sprachliste.

Korrekturen und neue Übersetzungen von Muttersprachlern sind sehr willkommen – schick sie bitte als [Issue](https://github.com/naderi/tc-ereader/issues) in diesem Repository.

## Lizenz

Freeware – kostenlos nutzbar, aber **nicht verkäuflich**. Siehe [LICENSE](LICENSE).

## Unterstützung

Wenn eReader dir Zeit spart, kannst du die Entwicklung auf Ko‑fi unterstützen. ☕

<a href='https://ko-fi.com/N7N123QIX0' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi2.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

---

© 2026 [Ali Naderi](https://github.com/naderi) · [digitalent.dev](https://digitalent.dev/de/)
