# Zotero Import Literature

[中文](README.md) | English

Codex skill for importing academic literature into Zotero with metadata checks, deduplication, destination collection verification, and post-import validation.

Project website: [Leestars21/zotero-import-literature](https://github.com/Leestars21/zotero-import-literature)

This repository contains the skill package in `zotero-import-literature/`.

## Features

- Separates user input into titles, DOIs, URLs, BibTeX/RIS snippets, and PDF paths.
- Validates bibliographic metadata before importing, with DOI-first lookup when possible.
- Deduplicates both within the current batch and against the existing Zotero library.
- Requires an explicit destination collection or a clearly approved current Zotero selection before writing.
- Imports checked records through a capable Zotero MCP or Zotero Connector.
- Re-searches imported items and reports imported, skipped, duplicate, and review-needed records separately.
- Treats PDFs as metadata sources by default; attaching PDF files is a separate action.

## Required Dependency

This skill requires a usable Zotero integration. It can use a Zotero MCP with the required operations (such as llm-for-zotero), or `$zotero:Zotero` and Zotero Connector. Import formats, destination handling, and attachment behavior differ by integration and must be checked before use.

If no import tool is available, Codex can still prepare the records and report the missing capability; a read-only connection cannot import them.

## Installation

### Option 1: Ask Codex to install it

You can ask Codex:

```text
Install the zotero-import-literature skill from https://github.com/Leestars21/zotero-import-literature into my Codex skills directory and validate it.
```

Codex will usually:

1. Open or clone [Leestars21/zotero-import-literature](https://github.com/Leestars21/zotero-import-literature).
2. Copy the repository's `zotero-import-literature/` folder into the Codex skills directory.
3. Validate that the skill is usable.
4. Tell the user to start a new Codex chat or refresh the session if the skill does not appear immediately.

### Option 2: Install manually

Open [Leestars21/zotero-import-literature](https://github.com/Leestars21/zotero-import-literature), download or clone the repository, then copy the repository's `zotero-import-literature/` folder into your Codex skills directory.

Windows PowerShell example:

```powershell
Copy-Item -Recurse .\zotero-import-literature "$env:USERPROFILE\.codex\skills\zotero-import-literature"
```

Optional: if you already have Codex's `skill-creator` tooling installed, you can run an advanced validation check with:

```powershell
conda run -n envpymc5 python "$env:USERPROFILE\.codex\skills\.system\skill-creator\scripts\quick_validate.py" "$env:USERPROFILE\.codex\skills\zotero-import-literature"
```

Expected output:

```text
Skill is valid!
```

Start a new Codex chat after installation if the skill does not appear immediately.

## Usage Examples

```text
Use $zotero-import-literature to import these DOIs into my "Graph ML" Zotero collection:
10.1145/nnnnnnn.nnnnnnn
10.1109/example.2024.123456
```

```text
Use $zotero-import-literature to import these paper titles into the currently selected Zotero collection. Deduplicate first and show anything that needs review.
```

```text
Use $zotero-import-literature to extract metadata from these PDFs and import only clean records into my "Survey Papers" Zotero collection. Do not attach PDFs unless I explicitly approve it.
```

More examples:

- `examples/sample-requests.md`
- `examples/sample-requests.en.md`
- `examples/import-manifest.example.tsv`

## Important Zotero Behavior

Zotero Connector imports into the currently selected Zotero library or collection. Before importing, make sure Zotero is currently selecting the collection you want to use.

If you name a collection in your prompt, Codex will check whether the current Zotero selection matches it. Avoid importing to the library root unless you explicitly want that.

Ordinary literature imports do not require low-level database checks. Low-level maintenance is only relevant when you ask Codex to repair Zotero storage, attachments, or database synchronization issues.

PDF files are treated as metadata sources by default. The skill should use available local tooling such as `pypdf`, `pymupdf`, `pdfinfo`, or Zotero indexed full text to extract embedded XMP, first-page text, visible DOI strings, and visible titles. Do not infer bibliographic metadata from filenames alone.

## Feedback

If you run into problems during installation, importing, deduplication, PDF metadata extraction, Zotero collection selection, or `$zotero:Zotero` dependency setup, please send feedback to the author or open an issue/PR.

Useful feedback includes:

- operating system and Codex surface;
- whether Zotero Desktop is open;
- whether `$zotero:Zotero` is installed;
- input type that triggered the issue, such as DOI, title, BibTeX/RIS, or PDF;
- error messages or Codex failure reports.

Do not include private Zotero libraries, Zotero databases, API keys, complete PDFs, or other sensitive data in public issues.

## License

MIT License. See `LICENSE`.
