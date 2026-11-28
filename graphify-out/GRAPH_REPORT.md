# Graph Report - graph-refresh  (2026-11-29)

## Corpus Check
- 36 files · ~57,036 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 921 nodes · 2517 edges · 32 communities (13 shown, 19 thin omitted)
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 162 edges (avg confidence: 0.81)
- Token cost: 134,885 input · 0 output

## Community Hubs (Navigation)
- Android Library Screen
- Android Reader Screen
- PC Reader Page Turning
- PC Book Loading & Storage
- PC App Startup & Home
- Page Sound & Test Scripts
- PC Installer Config
- PC Electron Shell
- PDF Rendering & Margin Crop
- Page Curl Drawing
- Animations & Confetti
- EPUB/TXT to PDF Conversion
- Pinch Zoom & Gestures
- Reader Events Listener
- Book Cover Views
- Zip & Transfer Tests
- PC App Docs & Page Shell
- Library Transfer File
- Reading Themes
- App Icon Artwork
- Saved Preferences
- Transfer File Check
- Build & Signing
- Formats & Transfer Docs

## God Nodes (most connected - your core abstractions)
1. `ReaderActivity` - 91 edges
2. `ReaderView` - 77 edges
3. `LibraryActivity` - 73 edges
4. `Book` - 56 edges
5. `Library` - 52 edges
6. `h()` - 34 edges
7. `buildMenu()` - 33 edges
8. `build()` - 32 edges
9. `save()` - 31 edges
10. `PdfEngine` - 23 edges

## Surprising Connections (you probably didn't know these)
- `pdf.js` --semantically_similar_to--> `Android PdfRenderer`  [INFERRED] [semantically similar]
  pc/README.md → README.md
- `In-app EPUB unzip and layout` --semantically_similar_to--> `EPUB/TXT pagination on add`  [INFERRED] [semantically similar]
  pc/README.md → README.md
- `MyBookSpace for PC` --references--> `.mbs library transfer file`  [EXTRACTED]
  pc/README.md → README.md
- `test/smoke.py Playwright check` --references--> `.mbs library transfer file`  [EXTRACTED]
  pc/README.md → README.md
- `MyBookSpace (Android PDF reader)` --references--> `MyBookSpace for PC`  [EXTRACTED]
  README.md → pc/README.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **App source files listed in the Code table** — src_app_folio_reader_pdfengine, src_app_folio_reader_readerview, src_app_folio_reader_readeractivity, src_app_folio_reader_libraryactivity, src_app_folio_reader_library, src_app_folio_reader_themes [EXTRACTED 1.00]
- **Design for an old low-end LCD tablet** — readme_battery_design, readme_pdfrenderer [INFERRED 0.85]
- **Android app code modules** — src_app_folio_reader_pdfengine, src_app_folio_reader_readerview, src_app_folio_reader_readeractivity, src_app_folio_reader_libraryactivity, src_app_folio_reader_library, src_app_folio_reader_themes [EXTRACTED 1.00]
- **.mbs cross-platform library format and its verification** — readme_mbs_library_file, src_app_folio_reader_library, pc_test_zipcheck, pc_readme_smoke_test [INFERRED 0.85]
- **PC Electron app stack** — pc_readme_main_js, pc_readme_preload_js, pc_app_index, pc_readme_pdf_js, pc_readme_electron_builder [INFERRED 0.85]
- **PC icon asset pipeline: SVG source rendered to art PNG and copied into app bundle** — pc_art_icon_svg, pc_art_icon, pc_app_icon [INFERRED 0.85]

## Communities (32 total, 19 thin omitted)

### Community 0 - "Android Library Screen"
Cohesion: 0.06
Nodes (6): Book, Library, Progress, LibraryActivity, ProgressLine, Ring

### Community 1 - "Android Reader Screen"
Cohesion: 0.06
Nodes (3): PageSound, Icon, ReaderActivity

### Community 2 - "PC Reader Page Turning"
Cohesion: 0.07
Nodes (90): afterTurn(), animate(), applyBrightness(), applyRuler(), applyTheme(), applyZoom(), armAuto(), AUTO_CHOICES (+82 more)

### Community 3 - "PC Book Loading & Storage"
Cohesion: 0.05
Nodes (61): DEFAULT_TEXT_SIZE, escapeHtml(), IMAGE_TYPES, imagesReady(), openBook(), openPdf(), openText(), parseEpub() (+53 more)

### Community 4 - "PC App Startup & Home"
Cohesion: 0.09
Nodes (76): homeEl, openBook(), opening, readerEl, showHome(), start(), takeOpenFiles(), addFiles() (+68 more)

### Community 5 - "Page Sound & Test Scripts"
Cohesion: 0.05
Nodes (9): book(), state(), book(), state(), Stream, cover(), main(), numbered() (+1 more)

### Community 6 - "PC Installer Config"
Cohesion: 0.05
Nodes (38): author, build, appId, directories, fileAssociations, files, nsis, portable (+30 more)

### Community 7 - "PC Electron Shell"
Cohesion: 0.07
Nodes (23): { app, BrowserWindow, Menu, ipcMain, net, protocol, screen, session, shell }, APP_DIR, BOOK_TYPES, createWindow(), fs, path, { pathToFileURL }, pending (+15 more)

### Community 8 - "PDF Rendering & Margin Crop"
Cohesion: 0.13
Nodes (6): Callback, CropResult, Layout, OpenResult, PdfEngine, ThumbResult

### Community 19 - "PC App Docs & Page Shell"
Cohesion: 0.16
Nodes (12): Content-Security-Policy (self + dictionaryapi.dev), #home container, #reader container, Local library storage in %APPDATA%\MyBookSpace, electron-builder dist (Setup + Portable exe), PC keyboard shortcuts, main.js Electron shell, MyBookSpace for PC (+4 more)

### Community 21 - "Library Transfer File"
Cohesion: 0.18
Nodes (3): Empty, NotLibrary, TransferFile

### Community 24 - "App Icon Artwork"
Cohesion: 0.33
Nodes (6): PC App Icon (icon.png, bundled), PC Art Icon (icon.png, rendered master), Bookmark Ribbon (#E8A33D amber), Open Book Glyph (white left page, cream #EADFC8 right page), Rounded Square Background (#3A2A22 dark brown), Icon SVG Source (icon.svg)

### Community 28 - "Formats & Transfer Docs"
Cohesion: 0.50
Nodes (4): In-app EPUB unzip and layout, test/smoke.py Playwright check, EPUB/TXT pagination on add, .mbs library transfer file

## Knowledge Gaps
- **75 isolated node(s):** `homeEl`, `readerEl`, `opening`, `IMAGE_TYPES`, `GOALS` (+70 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 189 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **19 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `ReaderActivity` connect `Android Reader Screen` to `Android Library Screen`, `Page Curl Drawing`, `PDF Render Thread`, `Reader Events Listener`, `Reader Settings Dialogs`, `Book Cover Views`, `Shelf Drag & Reorder`, `Saved Preferences`?**
  _High betweenness centrality (0.096) - this node is a cross-community bridge._
- **Why does `ReaderView` connect `Page Curl Drawing` to `Android Library Screen`, `Android Reader Screen`, `PDF Rendering & Margin Crop`, `Animations & Confetti`, `PDF Render Thread`, `Pinch Zoom & Gestures`, `Reader Events Listener`, `Page Navigation`?**
  _High betweenness centrality (0.088) - this node is a cross-community bridge._
- **Why does `Library` connect `Android Library Screen` to `Android Reader Screen`, `PDF Render Thread`?**
  _High betweenness centrality (0.052) - this node is a cross-community bridge._
- **What connects `homeEl`, `readerEl`, `opening` to the rest of the system?**
  _75 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Android Library Screen` be split into smaller, more focused modules?**
  _Cohesion score 0.05608042635658915 - nodes in this community are weakly interconnected._
- **Should `Android Reader Screen` be split into smaller, more focused modules?**
  _Cohesion score 0.06206140350877193 - nodes in this community are weakly interconnected._
- **Should `PC Reader Page Turning` be split into smaller, more focused modules?**
  _Cohesion score 0.07410004675081813 - nodes in this community are weakly interconnected._