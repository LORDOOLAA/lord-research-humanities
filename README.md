# lord-research-humanities

Seven agent skills for a humanities project, on top of the 128-skill research pipeline: getting sources in, turning PDFs and scans into text that can be quoted, keeping a linked note base over the corpus, and reviewing what that base actually says.

It is for work whose evidence is a text, an image or an archive: history, philosophy, literature, classics, theology, area studies. There is no experiment and usually no dataset, so the pipeline shifts from measurement to source criticism, and from number checks to citation checks.

The seven field skills are vendored from public repositories, unchanged, with their upstream commits in `CREDITS.md`. The 128 lifecycle skills are the shared pipeline at core commit `5d2103f` (5d2103f352596a5cafe91886802c20c6b7b75a2b).

## Start

```bash
git clone https://github.com/LORDOOLAA/lord-research-humanities
cd lord-research-humanities
python3 skills/capability-profile/scripts/profile.py --init        # writes capabilities.yaml
python3 skills/capability-profile/scripts/profile.py --interview   # the entry interview, eleven questions
python3 skills/capability-profile/scripts/profile.py --check       # blocks on anything unanswered
python3 skills/capability-profile/scripts/profile.py --route       # which journey, and how deep the study can go
```

Then follow the route it prints. If you already have a research question, ideation is skipped and you start at the prior-art check; if you only have an area, ideation runs first. The weeks to your deadline set the depth tier, and the tier caps how many experiments, baselines and ablations the plan may contain.

## What this area covers

- Sources: `acquire-sources`, `ingest-source` and `add-to-library` get primary and secondary material into one place with its provenance attached.
- Working knowledge: `semantic-wiki-review` and `wiki-graph` turn the corpus into a linked note base rather than a pile of files, and review it for contradictions and stale claims.
- Text extraction: `markitdown` and `liteparse` turn PDFs, scans and office documents into text that can be read closely and quoted with a page reference.
- Reference discipline: the core's `citation-management`, `citation-audit`, `citation-forensics` and `literature-review` carry it; no Chicago-style skill is vendored (see below).
- Argument and evidence: the core's `open-ended-coding`, `evidence-ledger` and `plain-language-summary` carry annotation and claim tracing.

## Field skills in this repository (7)

| Skill | What it does |
|---|---|
| `acquire-sources` | Use AFTER literature-review and BEFORE ingest-source to obtain the actual PDFs for the A+B graded sources. |
| `add-to-library` | Add ONE document (a PDF) directly to the shared master library — outside the project ingest flow. |
| `ingest-source` | Use when adding a scholarly source (PDF, book chapter, article) to the research project wiki under a specific focus. |
| `liteparse` | Local document and PDF parsing that returns spatial text with bounding boxes. |
| `markitdown` | Converts heterogeneous documents and selected URIs to Markdown with Microsoft MarkItDown for text analysis, search, and LLM/RAG ingestion. |
| `semantic-wiki-review` | Use when the user asks for a *content* review of the wiki — contradictions between pages, outdated claims overtaken by newer sources, weakly supported assertions, missing cross-references that the structural linter cannot detect. |
| `wiki-graph` | Use to build and query the knowledge wiki as a graph. |

## What this repository does not cover

- No TEI/XML encoding skill, no palaeography or manuscript-description tooling, no epigraphy.
- No corpus-linguistics pipeline: tagging, parsing and collocation statistics are not represented in any of the eleven repositories.
- No language-specific resources for classical or non-English corpora.
- No style manual: the only Chicago-style skill found was licensed PolyForm Noncommercial, so it was left out.

## How this pipeline changes for this field

Humanities work changes the pipeline before the design stage. There is usually no experiment, so `capability-profile`'s route sends most projects straight to source work, and the prior-art stage becomes a source-criticism stage: who wrote this, when, for whom, and what does the archive omit. Evidence is quoted rather than measured, so the checkers shift from `number-audit` to `citation-audit`, `citation-forensics` and `evidence-ledger`; a quotation that cannot be traced to a page is the equivalent of an untraceable number. Interpretation is the method, which makes the review panel's novelty and section seats more relevant than its statistics seat.

The field layer is thin and honest about it: five research-workflow skills and two text-extraction skills are what could be sourced under a permissive licence. TEI encoding, corpus linguistics and manuscript studies are not represented.

## Licence and credits

MIT for the 21 skills written for the pipeline and for everything written for this repository (`LICENSE`, Copyright 2026 Adel Abbas). The vendored skills keep their own licences: MIT for all seven field skills here, and MIT or Apache-2.0 across the lifecycle layer. Each is recorded with its upstream commit in `CREDITS.md` and `upstream.lock`, and every vendored folder carries `ORIGIN.md` and `LICENSE-UPSTREAM`. Nothing vendored has been modified.

Changes to this repository are listed in `CHANGELOG.md`.
