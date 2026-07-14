# HW2 Part 3 — Semantic HTML Replica

Replica of the sample scientific-article page from
`github.com/EthanLDot/cse134b_hw2_starter`, built with the Part 3 tag list:
`aside, datalist, tr, figure, search, abbr, code, select, td, figcaption,
address, dfn, pre, option, th, blockquote, hgroup, kbd, hr, details, caption,
cite, dd, svg, summary, col, ins, dt, optgroup, table, colgroup, del, dl`

All 32 verified present and used in context (not just dumped on the page) —
e.g. `<del>`/`<ins>` around the actual "original method / replaced with"
passage, `<dl>` for the participant groups AND the device spec sheet,
`<details>`/`<summary>` hiding the QED-3000 technical section, `<col span="3">`
grouping the three data columns in Table 1, `<datalist>` + free-text `<input>`
for the keyword field, `<optgroup>`-separated `<select>` for the coffee types.

Same no-CSS/no-JS rules as Part 2 apply — `styles.css` is border-only.

## Deliberately excluded from the sample PDF
Per the assignment's own instruction not to include irrelevant PDF text:
- The browser print header/timestamp ("10/9/25, 8:09 PM...")
- The sample's own working title ("Scientific Typography - Step 1...")
- The `127.0.0.1:8080/page1.html` URL and page numbers
- The "NOTE: the svg does not have to match..." aside in the Figure 2
  caption — that's an instruction to the student, not article content

## Before you submit
- **This must be a separate Netlify deployment** from both HW1 and HW2
  Part 2, per the rubric.
- Run the real W3C validator once it's live — I checked tag balance,
  duplicate IDs, `label`/`input` pairing, and full tag coverage locally,
  but couldn't reach validator.w3.org from this sandbox.
- `assets/starbucks.jpg` is the actual image from the starter repo.
