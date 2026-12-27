# Pages

A page is something finished that the person judges by using it or by looking. It stands on a board beside the reasoning, or in a folder of its own.

## A page on the board

A page is something finished that the person can judge by using it: a prototype, a variant, a chart, a picture. It runs inside a frame on the board, and the person opens it, rejects it or pins a note to a spot. Give the size it is made for in `size`, such as `[390, 844]` for a phone. Tie it to the ideas it carries out (`shows`) and to those it fails (`misses`). What they said about it goes in its `from`. Make a chart or a drawing when a set of figures or a shape explains an idea better than a sentence, and leave the rest as text.

When a group comes down to choices only the person can make, lay it out as a page too, because a list lets them read about a choice and a page lets them try it. Show what you found about each choice, and beside it the thing the choice changes, changing as they choose: the text with the sentence struck out, the screen with the other layout. Start it from your recommendation, marked as yours, with the strongest case against it. Take the shape from the subject: things sorted by what becomes of them, two sides set against each other, steps on a line, options against criteria. Name the group in `group`, so that its heading opens the page, and let the page tell the board what their choices come to, which the person then hands over with one press ([how](model.md#what-a-page-tells-the-board)). Speak to the person as "you" on it. One or two choices that can be answered with yes or no stay suggestions; a page is for choices that hang together or have to be seen. Do not put the same choice to them twice. A group that only explains stays a list.

## A folder of pages

For variants of a design, screens before and after, drafts of a document, or pictures to choose from, there is nothing to write but the pages:

```
python3 "${CLAUDE_SKILL_DIR}/scripts/board.py" open <folder>
```

Run it as a background task. Every HTML file, picture, Markdown or text file, table (CSV), video and sound file in the folder is a page; a subfolder is a panel with its name over it. A file is shown again as soon as it is saved, and its earlier version is kept. Name files and folders so that they sort in the order to be read. An HTML page is one self-contained file and may say more in its `<head>`:

```html
<title>B, the list stays open</title>
<meta name="canvas-width" content="390">
<meta name="canvas-height" content="844">
<meta name="canvas-parent" content="base.html">
<meta name="canvas-description" content="One tap fewer, but the title moves down.">
```

The parent is the page this one was made from, as a path from the folder or from beside the file; several are separated by commas. The page then stands to the right of it, and the person can swap the two in one place to see what changed. For before and after, make the after page a child of the before page. The size is 1280 by 800 when none is given, so give the screen as it is now the same tags as the variants. A page runs without storage and without access to other files, holds still while it is too small to see, and Esc closes it unless the page handles the key with `preventDefault`.

Look at the board before the person does, with `?look` added to the address: nothing done there is kept. Your message says which one you would take, why, and what speaks against it.

The person opens a page, goes through them one by one, adopts, rejects or keeps each, and pins notes to a spot or to words. `wait`, `read`, `show`, `reply` and `export` take the same folder. `show` lists every page by its path with the choice and the notes. Work from what they adopted, put the next version beside it as a new file with the adopted page as its parent, and keep what they rejected for comparison. Decisions a folder already has from HTML Canvas are taken over the first time it is opened. `board.py list` prints the boards on this machine.
