# Approved commands

71 commands. Everything else is blocked: if a task needs another command, tell the user that you can't do it from the chat.

**This list does not replace the running version.** Find each command with `find_vaerktoejer` first. If it isn't found, or its settings differ, the running version wins.

- **Tested:** 0.22.0, commits `971dbbeb` and `556a6104`, in the browser build (Chromium). All 50 commands under "Commands for `brug_vaerktoej`" ran, changed the saved .docx, and one undo of their steps gave the same file back.
- **0.21.0:** all 71 ids exist there (source comparison, not run).
- **Headless:** the same engine registry; not every setting was run there. **Desktop:** not tested.
- **Iqra:** the calls in [recipes.md](recipes.md) ran through Iqra's own bridge. The other commands ran directly in WordCraft.

Classes: **change** = propose first. **always** = deletes or overwrites, so name what is lost and never treat a general permission as approval.

Unless noted, a command answers with only the cursor position (`anchor`, `focus`). That says nothing about whether the result is right: read the next snapshot.

## Commands for `brug_vaerktoej`

None of these is recorded by Track Changes here, because Iqra turns tracking off while they run. Each proposal is approved on its own. Settings marked `*` are required for a useful result, also where WordCraft doesn't demand them.

### Tables

Point at a cell with `celle` (counted from 1), except for the first two, which use `"placering": "efter"` on a paragraph.

| Command | Settings | Class | Why it is on the list |
|---|---|---|---|
| `insert.spreadsheet` | `values`* rows of equal length, as text; `header`: true; `style` | change | A filled table in one step |
| `insert.table` | `rows`*, `cols`* (numbers) | change | Only when the user wants an empty table |
| `table.insertRowAbove` | `{}` | change | Add a row |
| `table.insertRowBelow` | `{}` | change | Add a row |
| `table.insertColumnLeft` | `{}` | change | Add a column |
| `table.insertColumnRight` | `{}` | change | Add a column |
| `table.merge` | `{}`; `celle` with `tilRaekke`, `tilKolonne` | change | Shared heading over several cells |
| `table.split` | `columns`*, `rows` | change | Divide a cell |
| `table.style` | `style`*, for example `Table Grid` | change | Look of the whole table |
| `table.cellAlign` | `value`*: `topLeft`, `topCenter`, `topRight`, `centerLeft`, `center`, `centerRight`, `bottomLeft`, `bottomCenter`, `bottomRight` | change | Right-align amounts |
| `table.repeatHeader` | `{}`, in the first row; switches on and off | change | Heading row on every page |
| `table.altText` | `text`* | change | Accessibility |
| `table.sort` | `column`* (counted from **0**), `header`*: true, `descending` | change | Sort rows |
| `table.autofit` | `mode`*: `contents`, `window`, `fixed` | change | Column widths |
| `table.deleteRow` | `{}` | always | Delete a row and its content |
| `table.deleteColumn` | `{}` | always | Delete a column and its content |
| `table.deleteTable` | `{}` | always | Delete the table |

### Text, lists and styles

Use `"placering": "hele"` for the whole paragraph, or `find` for a part of it.

| Command | Settings | Class | Why it is on the list |
|---|---|---|---|
| `para.bullets` | `kind`: `"bullet"`; `off`: true removes | change | Bulleted list; there is no style for it |
| `para.numbering` | `kind`: `"numbered"`; `off`: true removes | change | Numbered list |
| `para.indent` | `{}` | change | Indent one step |
| `para.outdent` | `{}` | change | Back one step |
| `para.lineSpacing` | `value`* (1, 1.5, 2) | change | Line spacing |
| `para.spacing` | `before`, `after` in points | change | Space around paragraphs |
| `para.pageBreakBefore` | `value`*: true or false | change | Start a section on a new page |
| `format.highlight` | `color`*: `yellow`, `brightGreen`, `turquoise`, `pink`, `none` | change | Highlight |
| `format.strikethrough` | `value`* | change | Strikethrough |
| `format.font` | `name`* | change | Font |
| `format.size` | `size`* in points | change | Font size |
| `format.clear` | `{}` | always | Remove formatting. With `hele` the paragraph also becomes `Normal`: a heading or a bullet is lost. With `find` that happened too in `971dbbeb`, but not in `556a6104` |
| `styles.modify` | `style`*; `chr` such as `{"color":"1F4E79"}` | change | Change all headings of one level at once |

### Header, footer and page number

| Command | Settings | Class | Why it is on the list |
|---|---|---|---|
| `insert.pageNumber` | `position`*: `bottom` or `top`; `align`*: `left`, `center`, `right`; `format`: `"x of y"` | change | Page number. Existing footer text stays, the number gets its own line. Answers `story` |
| `insert.header` | `text`* | always | Replaces the whole header. Answers `story` |
| `insert.footer` | `text`* | always | Replaces the whole footer. Answers `story` |
| `insert.removeHeader` | `{}` | always | Removes the header |
| `insert.removeFooter` | `{}` | always | Removes the footer |

`"x of y"` writes "Page 1 of 3" in English.

### References

| Command | Settings | Class | Why it is on the list |
|---|---|---|---|
| `references.toc` | `levels`* 1 to 9, `title` | change | Contents list from the headings |
| `references.updateToc` | `{}` | change | After headings have changed |
| `references.removeToc` | `{}` | always | Removes the contents list |
| `references.footnote` | `text`*; `find` with the words it belongs to | change | Footnote right after the words, or at the end of the paragraph without `find`. Answers `id` |
| `references.caption` | `label`* (`"Tabel"`, `"Figur"`), `text`* without a colon, `position`*: `above`, `below` | change | Numbered caption |

### Insert and page layout

| Command | Settings | Class | Why it is on the list |
|---|---|---|---|
| `insert.pageBreak` | `{}`, with `"placering": "foer"` | change | Page break |
| `insert.link` | `url`*, with `find` | change | Link on existing text |
| `insert.chart` | `type`*, `title`, `data`*: `{"categories":[…],"series":[{"name":…,"values":[…]}]}` | change | Chart from numbers in the document. Answers `chart`, `width`, `height` |
| `chart.title` | `text`*; the chart as `objekt` | change | Chart title. Answers `chart` |
| `chart.editData` | `data`*; the chart as `objekt` | always | Overwrites the numbers. Answers `chart` |
| `picture.altText` | `text`*; the picture as `objekt` | change | Accessibility. Answers `object` |
| `picture.size` | `width`* in points (1 cm = 28.35); the picture as `objekt` | change | Size, proportions kept. Answers `count`, `object` |
| `layout.margins` | `preset`*: `normal`, `narrow`, `moderate`, `wide` | change | Margins |
| `layout.orientation` | `value`*: `portrait` or `landscape` | change | Any other value flips the page |
| `layout.size` | `name`*: `A4`, `A5`, `Letter` | change | Paper size |

The four commands with `objekt` were tested through the test copy of Iqra's tools. A chart inserted after a paragraph stands in the same paragraph, so it is that paragraph's `objekt`.

## Commands behind `foreslaa_aendringer`

You never name these. They run when a text proposal is shown, and Track Changes records them.

| Command | Your field | Class |
|---|---|---|
| `text.insert` | `ret`, `indsaet` with `tekst` | change |
| `text.delete` | `slet`, or `ret` with empty `tekst` | always |
| `para.style` | `typografi` | change |
| `format.bold` | `fed` | change |
| `format.italic` | `kursiv` | change |
| `format.underline` | `understreget` | change |
| `format.color` | `farve` (`RRGGBB`) | change |
| `para.align` | `justering` | change |

## Commands only the bridge runs

Never propose these. They are listed so that developers can compare.

| Command | Used for | Class |
|---|---|---|
| `document.inspect` | Snapshot | read |
| `review.changes` | Find proposals and the user's changes | read |
| `edit.undoHistory` | Depth before and after a command | read |
| `select.range` | Go to the place; offsets are UTF-8 bytes | change |
| `file.setAuthor` | The proposal's own mark, then the user's name again | change |
| `review.trackChanges` | On for text, off for commands, then as before | change |
| `review.newComment` | Marks the place of a waiting command | change |
| `review.deleteComment` | Removes that mark | always |
| `review.accept` | Approve | always |
| `review.reject` | Reject | always |
| `edit.undo` | Roll back a failed command | always |
| `file.save` | Save after approval | always |
| `file.new` | New document | change |
