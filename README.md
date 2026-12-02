# R-Writer (Rust + Tauri)

A lightweight, paginated desktop word processor built with **Tauri v2** (a small Rust shell around a web-based editor). It opens and saves `.docx`, `.odt` and `.txt` files. Current version: **1.8.0**.

## Project Structure
- `src-tauri/` — Rust shell, Tauri v2 configuration and bundler settings (`.deb` and AppImage targets)
- `ui/` — the editor itself: `index.html` (all the editor logic and styling), `jszip.min.js` (reads and writes the `.docx`/`.odt` zip containers) and `fonts/` (the bundled fonts)
- `.github/workflows/build-deb.yml` — GitHub Actions build that produces a Linux `.deb` installer
- `.github/workflows/build-windows.yml` — GitHub Actions build that produces a Windows installer (`.exe`, NSIS)

Both workflows run on pushes to `main`/`master`, on pull requests and on manual dispatch. On a `v*` tag they also attach the installer to the GitHub Release.

## Using R-Writer

**The window.** A toolbar across the top holds Open, Save, the document name, page size, font, font size and the Bold / Italic / Underline buttons. A status bar at the bottom shows the current page, the page count and the word count (plus messages such as "Opened …" or "Saved …").

**Pages.** The document is shown as real paper sheets, laid out live as you type. Choose **A4** (default), **A3** or **A5** from the page-size menu. Margins are 0.5 inch on every side. If the window is narrower than the page, the sheets scale down to fit.

**Opening files.** Click **Open…** (Ctrl+O) and pick a `.docx`, `.odt` or `.txt` file. Text, bold, italic, underline, font and font size are read from `.docx` and `.odt` files. Fonts the app doesn't have are mapped to the closest bundled one (see Fonts). Other content such as images, tables and headers is not loaded. If you have unsaved changes you are asked to confirm before another file replaces them.

**Saving files.** Click **Save** (Ctrl+S), choose Word document (`.docx`), OpenDocument text (`.odt`) or Plain text (`.txt`), and confirm. The file is named after the **Name** box and is handed to you as a download, so it goes wherever your system saves downloads. `.txt` keeps the text only, with no formatting. The window title shows `*` while there are unsaved changes, and closing with unsaved changes asks first.

**Editing.** Typing, Enter, Backspace/Delete (including by word and by line), arrow-key movement across page boundaries, selection, cut, copy, paste and IME/composed input all work. Pasting from outside the app brings in plain text. Copying and pasting inside R-Writer keeps the formatting. Dragging and dropping text is disabled.

**Undo/redo:** Ctrl+Z, and Ctrl+Y or Ctrl+Shift+Z (up to 200 steps; quick typing is grouped into one step).

| Shortcut | Action |
|---|---|
| Ctrl+O | Open |
| Ctrl+S | Save |
| Ctrl+B / Ctrl+I / Ctrl+U | Bold / italic / underline |
| Ctrl+Z | Undo |
| Ctrl+Y or Ctrl+Shift+Z | Redo |

(On macOS, Cmd works in place of Ctrl.)

## Formatting
Bold, italic and underline are available from the toolbar and the keyboard.
- With nothing selected, a button only changes the text you type **from that point on**; text you already typed keeps its formatting. Turn a style on, type, then turn another on (or off) and carry on.
- With text selected, the button toggles that style on the selection only. If every character in the selection already has the style it is removed, otherwise it is added to all of them.
- Moving the caret picks up the formatting of the character before it, and the toolbar buttons show what is active.
- The **font** menu works the same way: with nothing selected it sets the font for text you type from now on (earlier text keeps its font); with text selected it changes just that text. The menu shows the font at the caret, and is blank if the selection mixes fonts.
- The **size** menu (in points: 6 to 72) works the same way. The default is 10.5pt. Each line is as tall as the biggest character on it, so a line of small text stays tight and a line with one large word grows to fit it. Sizes from opened files that aren't in the menu (for example 9.5pt) are added to it.
- Formatting is stored per character, so changing a style or font never alters text typed earlier.
- Line spacing is fixed at 1.35 times the font size, with no space between paragraphs. Every Enter starts a new paragraph.

## Fonts
R-Writer ships with its own fonts, so the font menu is the same on every computer and does not depend on what is installed. Nothing needs to be installed and no restart is needed.

| Menu name | Notes |
|---|---|
| Liberation Serif | Default; metric-compatible with Times New Roman |
| Liberation Sans | Metric-compatible with Arial |
| Liberation Mono | Metric-compatible with Courier New |
| Liberation Sans Narrow | Metric-compatible with Arial Narrow |
| OpenDyslexic | Designed to be easier to read for people with dyslexia |

Regular, bold, italic and bold italic are bundled for the Liberation fonts. For OpenDyslexic the editor loads the regular face only, so bold and italic on it are synthesised by the browser engine. Licences are in `ui/fonts/LICENSES.txt`.

When you open a file that uses another font, R-Writer picks the nearest one: names containing *dyslexic*, *narrow*/*condensed*, *mono*/*courier*/*consolas*/*menlo*/*monaco*/*code* or *sans*/*arial*/*helvetica*/*calibri*/*verdana*/*tahoma*/*segoe*/*roboto*/*lato*/*inter* map to the matching bundled font, and everything else becomes Liberation Serif.

## Compatibility with Word and LibreOffice
Exported files describe the same layout the editor shows: the same page size, 0.5 inch margins, line spacing, font, size, bold, italic, underline and kerning, so text wraps the same way in Word or LibreOffice Writer as it does on screen. A page break can still land one line apart, because Word and Writer space the top of a paragraph slightly differently. Files written in Word with other fonts will look different in R-Writer, since those fonts are replaced by the bundled ones, and if you save such a file again the font names in it change to the bundled ones.

Not supported: images, tables, lists, headings and styles, colours, alignment other than left, headers/footers, page numbers, find and replace, spell-checking, and printing.

## Building Locally (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install -y libwebkit2gtk-4.1-dev build-essential curl wget file libxdo-dev libssl-dev libayatana-appindicator3-dev librsvg2-dev
curl -sL https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js -o ui/jszip.min.js
cargo install tauri-cli --version "^2.0.0"
cargo tauri build --bundles deb
```
The `curl` step is needed because the `ui/jszip.min.js` in the repository is only a placeholder; without the real library, opening and saving `.docx`/`.odt` will not work. The GitHub Actions builds do this step for you.

The compiled `.deb` will be generated at:
`src-tauri/target/release/bundle/deb/R-Writer_1.8.0_amd64.deb`

To build the AppImage instead, run `cargo tauri build --bundles appimage`.

On Windows, `cargo tauri build --bundles nsis` produces the installer at `src-tauri/target/release/bundle/nsis/`. Download the same `jszip.min.js` file into `ui/` first.
