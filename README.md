# African Charter Researcher

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24841548.svg)](https://doi.org/10.5281/zenodo.24841548)

**Live:** https://lszoszk.github.io/african-charter-researcher/ · **Dataset:** https://huggingface.co/datasets/lszoszk/african-charter-researcher

A search engine over the decisions of the African Commission on Human and Peoples' Rights (Banjul) and the judgments, rulings, orders and separate opinions of the African Court on Human and Peoples' Rights (Arusha), the Commission's general comments, principles and guidelines, concluding observations on State reports and resolutions, and the decisions and general comments of the African Committee of Experts on the Rights and Welfare of the Child (ACERWC), at the level of the numbered paragraph. The name comes from the African Charter on Human and Peoples' Rights and the African Charter on the Rights and Welfare of the Child, the main treaties of the three bodies. Until December 2026 the tool was called Banjul Researcher, and its old address redirects here. It is an independent research tool, not affiliated with the African Commission, the African Court or the ACERWC.

Corpus built on 2026-12-24: 1,802 documents (32 of them general comments and guidelines, 85 concluding observations, 578 resolutions) and 93,058 paragraphs, plus 60 unofficial English machine translations of documents published only in French or Portuguese (decisions and concluding observations of the Commission, a separate opinion of a judge of the Court, documents of the ACERWC).

## What it does

- **Search** every paragraph with phrases, `OR`, `NOT`, prefixes (`indigen*`) and field operators: `violation:7`, `nonviolation:2`, `article:ICCPR-14`, `state:Kenya`, `case:245/02`, `year:2015-2020`, `body:court`. The footnotes of a paragraph are searched together with its text. Filters for the body, the type of decision, the respondent State, the year, the language and the operative part only. Results can be grouped by decision or listed by paragraph, and each paragraph links to the PDF at the right page and copies a citation. A link such as `?q="free legal assistance"` opens a search.
- **Check** finds the citations of the Commission and the Court in a pasted text (communication and application numbers, "X v State", "cited above") and checks that the number exists and matches the name, that the pinpointed paragraph exists, and that a quotation matches the decision word for word. The text stays in the browser.
- **Ask** a question in plain words: paragraphs are found by meaning (voyage-4-large vectors together with a word search, reranked by Voyage rerank-3) and shown in sections by the kind and weight of the source: case law, separate opinions, general comments and guidelines, concluding observations, resolutions. No answer is written; the paragraphs are quoted. The question goes to the tool's server and to Voyage AI (not stored).
- **Citations** shows which cases cite which: a map of the cases by body and year, where a click on a case draws its links and lists the citing paragraphs; the most cited cases, general comments and guidelines; the States whose cases are cited most; whom the three bodies cite over time; and how many citations stand only in footnotes. It can be filtered by the citing body and by respondent State.
- **Statistics** for the three bodies, filtered by body, years and respondent State: decisions by year and by type, articles found violated by State, how often an alleged article is found violated, the time to a decision (estimated from the case number), themes over time, citations between the bodies, the most cited documents and separate opinions by judge. Each number opens the decisions behind it in Search, and each chart has a table and a CSV file.

## Use with your AI assistant

The MCP server [mcp-banjul](https://github.com/lszoszk/mcp-banjul) offers the same search and citation check to Claude, ChatGPT and other assistants that support the Model Context Protocol. Connector address: `https://150.254.115.204/banjul-mcp/mcp` (Claude Code: `claude mcp add --transport http african-charter https://150.254.115.204/banjul-mcp/mcp --scope user`).

## How the corpus was prepared

- Sources: the Commission's library at https://achpr-library.uwazi.io and the Court's AJUDATA at https://ajudata.african-court.org (English versions of the Court's documents, including its advisory opinions), and the ACERWC's website at https://www.acerwc.africa (English, else French). Identical files listed twice are kept once.
- Born-digital PDFs are read from their own text layer. Scans (404 files, 7,467 pages) were read again with Chandra OCR 2, because the text layer they carry is too poor to search. Where a scanned page had handwritten marks, the OCR model sometimes described them in words ("Handwritten signatures and initials, including …"); these descriptions, found by a language model and checked to occur word for word, are removed, together with the six-digit page stamps of the Court's scans. Checked against the OCR, the text layer of born-digital files differs in about 0.3% of words; a manual check of 25 OCR paragraphs (1,853 words) against the scans found no word errors.
- Paragraphs are found by their numbers: the longest consistent sequence of numbered paragraphs in a document is taken as its structure. Running heads, footers and signature blocks are left out. The footnotes are shown under the paragraph that holds their marker (the machine translations have none). Documents without numbered paragraphs are split by page.
- Findings of violation. Court: extracted from the operative parts by rules; checked against the statuses the Court records in AJUDATA, they agree in 96% of the violations found and find 93% of those recorded (born-digital judgments; 97% and 84% for scanned judgments). Commission: its library records no findings and the Commission often decides an article only in its reasoning, so the findings of its 177 decisions on the merits are read from the decision by a language model (Claude Sonnet), which must give the paragraph and the exact words each finding rests on; the words are checked automatically against the text. On 68 (decision, article) pairs checked against the text, chosen among the hardest cases, the reader was right in all 68 (the rules in 37); the check set was itself prepared with a model, so this is an upper bound. The reader reads the African Charter only; findings on the Maputo Protocol come from the operative part, by the rules used for the Court. The ACERWC's decisions on the merits are read in the same way as the Commission's, on the African Charter on the Rights and Welfare of the Child. Alleged articles are those claimed by the complainant or applicant, plus those the body ruled on.
- Machine translations of the 51 Commission decisions published only in French or Portuguese, and of the other documents published only in French, follow the method of the HUDOC Researcher translations (instructions, glossary, examples from official translations, automatic checks). On three decisions with an official English version, chrF is 70–80. They are marked as unofficial, are searched by default (a document and its translation are listed once), and show the original paragraph by paragraph.

## Files

| File | Content |
|---|---|
| `index.html` | the whole application |
| `docs.json` | the documents with their metadata and findings (`docs`), section headings (`heads`), build information (`info`) |
| `p0.json` … | the paragraphs: `rows` of `[document index, paragraph number, PDF page, heading index, text]` from position `start` |

## Limits

- The Court is covered in English only; the Commission in the language of its library.
- The text may contain OCR errors, and in some documents (mostly separate opinions and a few early decisions) the paragraph numbering could not be recovered, so they are divided by page. The PDF is the authoritative version.
- Findings and machine translations are research aids: confirm them in the decision before relying on them.

## Privacy

The site counts visits with GoatCounter, without cookies or personal data, and not when the browser asks not to be tracked; clicks on links and results are counted by their label, but the citations found in Check are not. The text pasted into Check never leaves the browser. Fonts are loaded from Google Fonts.

## Licence and citation

Software: PolyForm Noncommercial 1.0.0 (`LICENSE`). Curated dataset (paragraphs, metadata, findings, themes, citation links, translations): CC BY-NC-SA 4.0 (`LICENSE-DATA`). The documents are the work of the Commission, the Court and the ACERWC (`NOTICE`). The project is not affiliated with or endorsed by any of these bodies, and it is a research aid that does not constitute legal advice.

Szoszkiewicz, Ł. (2026). *African Charter Researcher* [Computer software and dataset]. Zenodo. https://doi.org/10.5281/zenodo.24841548
