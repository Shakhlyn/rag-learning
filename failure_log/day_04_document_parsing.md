# Day 4: Document parsing failures

Date: 2026-12-29
Checked: the 12 `_elements.json` files in `data/processed/`
Tools: Docling (PDF, DOCX), unstructured (HTML, MD, PPTX)

All 12 files were parsed without errors. The problems below are in the
**content** of the results.

## Fix first

| # | Problem | Files | Why it matters for RAG |
|---|---|---|---|
| 1 | Formulas are missing | DPR paper | Content is lost without any warning |
| 2 | Menus and links saved as content | Wikipedia, Postgres | Junk chunks show up in search |
| 3 | Pictures are not saved | DPR paper, NIST, ITJP, scan | Charts and figures can't be found |
| 4 | Markup left in the text | FastAPI | Noise in the embeddings and answers |
| 5 | Too many or too few headings | ITJP, slides, RAG plan, Word | Heading-aware chunking (Day 5) depends on them |

---

## PDF

### 01_dpr_paper_two_column.pdf
Column order is correct, and headings are good.

- **Formulas missing.** Docling found 5 formulas, but their `text` is empty, so
  `build_elements` skips them.
  - Fix: use `item.orig` when `text` is empty (rough text), or turn on
    `do_formula_enrichment` in Docling (slower, gives LaTeX).
- **Table 2 caption saved twice** (page 5). The table's text has `&amp;` where the
  caption has `&`, so the duplicate check doesn't match.
  - Fix: run `html.unescape()` on the table text in `build_elements`.
- **Broken accent.** `Oğuz` became `O˘guz` (page 1).
- **Inline math is hard to read.** Example: `{〈qi, p+i , p-i,1 , ...〉}mi=1` (page 3).

### 02_nist_ai_risk_framework.pdf
Page headers and footers were removed correctly.

- **Loose page numbers.** `5`, `10`, `11`, `12`, `20` from the List of Figures are
  separate elements (page 5).
- **"Continued on next page"** is saved as content in 5 places (pages 27 to 37).
- **Jumbled table** on page 16: sentences are cut and spread over the wrong cells.
- **Long tables are split by page** (Table 1 on pages 27 and 28), so one table
  becomes several elements.
- **9 pictures**, 4 with a caption. None are in the elements.

### 03_irs_w9_form.pdf
- **Stray characters.** `.` (4 times) and `-` (3 times) are separate elements (page 1).
- **Side label became a heading:** `Print or type.` (page 1).
- **Form structure is lost.** Checkboxes and fields are a flat list, so it is not
  clear which question a checkbox belongs to.

### 04_scanned_page.pdf (OCR)
Very good for a scan. All sections were found.

- **Misread text:** `FAST FÓRWARD` (should be `FORWARD`), and `chopping' notes`
  (opening quote lost).
- **1 picture**, not in the elements.

### ITJP report
- **Too many headings:** 192. Every glossary term on pages 8 and 9 (`BGB`, `DB`,
  `FIR`...) is a heading.
- **Cover and page noise:** `L`, `0`, `4` (page 1), `口` (page 7), `T` (page 27), and
  some page numbers.
- **Broken Bangla text:** `BANDUKJUDDHO (বন্দুু কযুু দ্ধ)` (page 8).
- **Wrong type:** a normal note on page 81 is marked as `code`.
- **31 pictures**, 11 with a caption. None are in the elements.

---

## HTML

### 06_wikipedia_rag.html
- **Language menu saved as content:** 25 items (`العربية`, `বাংলা`, `Deutsch`...).
- **`[edit]`** is saved 13 times.
- **Link boxes and categories** at the end are saved as tables and list items, all
  under the heading `References`.
  - Fix: keep only the main article (`#mw-content-text`) with BeautifulSoup before
    parsing, and drop `[edit]`.

### 09_postgres_index_types.html
Headings and code are good.

- **Site text at the top:** news, version links (6 elements with no heading).
- **`Prev / Up / Next`** navigation is saved as tables, at the top and bottom.
- **Table of contents** repeats all section names as text.
- **`#`** is left at the end of headings: `11.2.1. B-Tree #`.

### RAG in 30 Days_ Daily Plan.html
- **Words stuck together:** `Day 14 h` (should be `Day 1`, `4 h`),
  `Start herePinecone: Vector embeddings`.
- **Too few headings:** only the 7 weeks. Days are plain text, so a task doesn't say
  which day it belongs to.

---

## Markdown

### 07_pgvector_readme.md
Good result. Headings, code and tables are kept.

- **No parent heading.** `Linux and Mac` doesn't say it is under `Installation`.
  (This affects every file: we keep only the nearest heading.)

### 10_fastapi_first_steps.md
47 of 173 elements contain leftover markup:

- Heading ids: `First Steps { #first-steps }`
- Tip markers: `/// tip` and `///`
- HTML in code: `<font color="#4E9A06">`
- **Code examples are missing.** Only the include line is there:
  `{* ../../docs_src/first_steps/tutorial001.py *}`

---

## PPTX

### sample_rag_deck.pptx
Slide numbers and the table are good.

- **Too many headings** on slide 3: `Partition`, `Normalize`, and full sentences.
- **Loose numbers:** `1`, `2`, `3`, `4` are separate elements.
- **Cards are split up:** on slide 3 all titles come first, then all descriptions, so
  they are no longer next to each other.

---

## DOCX

### 08_word_tables.docx
- **No headings.** Titles such as `Nested Table` came through as plain text.
- **Nested table saved twice:** inside the outer table (`e f g&t h`) and as its own table.
- **No page numbers** (`page` is `None`). Normal for Word files.

---

## Not parsed yet

- `05_alice_in_wonderland.epub`: needs `pandoc` and `unstructured[epub]`.

## Good for several files

- Drop elements with no letters or digits (`.`, `-`, `口` needs its own rule).
- Keep the full heading path (`Installation > Linux and Mac`), not only the nearest one.
- Save pictures with page number and caption.
