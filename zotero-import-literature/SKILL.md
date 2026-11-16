---
name: zotero-import-literature
description: "Import academic literature into Zotero from paper titles, DOI lists, BibTeX/RIS, URLs, or PDFs. Use when the user asks to import/add papers, references, citations, literature, paper titles, or paper PDFs into Zotero, including 导入文献, 论文题目导入, PDF导入Zotero, 去重导入, or 导入到Zotero分类. Use an available Zotero integration, confirm the destination, validate metadata, deduplicate, and verify imports."
---

# Zotero Import Literature

Use this skill to prepare, deduplicate, import, and verify academic references in Zotero. Treat Zotero as the source of truth for existing records, and use paper PDFs only as metadata sources unless the user explicitly asks to attach files.

## Non-Negotiable Gates

1. Discover available Zotero integrations and their actual capabilities. Prefer an available Zotero MCP when it supports the required operation; use `$zotero:Zotero` helpers as an alternative where installed. Load and follow that skill when using its helpers. An MCP used only for reads does not establish that importing is available. If no integration can perform a required operation, continue safe preparation and report the missing capability; do not claim an import succeeded.
2. Do not import anything unless the user has specified a destination Zotero collection/class, collection key, or explicitly says to use the currently selected Zotero collection.
3. If the destination is missing, ambiguous, library-root only, or not currently selected when using connector import, resolve the target before writing. Use available collection data or the current Zotero selection when it is unambiguous; otherwise ask the user to name/select the target collection and optionally list available collections.
4. Check metadata before import. DOI is a high-priority field: normalize it, verify it against a reliable metadata source when possible, and never invent one.
5. Deduplicate before import. Existing Zotero items and duplicate candidates in the current batch must be skipped or flagged, not imported again.
6. Verify after import. Re-search imported items and compare title, creators, year, venue, DOI, and destination before reporting success.
7. Do not require structural key audits for normal connector imports. If the installed `$zotero:Zotero` helper exposes a key-audit command, run it after manual repair or other low-level Zotero maintenance, not as a hard gate for ordinary BibTeX/RIS imports.

## Workflow

### 1. Intake and Traceability

Separate the user's inputs into titles, DOIs, URLs, BibTeX/RIS snippets, and PDF paths. Keep a small manifest that maps each source input to one candidate record so every final decision can be traced back to the original title or file.

For PDFs, extract metadata from embedded XMP, first pages, and visible DOI/title text. Prefer available local tools such as `pypdf`, `pymupdf`, `pdfinfo`, or Zotero's indexed full text; if the current environment already has usable PDF tooling, use it. If no PDF tooling is available, do not guess from filenames; report the missing capability or ask to install tooling when that is appropriate for the user's environment. OCR scanned PDFs only when OCR tooling is already available or the user approves that extra step. Do not trust the filename as bibliographic metadata. Treat PDF attachment import as a separate action: do not claim that PDFs were attached if only bibliographic records were imported.

### 2. Zotero Readiness and Destination

When a Zotero MCP is available, inspect its current tool schemas and confirm the intended library and collection. For `llm-for-zotero`, `library_search` with `entity: collections`, `mode: list`, and `view: tree` lists collections; match the full path and library and retain the returned numeric collection ID. Search may be scoped to the selected library by default, so set the library explicitly when necessary and supported. A collection key, name, and numeric ID are distinct identifiers; do not guess conversions. If the user asks for the current selection, verify the selected collection through an available supported interface before writing.

Alternatively, when `$zotero:Zotero` is available, use its commands:

```bash
python3 <plugin-root>/skills/zotero/scripts/zotero.py status --json
python3 <plugin-root>/skills/zotero/scripts/zotero.py collections --json
python3 <plugin-root>/skills/zotero/scripts/zotero.py selected-target --json
```

If the selected integration fails, use another available supported integration when appropriate and report any unresolved blocker.

If the user named a collection, match it against the returned collection list. If exactly one collection matches in the intended library, use it. If multiple or zero matches are found, ask the user to choose.

Connector import writes to Zotero's currently selected library/collection, not to a collection name passed on the command line. If the user named a destination, run `selected-target --json` before import and confirm the selected target matches that destination. If it does not match, ask the user to select the target collection in Zotero or explicitly approve using the current selection. Do not import to the library root unless the user explicitly chose the root library.

### 3. Metadata Enrichment and Quality Check

For each candidate, prefer DOI-first lookup, then title-based lookup. Reasonable sources include DOI.org/Crossref, publisher pages, arXiv, PubMed, Semantic Scholar, or high-quality BibTeX/RIS supplied by the user. Use web/API lookup when needed and available. Keep lookups lightweight: do not require API keys for the normal path, and use supplied BibTeX/RIS or DOI pages as the fallback when public metadata APIs are unavailable.

Before import, each candidate should have:

- title
- creators/authors
- year
- venue or source
- DOI when one exists for the work
- source trace, such as input line, PDF path, URL, or supplied BibTeX/RIS

Normalize DOI values by stripping URL prefixes such as `https://doi.org/`, trimming punctuation, and preserving the canonical DOI string. If a DOI is conflicting, flag the item for review instead of silently importing. If a work type normally has a DOI and the DOI cannot be verified, mark it `needs-review`; for arXiv-only preprints, theses, books, reports, or other legitimate DOI-less works, keep a stable identifier such as arXiv ID, ISBN, URL, or publisher page and make the missing DOI explicit in the report.

Reject low-confidence metadata matches. A title-only fuzzy match is not enough for automatic import unless authors/year also agree strongly.

### 4. Deduplication

Deduplicate in two layers:

1. Within the candidate batch, compare normalized DOI first, then normalized title, then title + first author + year.
2. Against Zotero, search by DOI when available, then exact/near-exact title, then author-year/title combinations.

Use the available Zotero MCP search, or `$zotero:Zotero` search/inventory commands, for Zotero checks. For `llm-for-zotero`, use `library_search` with `entity: items`, `mode: search`, and DOI or title; inspect returned metadata and collection membership, result limits, and pagination. Search the intended library, not just the target collection, to catch existing items elsewhere. A truncated or failed search does not prove absence.

For the helper route:

```bash
python3 <plugin-root>/skills/zotero/scripts/zotero.py search "<doi-or-title>" --json
python3 <plugin-root>/skills/zotero/scripts/zotero.py inventory --json
```

Use this decision table for both batch and Zotero deduplication:

| Evidence | Action |
| --- | --- |
| Normalized DOI exactly matches | `skip-existing` or `skip-duplicate-input` |
| Normalized title, first author, and year all match | `skip-existing` or `skip-duplicate-input` |
| Title is near-identical and venue/year are compatible, but author data is incomplete | `needs-review` |
| Title is similar but authors or year conflict | `needs-review` |
| No DOI match and title/author/year do not match existing records | `import` if metadata quality gates pass |

If Zotero already contains the work, skip import and record the existing Zotero item key. If a possible duplicate is uncertain, mark it for review rather than importing another copy.

### 5. Pre-Import Manifest

Prepare a concise manifest before writing:

```text
source | action | title | authors | year | venue | DOI | destination | note
```

Actions should be `import`, `skip-existing`, `skip-duplicate-input`, `needs-review`, or `blocked`. If the destination gate is not satisfied, stop before calling an import command. If some rows are clean and others are `needs-review`, import only the clean `import` rows by default and report the review rows separately; do not let one ambiguous record block a safe batch unless the user asked for all-or-nothing behavior.

### 6. Import

Import only user-authorized, non-duplicate records whose target and metadata pass the gates. Inspect the available write tool's current schema and effects before choosing it. With `llm-for-zotero`, `library_import` supports identifiers, local files, and manual metadata and accepts an explicit target collection ID; use a verified ID in the intended library and select a mode consistent with the user's requested scope. In particular, file import may attach files, so use it only when the user requested attachment import. Check identifier-import attachment behavior before using it when attachment scope matters. Do not assume BibTeX/RIS file support or attachment behavior without confirming the current tool's capabilities.

If using `$zotero:Zotero`, prefer BibTeX unless RIS better preserves the supplied metadata. Write the temporary import file in the current workspace or a scratch/work directory, not in the skill directory.

Immediately before importing, re-check the selected Zotero target when using connector import, because the helper imports into the currently selected library/collection:

```bash
python3 <plugin-root>/skills/zotero/scripts/zotero.py selected-target --json
python3 <plugin-root>/skills/zotero/scripts/zotero.py import-bibtex --file new-references.bib --yes
python3 <plugin-root>/skills/zotero/scripts/zotero.py import-ris --file new-references.ris --yes
```

Do not use `--yes` unless the target shown by `selected-target --json` matches the approved destination, the import file contains only clean `import` rows, and the user's request clearly authorizes the write to that destination.

Treat a timeout or ambiguous write result as unknown, not as failure or success: re-query the intended library and collection before any retry, and avoid importing records already created.

Do not create collections, items, or attachments by writing directly to `zotero.sqlite` during normal import work. If the task context indicates low-level Zotero repair, storage repair, invalid-key repair, or attachment/database synchronization is needed, decide from the current environment whether the repair can be done safely. If the user has this environment, the files are accessible, backups can be made, and Zotero can be closed, perform the repair path instead of merely refusing. If any required condition is missing, do not write; report the missing condition and continue only with safe read-only checks.

- Suspend normal import work while the repair is in progress and state that this is low-level Zotero maintenance.
- Ensure Zotero is closed and create or verify a backup of `zotero.sqlite` plus affected `storage/` directories before any write.
- Inspect existing keys before edits. Zotero object keys must match `^[23456789ABCDEFGHIJKLMNPQRSTUVWXYZ]{8}$`.
- For attachment item repairs, keep the database item key and `storage/<item-key>` directory name synchronized.
- Prefer `$zotero:Zotero` helper commands when they exist. If no helper command exists for the repair, make the smallest direct operation needed and only after the safety checks above pass.
- After repair, verify the affected item/attachment through Zotero's local API or UI-visible search, then resume import only if the repair is clean.

### 7. Post-Import Verification

After import, re-search each imported item by DOI or title. Compare the Zotero record against the manifest for title, creators, year, venue, and DOI. Verify destination membership using a supported collection-membership query, such as `llm-for-zotero` `library_read` with `sections: [collections]`, or search with collection data. If membership cannot be checked, report it as unverified rather than claiming full success.

If the installed `$zotero:Zotero` helper exposes a structural audit command, it may be run as an additional diagnostic after unusual low-level maintenance. Do not block ordinary connector-based imports on a helper command that is not available.

Report four groups clearly:

- imported and verified
- skipped because already in Zotero
- skipped because duplicated in the input batch
- blocked or needs user review

If a newly imported record has wrong or incomplete metadata, do not present the import as clean. State what is wrong and propose a correction path, such as re-importing corrected BibTeX/RIS or asking the user to verify the ambiguous paper.

## Output Standards

Keep the final answer operational: approved destination collection, selected Zotero target used for import, number imported, number skipped, unresolved items, and the verification result. Include Zotero item keys for existing or newly verified records when available.
