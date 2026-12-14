# No libs - no pain!

A three-part story about Z-Exporter, an Obsidian plugin that turns a note into an editable Word document and a ready-to-send PDF from one shared set of styles, shows every page before anything is saved, and needs neither Pandoc, LaTeX, LibreOffice nor Word itself. The source lives in a single file, `No libs - no pain.md`, which DEV.to publishes as three separate parts.

The first part starts with Obsidian as a home for every kind of document, from lecture notes to rental agreements, and with the day one of those notes has to leave the vault for a department that runs on Word or an editor who wants a PDF. A dozen plugins, each doing one small job and none aware of the others, turn every export into a loop of exporting, opening the file, finding a split table and starting over. The author, a Rustacean who would rather write the missing tool than chain workarounds, makes peace with TypeScript because Obsidian plugins have to be written in it, and keeps the Node.js habit of piling up dependencies as far from the plugin as possible.

Published on [DEV.to](https://dev.to/eugene-zimin/no-libs-no-pain-hjg) on December 14, 2026.

## Part 2: Opening the hood

The second part follows a note down the road it travels. Obsidian's own renderer draws it into an invisible box as wide as the final page, a walker turns the drawing into a small document model that records what the content is but never how it looks, and a preset supplies the look in terms that Word can actually draw. The Word writer then uses Word's built-in heading and body styles so that the result stays truly editable, and it steps around two quiet traps along the way, Word's own reading of a 1.5 line height and the number box that overflows once a list reaches ten. Seven presets built on fonts shipped with both macOS and Windows carry all of these fixes in a single choice.

Published on [DEV.to](https://dev.to/eugene-zimin/opening-the-hood-3c36) on December 14, 2026.

## Part 3: The PDF. Standalone.

The third part tells how the PDF writer left the browser behind. The first version printed through a hidden Chromium window, and every gap between CSS and Word's rules, such as collapsing paragraph margins, pages that never got drawn and table borders cut in half on a pixel edge, had to be negotiated case by case. The replacement writes the PDF by hand in about 2,800 lines of TypeScript without a single PDF library, with font subsetting, fallback glyphs, faked bold and italic, and a layout engine that breaks lines and pages the way Word does. Because the plugin now knows where every line falls before a byte is written, the export dialog can show the real pages as an SVG preview that redraws with every change, which finally closes the export, open and fix loop that started the story. Z-Exporter is available at [github.com/eugenezimin/z-exporter](https://github.com/eugenezimin/z-exporter).

Published on [DEV.to](https://dev.to/eugene-zimin/the-pdf-standalone-11g) on December 14, 2026.
