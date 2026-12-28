# lord-research-humanities

The full research lifecycle plus the skills a humanities project runs on: source acquisition, close reading of a corpus, and the annotation and citation discipline a primary-source argument needs.

For A project whose evidence is text, image or archive: history, philosophy, linguistics, literature, classics, theology, area studies.

This repository is self-contained: 7 field skills plus 128 lifecycle skills, all in `skills/`. It carries the shared pipeline at core commit `d67fd6b` (d67fd6b866dce621627515ed32f5d143d8ca2208).

## Start

```bash
git clone https://github.com/LORDOOLAA/lord-research-humanities
cd lord-research-humanities
python3 skills/capability-profile/scripts/profile.py --interview   # the entry interview, eleven questions
python3 skills/capability-profile/scripts/profile.py --check       # blocks on anything unanswered
python3 skills/capability-profile/scripts/profile.py --route       # which journey, and how deep the study can go
```

Then follow the route it prints. If you already have a research question, ideation is skipped and you start at the prior-art check; if you only have an area, ideation runs first. The weeks to your deadline set the depth tier, and the tier caps how many experiments, baselines and ablations the plan may contain.

## What this area covers

- Sources: `acquire-sources`, `ingest-source`, `add-to-library` for getting primary and secondary material into one place with its provenance.
- Working knowledge: `semantic-wiki-review` and `wiki-graph` for a linked note base over the corpus rather than a pile of files.
- Text extraction: `markitdown` and `liteparse` turn PDFs, scans and office documents into text that can be read closely and quoted accurately.
- Style and citation: the core's `citation-management`, `citation-audit`, `citation-forensics` and `literature-review` carry reference discipline; no Chicago-style skill is vendored (see below).
- Argument and evidence: the core's `open-ended-coding`, `evidence-ledger` and `plain-language-summary` carry annotation and claim tracing.

## Field skills in this repository (7)

| Skill | What it does |
|---|---|
| `acquire-sources` | Use AFTER literature-review and BEFORE ingest-source to obtain the actual PDFs for the A+B graded sources. Auto-downloads Open-Access PDFs into the... |
| `add-to-library` | Add ONE document (a PDF) directly to the shared master library — outside the project ingest flow. Auto-discovers the bibliographic metadata, VERIFIES... |
| `ingest-source` | Use when adding a scholarly source (PDF, book chapter, article) to the research project wiki under a specific focus. Produces a focus-driven Source... |
| `liteparse` | Local document and PDF parsing that returns spatial text with bounding boxes. Use for extracting text from PDFs, DOCX, Office files, and images;... |
| `markitdown` | Converts heterogeneous documents and selected URIs to Markdown with Microsoft MarkItDown for text analysis, search, and LLM/RAG ingestion. Covers... |
| `semantic-wiki-review` | Use when the user asks for a *content* review of the wiki — contradictions between pages, outdated claims overtaken by newer sources, weakly... |
| `wiki-graph` | Use to build and query the knowledge wiki as a graph. Exports an interactive self-contained graph.html plus graph.json / graph.graphml... |

## What this repository does not cover

- No TEI/XML encoding skill, no palaeography or manuscript-description tooling, no epigraphy.
- No corpus-linguistics pipeline (tagging, parsing, collocation statistics); `text-classification` lives in the social-science repo.
- No language-specific resources for classical or non-English corpora.
- No style manual: the only Chicago-style skill found was licensed PolyForm Noncommercial, so it was left out.

## How this pipeline changes for this field

Humanities work changes the pipeline before the design stage. There is usually no experiment, so `capability-profile`'s route sends most projects straight to source work, and the prior-art stage is a source-criticism stage: who wrote this, when, for whom, and what does the archive omit. Evidence is quoted rather than measured, so the checkers shift from `number-audit` to `citation-audit`, `citation-forensics` and `evidence-ledger`, and a quotation that cannot be traced to a page is the equivalent of an untraceable number. Interpretation is the method, which makes the review panel's novelty and section seats more relevant than its statistics seat. The field layer here is thin and honest about it: five research-workflow skills and two text-extraction skills are what could be sourced under a permissive licence. TEI encoding, corpus linguistics and manuscript studies are not represented.

## Licence

MIT for the pipeline and for everything written for this repository (`LICENSE`, Copyright 2026 Adel Abbas). The vendored skills keep their own licences: 7 MIT for the 7 field skills, and MIT or Apache-2.0 for the lifecycle skills, each recorded in `CREDITS.md` and `upstream.lock`, with `ORIGIN.md` and `LICENSE-UPSTREAM` in every vendored folder. Nothing vendored has been modified.

Changes to this repository are listed in `CHANGELOG.md`.
