# eReader

**English** | [Deutsch](README.de.md)

A PDF, e-book and comic book viewer (Lister plugin) for [Total Commander](https://www.ghisler.com), 32 and 64 bit.
Press F3 on a PDF, EPUB, FB2/FB3, MOBI/AZW3, DOCX, ODT, RTF or comic book (CBZ, CBR, CB7, CBT) file and read it right there – fast and with little memory, with table of contents, text search, links and a dark design.
PDF pages are rendered by Windows itself, e-books are laid out as flowing text in a comfortable reading column. Native, no runtime, nothing to install besides the plugin.

![eReader showing a PDF with its bookmarks, with the zoom, fit, rotate and darken buttons in the toolbar](docs/screenshot.png)

## Supported files

- **PDF:** `.pdf` – also password-protected and damaged files
- **EPUB:** `.epub`, `.kepub`
- **FictionBook:** `.fb2`, `.fbz`, `.fb3`
- **Mobipocket and Kindle:** `.mobi`, `.azw`, `.azw3`, `.prc`, `.pdb` – MOBI 6, KF8, PalmDOC, eReader (unprotected, as plain text); books with DRM cannot be shown
- **Text documents:** `.docx`, `.docm` (Word), `.odt` (OpenDocument), `.rtf` – shown as a flowing book with headings, lists, tables, footnotes and pictures; this is a reader, not a Word replacement: the original formatting (page layout, columns, fonts, headers and footers) is not reproduced
- **HTML pages:** `.html`, `.htm`, `.xhtml` – shown as a flowing page with headings, lists, tables, links and pictures next to the file; this is not a full HTML renderer: no scripts, and complex CSS (Flexbox, Grid, positioning) and web-app pages are not reproduced; pages that build their content with JavaScript (single-page apps, bundled "standalone" files) only show a note that they need a browser
- **Comic books:** `.cbz`, `.cbr`, `.cb7`, `.cbt` – CBR and CB7 use the UnRAR and 7-Zip libraries of Total Commander (`UNRAR64.DLL`, `TC7Z64.DLL`; `UNRAR.DLL`, `TC7Z.DLL` for 32 bit)

## Features

- Table of contents in a sidebar: PDF bookmarks, e-book chapters and headings
- Clickable links: jumps within the document, back with Alt+Left, web addresses open in the browser; in HTML pages, links to local files that eReader can show open right in the Lister (Alt+Left or Backspace returns to the previous file)
- Attachments in PDFs (files embedded in the document, e.g. the XML of ZUGFeRD / Factur-X invoices): a paper clip in the top right corner lists them, a click saves one (*Save as*); they are also in the context menu (*Attachments*) and are never opened or started by the plugin. The icon can be switched off (*Show paper clip icon* in the same menu, or `AttachmentIcon=0`)
- Go to page or chapter, page counter in the toolbar, position in the Lister title
- PDF: fit width, fit page, actual size and free zoom; pages of different sizes are each fitted on their own
- PDF and comics: rotate the current page or all pages (Ctrl+R), for scanned documents that are sideways or upside down
- E-books: larger and smaller text, selectable font, narrow text column, optional justified text and paragraph indent, pictures (also SVG and formulas), tables and footnotes; right-click a picture to copy it or save it as a file
- Text selection and copying, also in PDFs with a text layer
- Optional search box in the toolbar with arrows for the previous and next match (`Search=1`), or a search button that shows it (`Search=2`), or a small overlay in the top right corner of the page (`Search=3`; Esc closes it first, a second Esc closes the Lister); next to the field the number of the current match and of all matches is shown ("3 / 12", red "Not found"), and the search text of Total Commander's own search is taken over; Enter = next, Shift+Enter = previous, Ctrl+F jumps to it, the `.*` button searches with regular expressions (remembered as `SearchRegex=`) (another key with `SearchKey=`, e.g. `SearchKey=Ctrl+Shift+F`; empty = leave Ctrl+F to Total Commander)
- Remembers where you stopped: a file reopens at the page (PDF, comics) or chapter (e-books) you were reading; positions are kept in `eReader_history.ini` next to `eReader.ini` (move it with `HistoryFile=`); can be switched off with `RememberPage=0`
- Printing (File > Print): PDF and comic pages fitted to the paper, e-books chapter by chapter in print layout; page ranges (e.g. `3-5,9`), preset to the shown page in PDFs and comics
- Thumbnails for Total Commander's thumbnail view (cover or first page)
- Light and dark design (automatic like Windows, like Total Commander, or fixed) in the Windows 11 look; in dark mode PDF pages can be darkened too, optionally with colour pictures kept in their original colours (`KeepImages=1` or *Pictures in original colours* in the context menu), or with every colour inverted like in SumatraPDF (`DarkInvert=1` or *Invert all colours* in the context menu); *Edit settings* in the context menu opens `eReader.ini` in Total Commander's editor
- Look up the selected word on a website: *Look up* in the context menu lists the sites of the `[LookUp]` section (default: Wiktionary, DuckDuckGo, in German also DWDS); `LookupKey=` (default `Ctrl+Shift+W`) opens the one named by `LookupSite=`. The word is sent only when you pick a site
- Open the file in another program: *Open with* in the context menu lists the programs of the `[External]` section; `ExternalKey=` (default `Ctrl+E`, also an F key such as `F4`) starts the first one
- Pages are rendered in the background: the Lister stays responsive, even with large books
- Book info (title, author, series, publisher, date, language, ISBN, description, file) in the info dialog (F1) and the context menu, with the book's cover; for PDF files it also names the PDF/A level the file declares, e.g. PDF/A-2b (not validated), and whether the PDF is signed, also PAdES (the signature is not verified); the *Copy info* button (or Ctrl+C) copies it as text
- Tooltips on all toolbar buttons and on links; hovering a footnote link in an e-book shows the note's text right there (`FootnotePreview=0` turns it off), Alt+Left or Backspace jumps back after a click; the info button sits in the toolbar, so the whole window is for reading; the buttons can also move to a status bar at the bottom or be hidden (*Buttons* in the context menu)
- English and German user interface (follows the Windows language)

![The info dialog with the book's title, author, series, publisher, ISBN and description](docs/about.png)

![eReader showing an EPUB book with its table of contents](docs/epub.png)

## Download and installation

1. Download **`eReader.zip`** from the [latest release](https://github.com/naderi/tc-ereader/releases/latest).
2. Open the ZIP in Total Commander (Enter on the file) and confirm the question whether to install the plugin.

Settings are stored in `eReader.ini` next to the plugin (all keys are described in the [Settings](#settings) section and in `readme.txt` inside the ZIP). Requires Windows 10 or 11 (PDF pages are rendered by the PDF engine built into Windows).

## Keys

| Key | Action |
|---|---|
| F12 or Ctrl+T | *Contents* (sidebar) |
| Ctrl+G | *Go to page…* / *Go to chapter…* |
| Alt+Left | *Back* |
| Ctrl+1 / Ctrl+2 / Ctrl+0 | PDF: *Fit width* / *Fit page* / *Actual size* (the numpad digits work too) |
| plus / minus (with or without Ctrl, numpad too) | PDF: *Zoom in* / *Zoom out* (also Ctrl+mouse wheel); e-books: *Larger text* / *Smaller text* |
| Ctrl+R / Ctrl+L, with Shift for all pages | PDF and comics: *Rotate* the current page / all pages clockwise / counter-clockwise; numpad `*` and `/` rotate the current page (more in the *Rotate* button's menu) |
| Ctrl+3 | PDF and comics: *Continuous scrolling* on/off (also a button in the toolbar, not with *Fit width*); when off, one page is shown at a time, zooming enlarges or shrinks that page, and the wheel and arrow keys turn the page at its edge |
| Ctrl+D | *Darken pages* (PDF in dark mode) |
| Ctrl+A, Ctrl+C | Select all, copy |
| Ctrl+K | *Text cursor* on/off (like caret browsing in browsers): arrow keys, Home/End, Page Up/Down and Ctrl+arrows move it through the text, Shift extends the selection (PDF and e-books); the choice is remembered, so files open with the cursor on |
| F7 | Find (Total Commander's search) |
| F1 | About |

More options – *Theme*, *Buttons*, *Font…*, *Narrow text column*, *Justify text*, *Paragraph indent* – are in the context menu (right click).

## Settings

`eReader.ini` (section `[eReader]`) is created next to the plugin on first use. Most values can also be changed in the Lister; they are written back to the file.

| Key | Values | Meaning |
|---|---|---|
| `Theme` | `0` automatic (default), `1` light, `2` dark, `3` like Total Commander only | `0` is dark if Total Commander or Windows is dark |
| `ZoomMode` | `0` fit width, `1` fit page, `2` fixed zoom | PDF zoom |
| `Zoom` | `10`–`800` (default `100`) | PDF zoom in percent, used with `ZoomMode=2` |
| `Buttons` | `1` top (default), `2` status bar, `0` hidden | Where the toolbar buttons are |
| `SearchKey` | letter or digit (default `F`), `Ctrl+Shift+F`, empty = none | Shortcut that jumps to the toolbar search field |
| `Sidebar` | `1` / `0` | Show the table of contents |
| `DarkPages` | `1` / `0` | Darken PDF pages in dark mode |
| `DarkPagesLight` | `1` / `0` (default `0`) | Darken PDF pages also in light mode |
| `KeepImages` | `1` / `0` (default `0`) | Colour pictures in PDFs keep their original colours on dark pages |
| `DarkInvert` | `1` / `0` (default `0`) | Dark PDF pages invert every colour, pictures included, like SumatraPDF (yellow turns blue) instead of only the lightness; helps with light text on coloured shapes |
| `DarkBlack` | `1` / `0` (default `0`) | Pure black instead of dark grey behind the document, for OLED screens (*Black background (OLED)* in the context menu) |
| `LookupKey` | e.g. `Ctrl+Shift+W` (default), empty = none | Looks up the selected word on the site named by `LookupSite` |
| `LookupSite` | site name, empty = the first one | Website that `LookupKey` opens |
| `ExternalKey` | e.g. `Ctrl+E` (default), `Ctrl+Shift+E`, `F4`; empty = none | Opens the file with the first program of `[External]` (Total Commander may keep F4 for its own editor) |
| `AttachmentIcon` | `1` / `0` (default `1`) | Paper clip in the top right corner of PDFs with attachments |
| `BookFont` | font name, empty = default | E-book font |
| `BookFontSize` | `6`–`40` (default `12`) | E-book text size in points |
| `BookNarrow` | `1` / `0` | Narrow text column for e-books |
| `BookNarrowWidth` | `20`–`200` (default `38`) | Width of the narrow text column in em; the slider and the − / + buttons next to the *Full width / reading column* button change it with the mouse |
| `Justify` | `0` as the book says (default), `1` justify all text, `2` never | Justified text in e-books and documents (*Justify text* in the context menu switches between `0` and `1`) |
| `ParaIndent` | `0`–`100` (default `0`) | First-line indent of paragraphs in tenths of an em, e.g. `15` = 1.5 em (*Paragraph indent* in the context menu switches between `0` and `15`) |
| `FootnotePreview` | `1` / `0` (default `1`) | Hovering a link inside an e-book (footnote) shows the text of its target in the tooltip |

### Look up and Open with

Two more sections of `eReader.ini` fill the context menu entries *Look up* and *Open with*:

```ini
[LookUp]
DWDS=https://www.dwds.de/wb/%s
Wiktionary=https://de.wiktionary.org/wiki/%s

[External]
Acrobat=%ProgramFiles(x86)%\Adobe\Acrobat Reader DC\Reader\AcroRd32.exe %s
SumatraPDF=%MyDir%\Pdf\SumatraPDF\SumatraPDF.exe %s
```

In `[LookUp]`, `%s` stands for the selected word (http and https addresses only); without the section Wiktionary and DuckDuckGo are offered. In `[External]`, `%s` stands for the open file (without it the file is appended), `%MyDir%` is the folder of the plugin and environment variables work; without the section there is no *Open with* entry.

## Languages

eReader speaks English, German, Spanish, French, Russian, Ukrainian, Chinese (Simplified), Hindi, Portuguese and Persian. It follows the Windows display language; to pick another one, use the right-click menu (*Interface language*) or set `Language=<name or code>` in `eReader.ini` (for example `Persian` or `fa`; `auto` follows Windows, `tc` follows Total Commander's own language – also the entry *Like Total Commander*).

The texts are plain `.lng` files in the `Languages` folder. To add a language, copy `Languages\Template.lng`, translate the right-hand sides and save it under a new name – it appears in the language list.

Corrections and new translations from native speakers are very welcome – please send them as an [issue](https://github.com/naderi/tc-ereader/issues) on this repository.

## License

Freeware – free to use, but **not for sale**. See [LICENSE](LICENSE).

## Support

If eReader saves you time, you can support its development on Ko‑fi. ☕

<a href='https://ko-fi.com/N7N123QIX0' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi2.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

---

© 2026 [Ali Naderi](https://github.com/naderi) · [digitalent.dev](https://digitalent.dev/en/)
