# Preview

**F3** opens and closes the preview panel on the right. It shows the file under the
cursor, even when that file is not marked; with no cursor, the first marked file.
Moving focus to another region leaves the preview where it is.

## Formats

| Content | Preview |
| --- | --- |
| PNG, JPEG, WebP, GIF, AVIF | The image (GIF: its first frame) |
| SVG | The rendered image |
| Audio and video | A player with play/pause, seek bar and time |
| Markdown, HTML | Rendered (Reader), or the source as text |
| PDF | Scrolling pages with selectable text |
| CSV, TSV | A table, or the raw text |
| DOCX, ODT, EPUB, RTF, FB2 | Converted with Pandoc |
| reStructuredText, Org, LaTeX, Textile, MediaWiki, DocBook, OPML, Typst | Converted with Pandoc, or the source as text |
| XLSX, XLSM, XLS, ODS, PPTX, PPT, ODP | Converted to PDF with LibreOffice |
| Other text and source code | Syntax-highlighted text |

Everything except images, SVG, audio and video needs the default `preview-rich`
build feature (WebKitGTK and poppler). Pandoc, LibreOffice and the GStreamer
codec packages are detected when needed. When something is missing, the preview
says what, for example "Rich preview needs pandoc — install it (e.g. `pacman -S
pandoc`) to render this file." or the name of a missing GStreamer plugin. See
[[Install]] for the packages.

Empty files, broken links, unreadable files, files that look binary and Git LFS
pointers get an explanation instead of a blank panel.

## The toolbar

Depending on the format, the preview toolbar offers:

| Control | Effect |
| --- | --- |
| Pin | Keep this file in the preview while you browse; unpin to follow the cursor again |
| Show pinned file | Open the pinned file's folder with it selected |
| ◫ / Aa | Switch between the rendered view and the source text |
| `#` | Line numbers in the text view |
| `±` | Git diff of the file against the repository |
| Theater | Full-width preview |

A pinned file stays through navigation and toggling the preview until you unpin it
or the file disappears. When the file changes on disk (also when an editor saves it
by replacing it), the preview reloads.

## Text and source

A text preview shows at most `[preview] max_text_lines` lines (2000) and reads at
most `max_text_kib` (2048 KiB); a cut-off preview says so. Source code is
highlighted with colours that follow the theme. Line numbers are off by default
(`[preview] line_numbers`); the `#` button toggles them for the session, and they
are not part of copied text.

The diff view shows the file's changes against Git, with added and removed line
counts in the preview's status strip. Clicking `#` or `±` while the rendered view is
shown switches to the text view with that option on.

## Tables

A CSV or TSV table shows its first row as the header, up to 500 rows and 50
columns with cells cut at 200 characters; a note says what was left out. The raw
text view of the same file can be searched with Ctrl+F; the table cannot.

## PDF

PDF pages fit the panel's width and scroll vertically. Text can be selected by
dragging, double-clicking a word or triple-clicking a line; the page's context
menu offers Copy and Select page. The status strip shows the current page and the
page count.

## Links in previews

Clicking a link in a Markdown or HTML preview:

- to a local file or folder (including relative links and `file://` URIs) opens
  it in the file list: a folder is entered, a file is selected in its folder;
- to anything else (`https:`, `mailto:`, …) opens it with the system handler only
  when `[preview] external_links = true`. Off (the default), the click is refused
  and the status bar names the setting.

Scripts in a previewed page do not run, and `javascript:` links are refused.

## Audio and video

Audio and video open paused. Space plays and pauses while the file view or preview
has focus (otherwise Space keeps its usual role of marking). With the seek bar
focused, Left/Down and Right/Up seek. The **Play next** toggle goes on to the next
row when a file ends, playing it if it is media; it stops at the last row.

## Find in the preview

**Ctrl+F** opens a find bar for previews with text: rendered documents, source
text and PDFs.

| Key | In the find bar |
| --- | --- |
| Enter | Next match |
| Shift+Enter | Previous match |
| Escape | Close the bar and its highlights; focus returns where it was |

Search ignores case and wraps around. In a PDF it scans the pages in order, starting
at the visible page, and also finds matches broken across lines. A PDF without a
text layer says "no text in this PDF". Counts stop at 100 000 matches; above that
the total is unknown. A cut-off text preview can only count what it shows.
Images, media and the table view have nothing to search.

## Width and theater

The preview starts at 30 % of the window's width. Drag its divider, or hold **F3**
and press **Left** to make it wider or **Right** to make it narrower; it steps
through 20 %, 30 %, … 90 %. Tapping F3 alone toggles the preview (it acts on
release, so F3 plus an arrow does not toggle it). Widening past the widest step
enters theater mode, and narrowing below the narrowest step closes the preview.

**Theater mode** (**Shift+F3**, or the toolbar button) hides the sidebar and file
list and gives the preview the full width; header and status bar stay. Focus moves
into the preview, and Escape there leaves theater mode. A preview opened only for
theater closes with it. Theater mode needs a file to preview and is not remembered
across restarts; the preview width is.

## Keyboard inside the preview

When the preview has focus (F6 or Ctrl+Tab), Tab and Shift+Tab move between the
toolbar's controls, Space or Enter activates the focused one, and the arrow keys
scroll a focused document. Ctrl+C copies the selected text of a document.
