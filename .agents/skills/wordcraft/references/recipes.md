# Recipes

Every call was run against WordCraft 0.22.0 (`971dbbeb` and `556a6104`) in the browser, through Iqra's own tools and bridge (`b531e2a`). Paragraph numbers are examples: take yours from the newest snapshot.

"Message part 2 and 3" means the two fixed sentences in SKILL.md, "Message form". They are shortened to `…` here; write them out.

## Contents

1. Correct and rewrite text
2. Headings and styles
3. Filled table, rows and cells
4. Lists
5. Header, footer and page number
6. Table of contents
7. Footnote, caption and link
8. Search and replace
9. Pictures
10. Comments
11. Tracked changes
12. Page layout and charts
13. PDF and saving
14. Undo

## 1. Correct and rewrite text

One word or number. Take the shortest `find` that occurs once.

```json
{"aendringer":[{"handling":"ret","afsnit":6,"find":"12 procent","tekst":"14 procent","begrundelse":"Rettet efter brugerens ønske"}]}
```

Rewrite a whole paragraph: leave `find` out. For more than one paragraph, call `laeg_plan` first and put all of them in one call. Keep names, numbers and who does what; tell the user if something was left out.

**Check:** the paragraph has the new text, and no numbers have been lost.

## 2. Headings and styles

New heading text: as recipe 1. The style stays.

Make a paragraph a heading:

```json
{"aendringer":[{"handling":"formater","afsnit":9,"typografi":"Heading 2"}]}
```

Change the look of all headings on one level, with `brug_vaerktoej`:

```json
{"afsnit":2,"trin":[{"vaerktoej":"styles.modify","indstillinger":{"style":"Heading 1","chr":{"color":"1F4E79"}}}],"begrundelse":"Gør alle overskrifter på niveau 1 blå. …"}
```

**Check:** `typografi` in the snapshot is `Heading2`, without a space.

## 3. Filled table, rows and cells

Table after paragraph 9:

```json
{"afsnit":9,"placering":"efter","trin":[{"vaerktoej":"insert.spreadsheet","indstillinger":{"values":[["Dato","Aktivitet"],["14. juni","Sommerfest"]],"header":true}}],"begrundelse":"Indsætter en tabel med dato og aktivitet. …"}
```

An empty paragraph follows the table. That is normal.

One cell. `tekst` is the whole new text of the cell; `find` is refused here:

```json
{"aendringer":[{"handling":"ret","afsnit":7,"celle":{"raekke":2,"kolonne":2},"tekst":"52.000"}]}
```

New row with content takes two turns:

1. Propose the empty row, with the last row as `celle`:

   ```json
   {"afsnit":7,"celle":{"raekke":3,"kolonne":1},"trin":[{"vaerktoej":"table.insertRowBelow","indstillinger":{}}],"begrundelse":"Tilføjer en tom række nederst i tabellen. …"}
   ```

2. Say: "Når du har godkendt rækken, så skriv 'fortsæt', så foreslår jeg teksten." In the next turn, fill in the cells in one call:

   ```json
   {"aendringer":[{"handling":"ret","afsnit":7,"celle":{"raekke":4,"kolonne":1},"tekst":"I alt"},{"handling":"ret","afsnit":7,"celle":{"raekke":4,"kolonne":2},"tekst":"73.000"}]}
   ```

A new column works the same way, with `table.insertColumnRight`. Check totals yourself before you write them.

**Check:** the number of rows and the text of every cell.

## 4. Lists

There is no list style, so a new list takes two turns:

1. `laeg_plan`, then one `foreslaa_aendringer` with an `indsaet` per item. Give them the same `afsnit`, in the order they should stand.
2. When they are approved, `laeg_plan` and one `brug_vaerktoej` per item, with the numbers from the new snapshot:

   ```json
   {"afsnit":10,"placering":"hele","trin":[{"vaerktoej":"para.bullets","indstillinger":{"kind":"bullet"}}],"begrundelse":"Gør afsnittet til et punkt. …"}
   ```

**Check:** the items stand in the right order.

## 5. Header, footer and page number

Look at the header and footer in the snapshot first. If there is text already, ask whether it goes, stays or is combined.

```json
{"afsnit":1,"trin":[{"vaerktoej":"insert.header","indstillinger":{"text":"Klubben Nord"}},{"vaerktoej":"insert.pageNumber","indstillinger":{"position":"bottom","align":"center"}}],"begrundelse":"Skriver 'Klubben Nord' i sidehovedet og sætter sidetal nederst i midten. Det erstatter 'Fortroligt'. …"}
```

**Check:** the header reads exactly as proposed, and old footer text is still there.

## 6. Table of contents

Right under the title, before paragraph 2:

```json
{"afsnit":2,"placering":"foer","trin":[{"vaerktoej":"references.toc","indstillinger":{"levels":2,"title":"Indhold"}}],"begrundelse":"Indsætter en indholdsfortegnelse under titlen. …"}
```

It lists paragraphs with heading styles. If the document has none, propose the styles first.

Update after a heading has changed: `references.updateToc` with `{}`, with a line of the contents list as `afsnit`.

**Check:** every heading is in the list once.

## 7. Footnote, caption and link

Footnote right after "12 procent":

```json
{"afsnit":6,"find":"12 procent","placering":"efter","trin":[{"vaerktoej":"references.footnote","indstillinger":{"text":"Kilde: regnskabet for 2025"}}],"begrundelse":"Sætter en fodnote lige efter '12 procent'. …"}
```

Without `find`, the note goes at the end of the paragraph. Say which of the two you proposed.

Caption over a table. This gives "Tabel 1: Regnskab 2025":

```json
{"afsnit":7,"celle":{"raekke":1,"kolonne":1},"trin":[{"vaerktoej":"references.caption","indstillinger":{"label":"Tabel","text":"Regnskab 2025","position":"above"}}],"begrundelse":"Sætter teksten 'Tabel 1: Regnskab 2025' over tabellen. …"}
```

Link on a word that is already there:

```json
{"afsnit":9,"find":"sommerfest","trin":[{"vaerktoej":"insert.link","indstillinger":{"url":"https://example.org/"}}],"begrundelse":"Gør 'sommerfest' til et link til https://example.org/. …"}
```

Use only an address the user gave.

**Check:** the paragraph still has all its text, and the footnote is in the snapshot.

## 8. Search and replace

There is no replace-all command. Go through the snapshot: paragraphs, table cells, header, footer and captions. Then:

1. `laeg_plan` with the number of places.
2. One `foreslaa_aendringer` with a `ret` per place (at most 40 a call). Keep capital letters and grammar: "Foreningen" becomes "Klubben", "foreningens" becomes "klubbens".
3. Header and footer with `insert.header` or `insert.footer`: write the whole new text.

If the snapshot is cut off, say that you have only covered the part you can see.

**Check:** look for the old word in the new snapshot, also in header and footer.

## 9. Pictures

**A logo in the header.** When the user has attached a picture and you have `foreslaa_logo`:

```json
{"billede":1,"placering":"hoejre","bredde_mm":40,"sider":"alle","begrundelse":"Sætter logoet til højre i sidehovedet på alle sider. …"}
```

What the header already holds stays. No picture yet: "Vedhæft logoet som PNG eller JPG her i chatten, så foreslår jeg det i sidehovedet."

**Anywhere else** you can't insert one. Say: "Jeg kan ikke indsætte billedet herfra. Sæt det ind under titlen, og skriv 'fortsæt', så foreslår jeg bredden og en alternativ tekst."

Afterwards, 4 cm wide with alt text:

```json
{"afsnit":2,"objekt":1,"trin":[{"vaerktoej":"picture.size","indstillinger":{"width":113}},{"vaerktoej":"picture.altText","indstillinger":{"text":"Foreningens logo"}}],"begrundelse":"Gør billedet 4 cm bredt og giver det en alternativ tekst. …"}
```

Don't describe a picture you haven't seen; ask the user.

## 10. Comments

You can't add one. Say so at once, give the text and the place: "Markér 25.000 i rækken Tilskud, og vælg Review › Comments › New Comment. Forslag til teksten: 'Er beløbet for tilskud bekræftet?'"

## 11. Tracked changes

The snapshot shows whose changes are waiting. You can explain them and point out problems, such as swapped digits or a changed meaning. The user accepts or rejects them in Iqra's list of changes, and turns tracking on or off there. You can't do it, not even when the user says that you needn't ask.

## 12. Page layout and charts

Landscape:

```json
{"afsnit":1,"trin":[{"vaerktoej":"layout.orientation","indstillinger":{"value":"landscape"}}],"begrundelse":"Vender siden til liggende format. …"}
```

It applies to the whole section. If the user has marked text, add `"udenforMarkering": true` only when they asked for something that affects the whole page.

Chart after paragraph 11, only with numbers from the document or the user:

```json
{"afsnit":11,"placering":"efter","trin":[{"vaerktoej":"insert.chart","indstillinger":{"type":"column","title":"Medlemmer","data":{"categories":["2024","2025"],"series":[{"name":"Medlemmer","values":[210,240]}]}}}],"begrundelse":"Indsætter et søjlediagram over medlemmer. …"}
```

## 13. PDF and saving

You can't export. Say: "Jeg kan ikke lave PDF'en herfra. Vælg File › Export › Export PDF, og kald den 'rapport 2025'." If tracked changes are waiting, name them first, so the PDF doesn't show something undecided.

Iqra saves a new version when a proposal is approved. Don't say that a file is saved unless you have been told.

## 14. Undo

You have no undo.

- A text proposal: propose the opposite, for example `"fed": false` or the old wording.
- A command: propose the opposite when there is one (`layout.orientation` with `portrait`, `table.deleteRow` for a row you added). Otherwise point to undo in WordCraft.
- Say: "Fortryd i WordCraft fjerner også det, der er rettet bagefter. Den tidligere version ligger i Filer."
