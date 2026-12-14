![the curse of thousands of plugins - header](images/the%20curse%20of%20thousands%20of%20plugins%20-%20header.jpeg)

# No libs - no pain!

The title is a joke, of course, but only half of one.

## My home for documents

I've been a big fan of Obsidian for years, and by now it's the place for almost all of my papers. My lecture notes live there, next to drafts of articles like this one, diagrams, talk outlines and all the everyday paperwork, from job applications to rental agreements. Every one of them is a plain text file written in Markdown, a simple way to format text with a few symbols. Any other app can open it, copy it or back it up, even if Obsidian disappeared tomorrow.

A folder of text files isn't very exciting on its own, so Obsidian orginize it vaults with some basic functionality. However it's still pretty poor on its own. What brings it to life are plugins that anyone can write to give the app a new command, a new panel or a whole new trick. There are thousands of them, from calendars and task boards to tools that draw diagrams from a few lines of text. Since you install each one for a reason, your Obsidian slowly turns into a workshop built around the way you work.

Still, what really keeps me here is the editor. Raw Markdown is easy to type but not much fun to read (even it's clear to understand). Another  greatest thing "why Obsidian" - its Live Preview. It shows everything the way they're meant to look while you're still typing, and it reveals the symbols only on the line where your cursor is. That's a magic of WYSIWYG, or "what you see is what you get". You get a document that's easy to read and easy to carry around, and that pairing is what this whole story is about.

## The curse of thousands plugins

Then comes the day a finished note has to leave the vault. A syllabus has to go to a department that runs on Microsoft Word. An editor (or a mail app) wants a PDF, a contract has to be printed and signed by people who have never heard of Markdown. This is where the comfortable setup turns against me, because the person on the other end doesn't get the page you see on your screen. They get whatever the converter happens to produce. So how do I make a note arrive looking exactly the way it looked when it left?

Out of the box, Obsidian doesn't help much here. It has a basic "Export to PDF" command and that's about it. There's no Word export, no styles to choose from and no way to see the pages before the file is saved. I tried what every Obsidian user does and went searching in the plugin directory. I found one plugin for Word files, another one for PDF, and yet another one for presets that make a document look like a report or a paper instead of a plain note. Each of them did its own small job well enough, but none of them knew about the others. Each had its own settings and its own idea of what a heading or a table should look like. Eventually I ended up with dozen different plugins, which at some point started conflicting with each other as their functionality overlapped.

The real pain, though, was that I could see the result only after the file was already made. I exported, opened the file and looked. A table was split across two pages, a picture was far too big, or a heading sat alone at the bottom of a page with its text on the next one. So I went back to the note, changed something, exported again and opened the new file to check. With Word this is annoying but bearable, because I can fix small things right there in Word. But PDF is different! It's a finished document that nobody is supposed to edit, so every little mistake sends me around the whole loop one more time.

After enough rounds of this, I understood that the problem wasn't a missing plugin. I already had too many of them. What I needed was one tool that did everything in one place, with one set of styles for both formats and a preview that showed me the real pages before anything was saved. I looked for such a tool and couldn't find it anywhere.

## A Ferris in JavaScript's suit

![A Ferris in JavaScript suit](images/A%20Ferris%20in%20JavaScript%20suit.jpeg)

Before the story itself, I have a confession to make. I'm not a big fan of the Node.js ecosystem, the huge world of JavaScript and TypeScript. It's full of bloat, with packages pulling in other packages until even a small project carries hundreds or thousands of them. JavaScript has no strong types, so many mistakes show up only when the code is already running. Worst of all, the same input doesn't always give you the same result. Most packages let their own dependencies update quietly, so a project that built fine on Monday can behave differently on Friday, even though I haven't changed a single line.

My heart belongs to Rust, a language whose strict compiler catches most of my mistakes before the program ever runs. Rust fans proudly call themselves Rustaceans, after the language's unofficial mascot, a little orange crab named Ferris, and they're famous for one habit. When the tool we need doesn't exist, or exists but isn't good enough, we don't go looking for a workaround. We write our own, definitely in Rust, and the community even jokes about it with the motto "Rewrite it in Rust." So how does a true Rustacean solve my export problem? Easy. If I don't have it, I need to write it!

There was just one catch. Obsidian is built on Electron, which packs a Chromium browser and Node.js into one desktop app, and its plugins have to be written in JavaScript or TypeScript. In theory I could compile Rust to WebAssembly and load it from a plugin, but that would mean more build tools and more glue code, exactly the kind of extras I wanted to get rid of. So the crab put on JavaScript's clothing. I made peace with TypeScript, brought my Rust habits along, and kept Node's bad habits as far away from the plugin as I could.

The result is Z-Exporter, a plugin that turns a note into an editable Word document and a ready-to-send PDF, both from the same set of styles. It shows you every page before it saves anything, and it needs none of the usual heavy tools, such as Pandoc, LaTeX or LibreOffice, and not even Word itself.

## Opening the hood

Time to get technical. Before any Word file or PDF can appear, an Obsidian note has to travel a short road with few stops, and almost every later decision depends on how that road is laid out.

![Figure 1. The road a note travels, from Obsidian's renderer through the walker and the preset to the two writers, one for Word and one for PDF.|1069](diagrams/note-pipeline.drawio.svg)

The first stop is the renderer. Z-Exporter doesn't read the raw Markdown, instead it asks Obsidian to draw the note with the very same renderer that reading view uses, into an invisible box that is exactly as wide as the text area of the final page. That one choice brings a lot for free. Links between notes, embedded notes, callouts, Mermaid diagrams and even tables built by other plugins, like Dataview, all come out just as you see them on screen, because Obsidian itself drew them. 

The second stop is the walker. It goes through the drawn page element by element and turns it into a small document model, a plain list of headings, paragraphs, lists, tables and pictures, where each piece of text carries simple marks such as bold, italic, etc. The important thing about this model is what it leaves out. It records what the content is, never how it looks. A heading in the model is "a second-level heading with these words," not "17-point bold Arial in dark gray."

How things look is the job of the third stop, the preset. A preset is a recipe which actually decides how those "a second-level heading with these words" will be transformed into "17-point bold Arial in dark gray".

```ts
export const PLAIN: Preset = {
  id: "plain",
  name: "Plain",
  page: { size: "A4", margins: [72, 72, 72, 72] },
  fonts: { body: "Arial", heading: "Arial", mono: "Courier New" },
  colors: { text: "#1f2328", heading: "#111418", accent: "#2563c9" /* … */ },
  body: { align: "left", size: 11, lineHeight: 1.5, spaceBefore: 0, spaceAfter: 8 },
  headings: {
    h1: { size: 22, bold: true, color: "heading", font: "heading", lineHeight: 1.25, spaceBefore: 20, spaceAfter: 10 },
    h2: { size: 17, bold: true, color: "heading", font: "heading", lineHeight: 1.25, spaceBefore: 18, spaceAfter: 8 },
    // h3 to h6, lists, code, tables and the rest follow the same pattern
  },
};
```

A preset is also strict about what it may describe. It knows only what Word can draw, such as fonts, sizes, colors, spacing, indents, borders, shading and page size, and it has no words at all for rounded corners, shadows or gradients. A browser draws a box with soft shadows without blinking, but Word can't, but a preset that allowed one then would break the "same look" promise. So the limit is there on purpose (I actually set the goal to support the Markdown, not the **all Word** features).

The last stop is where the files are made, and here the path splits in two. A Word writer and a PDF writer both read the same model and the same preset. The width of every table column, the size of every picture and the space taken by every list bullet come from one shared layout module, so both writers can't disagree even if they wanted to. That makes the Word file and the PDF twins by design rather than by luck, which is exactly what I need. Word came first, so that's where the real work began.

## Word forgives everything

Word was the first one for a simple reason. A Word file that comes out slightly wrong can still be fixed in Word, so it's the safest place to learn. Thus the very first version did almost nothing. It took headings, paragraphs and lists and saved them as a `.docx` right next to the note, so opening that file and seeing my note inside Word, was a small but very happy moment.

The real goal, though, was a Word file that is truly Word, not something that only looks like it. The easy way to make a heading is to take plain text and make it big and bold. It looks right, but Word has no idea it's a heading. Z-Exporter uses Word's own built-in styles instead, Heading 1 to Heading 6, so the navigation pane shows the outline of the document and an automatic table of contents works with one click. Body text, list items, code and table text all get named styles of their own, built from the preset which actually becomes the central point to define the styles. So if the person receiving the file decides that all body text should be in another font, they change one style and the whole document follows. That's what "editable" really means.

Then came the first surprise, and it was hiding in something as innocent as line spacing. A preset says the line height is 1.5, and in a browser that simply means 1.5 times the font size. But the Word reads "1.5 lines" differently. It multiplies the font's own natural line height, which for most fonts is already a bit taller than the font size. The result is that Word's lines come out taller than the browser's, and after a few pages the page breaks no longer land in the same places. The fix was to stop asking Word to multiply anything. The plugin gives Word the exact spacing in points, so 11-point text with a line height of 1.5 gets lines exactly 16.5 points apart. The one exception is a paragraph holding a picture, which gets "at least" spacing instead, because an exact line would cut the picture off.

![Figure 2. Word's traps](diagrams/word-traps.drawio.svg)

Numbered lists had a trap of their own. Word leaves a fixed box in front of each item for its number, and everything is fine until the list reaches 10. The number "10." is wider than "9.", it no longer fits in the box, and Word pushes the text to the next tab stop, so item ten suddenly starts further right than all the others. Z-Exporter avoids this by measuring the widest number of each list with the real font before writing anything, and then making the box just wide enough to hold it. Every list also gets its own numbering, so a list that starts at 5 really starts at 5, and the next list starts again from 1.

Tables, code and pictures each needed a little thought too. Obsidian sizes table columns by their content, so the plugin keeps those proportions but stretches the table across the full width of the page, and the header row repeats at the top of every page when a long table runs over. Word has no such thing as a code block, so code becomes a shaded, bordered box with one cell, holding the lines in a monospace font, which is the closest real Word structure that still stays editable. Pictures stretch to the width of the text unless the note gives them a size of its own, as in `![[diagram.png|300]]`, and a picture that is too tall for the page shrinks until it fits, keeping its proportions.

All these fixes would be worth very little if you had to keep them in memory and apply every time you export a document. So ... presets! A preset packs every decision from above into a single choice, from the exact line spacing and the width of the number boxes to the look of tables and code and the size of pictures. You no longer need to know that any of these traps exist. Just pick a preset, and the plugin writes a Word file that steps around all of them. Plain, Classic, Report, Academic, Modern, Technical and Compact - every one of them uses fonts that come with both macOS and Windows, such as Arial, Georgia, Times New Roman, Verdana and Courier New, so the document looks the same on the recipient's computer as it does on mine. Moreover the export dialog lets you change the fonts, the text alignment and the paper size on top of it without undoing any of the fixes. Justified text, for example, spreads only the body paragraphs and list items, while headings, tables and code stay left-aligned, as they should.

![Figure 3. The same note exported with the Plain, Classic and Technical presets. The words don't change, only the recipe does.](images/presets.png)

With that, the Word side worked, and a Word file finally looked like the note it came from. Next came the PDF, and the first idea for it seemed almost too easy. Obsidian already carries a whole web browser inside it, and browsers have been printing pages to PDF for years. Why not simply let the browser do it?

## A detour through the browser

That's exactly what the first PDF writer did. As I mentioned previously, Obsidian runs on Electron, and Electron carries Chromium, the engine behind Google Chrome, so the plugin turned the preset into CSS, wrote the document model as an HTML page and asked a hidden browser window to print it. Thanks to the shared layout module, the table columns, list bullets and pictures already had the same sizes as in Word, so it felt like most of the work was done.

![Figure 4. The first PDF path. Everything up to the shared layout stayed the same, but the PDF side went through a CSS compiler, an HTML writer and a hidden Chromium window that printed the page.|1062](diagrams/chromium-path.drawio.svg)

However it wasn't, because a browser doesn't think like Word, and the CSS had to be taught Word's habits one by one. Line heights became exact values in points, just like on the Word side. Paragraph spacing needed a trick of its own, since a browser lets the space after one paragraph and the space before the next overlap and keeps only the bigger one, while Word simply adds them. A paragraph with 8 points after it, followed by a heading with 20 points before it, gets a gap of 20 points in a browser and 28 in Word. Kerning and ligatures had to be switched off, because Word leaves them off, and long words had to break where Word breaks them. A test compiled every preset both ways and checked that every number came out the same in the CSS and in the Word styles.

It worked for a little while. Not for a long as eventually the browser started to fight back. One day an export simply hung for minutes, because Chromium had decided that a page nobody can see doesn't need to be drawn. The fix was to keep the hidden page drawing and to put a time limit on every printing step. However another day, the outer borders of tables came out half as thick as the inner ones. Chromium paints borders on whole pixels, the edge of the printable page fell between two pixels, and the outer half of every border was cut off. The fix was to move the page edges onto whole pixels. Grrr...

Each of these problems could be solved, but each solution was another round of negotiation with the browser, and every new kind of document could start a new one - it was just like a small snowball transforming into the avalanche. The deeper trouble was that CSS can only describe Word's rules roughly. Where exactly a line ends, where the letters sit inside an exact line height ... Nightmare! I could keep arguing with Chromium case by case, or I could stop asking it at all. The only way to make the PDF agree with Word was to place every letter on the page myself. Rust way forever! 

## Writing a PDF by hand

That sounds scarier than it is, at least at first, because the file format itself turned out to be the easy part. A PDF is a list of numbered objects, such as dictionaries, numbers, strings and compressed streams, tied together by a page tree and a small table at the end that says where each object starts in the file. Each page carries a stream of simple drawing commands that say, in effect, "use this font at this size and put this text at this point." Here is a stripped-down page, simplified for reading, with the font object and the closing table left out.

```
1 0 obj << /Type /Catalog /Pages 2 0 R >> endobj
2 0 obj << /Type /Pages /Kids [3 0 R] /Count 1 >> endobj
3 0 obj << /Type /Page /Parent 2 0 R /MediaBox [0 0 595.28 841.89]
           /Resources << /Font << /F1 4 0 R >> >> /Contents 5 0 R >> endobj
5 0 obj << /Length 41 >>
stream
BT /F1 11 Tf 72 755 Td (Hello, PDF) Tj ET
endstream
endobj
```

Object 1 is the catalog, the entry point of the whole file, and it points to object 2, the list of pages. Object 3 is a single A4 page, 595 by 842 points, which uses font `F1` and draws whatever object 5 says. Object 5 is the drawing itself, and it reads almost like a sentence: begin text, use font `F1` at 11 points, move to 72 points from the left and 755 from the bottom, show "Hello, PDF", end text. My first experiment wrote a file like this in about 120 lines of code, with nothing but `zlib`, the compression tool built into Node, and its displayed and copied out correctly in the macOS PDF viewer.

![Figure 5. A one-page PDF from the inside. The objects sit in the file one after another, each points to the next by its number, and the xref table near the end records the byte where every object starts, so a viewer can jump straight to any of them.|1062](diagrams/pdf-structure.drawio.svg)

The real work was in the fonts. That first experiment embedded the whole of Arial and produced a 432 KB file for a few lines of text, so the plugin had to learn how to read TrueType font files and keep only the letters a document actually uses. It had to find the bold and italic faces of a family on disk. Moreover, when the chosen font lacks a character, such as a rare symbol, the plugin borrows it from a widely installed font like Helvetica Neue on a Mac or Segoe UI on Windows, the way Word does. And when a family has no bold or italic face at all, it fakes them the way Word does, thickening the outline of the letters for bold and slanting them by about 12 degrees for italic.

![Figure 6. Faking the missing styles. From a single Regular face, the PDF writer strokes the outline for bold, slants every glyph by 12 degrees for italic and does both for bold italic.|1062](diagrams/fake-styles.drawio.svg)

Then came the layout, which is the heart of the engine. Lines are filled greedily, one word after another until the next one doesn't fit, which is how Word fills them. There's no kerning and there are no ligatures. Line breaks follow the Unicode rules for where a line may break, justified text widens only the spaces and never stretches a paragraph's last line. Pages follow Word's defaults, so a heading never sits alone at the bottom of a page and a paragraph never leaves a single line behind. Same for tables - they repeat their header row on every page they cross, and a box that breaks across two pages gets its border closed on both sides.

The rest is careful bookkeeping. JPEG pictures go into the file unchanged, other pictures go in as compressed pixels with their transparency stored as a separate mask, headings become bookmarks in the PDF viewer's sidebar, and links stay clickable. All of this, from reading fonts to breaking lines to writing the objects, is about 2,800 lines of TypeScript code **without a single PDF library**. I made the built-in engine the default one, while Chrome stayed in the dialog as an alternative for the rare document it doesn't handle yet. And because the plugin now laid out every page itself, a new idea became possible, one that went straight back to the pain that started this whole story.

## See it before you save it

Remember the loop from the beginning of this story? Export the file, open it, find a table split across two pages, go back to the note, change something, export again and pray. The root of that pain was simple. I couldn't see the pages until the file already existed. With Chromium doing the printing, any preview would have been a guess, because only the browser knew where the pages would break. Now the plugin's own engine decides where every line and every page break falls before a single byte is written, so showing those pages is no longer a guess. The plugin just draws them.

So the export dialog grew a second half. On the left, it shows the document's pages one under another, laid out by the built-in engine with your installed fonts, the chosen preset, the paper size and orientation, the text alignment and the picture sizing. Every change in the dialog redraws the preview at once, and a font typed into a field is tried as soon as you pause typing. Switch from Plain to Classic and the pages change in front of you. Turn the page to landscape and you see at once whether the wide table now fits. A click on any page opens the pages large enough to read, starting at the page you clicked, and Escape brings you back to the dialog with every choice as you left it.

![Figure 7. The export dialog. The pages on the left are laid out by the same engine that writes the PDF, and they are redrawn whenever a choice on the right changes.](images/export-dialog.png)

A preview is only useful if it's fast, so it does as little work as it can. Pages are drawn only when they scroll into view, the note is prepared once for each page width and then reused, and if you change your mind quickly, a slow layout from an older choice never replaces the pages of a newer one. Even long notes stay quick to preview.

The most important thing about this preview, though, is what it is not. It's not a picture that tries to look like the PDF. It is the PDF's own layout, the very same lines and page breaks that the engine is about to write into the file.

Here is how it works. When you change a choice in the dialog, the note goes through the same road as a real export, through the walker, the preset and the layout engine, and comes out as a list of laid-out pages, where every line, box and picture already has its exact position in points. A real export would now hand those pages to the PDF writer. The preview hands them to a tiny drawing step instead, which turns each page into a simple SVG picture, the kind of vector drawing a browser shows natively, and places every piece of text, every table border and every picture exactly where the PDF writer would put it. The text is even drawn with the same installed fonts the engine measured, and each run of text is held to the width the layout gave it, so a line can't come out a little longer on screen than it will be on paper.

![Figure 8. How the preview is drawn. It follows a real export all the way to the laid-out pages, then turns them into SVG with the same fonts, while the PDF writer and its file are left for the moment you press Export.|1062](diagrams/preview-path.drawio.svg)

That's also why the preview is fast. All the slow parts of making a file are simply skipped. There's no hidden browser window to load and wait for, no font to cut down and embed, nothing to compress, no file to write to disk and no PDF viewer that has to open the result and draw it again. What's left is the layout itself, which is plain arithmetic over font measurements the plugin has already read, and arithmetic is something a computer does very quickly. The Word file and the Chrome-printed PDF follow the same layout rules as well, so what you see in the preview is what you get in either format, apart from the occasional line that breaks a word earlier or later.

![Figure 9. The enlarged preview, opened at the page that was clicked, with the note's name and the page in view in its title.](images/preview-enlarged.png)

And with that, the loop from the beginning of this story is gone. What used to be export, open, fix and repeat is now a glance at the left side of a dialog. It all started with a missing export button and a dozen plugins that didn't know about each other, and it ended with a Word writer, a PDF engine and a page preview, all built on one shared idea, that a note leaving Obsidian should look exactly the way it looked inside it. Keeping that promise meant owning the last step of the export, from the preset down to every letter on the page, instead of chaining other people's tools. If you'd like to try it, Z-Exporter is free and open source, and you can find it, along with its releases and installation steps, at [github.com/eugenezimin/z-exporter](https://github.com/eugenezimin/z-exporter).
