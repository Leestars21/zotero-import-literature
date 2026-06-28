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
- Imports clean records through Zotero Connector as BibTeX or RIS.
- Re-searches imported items and reports imported, skipped, duplicate, and review-needed records separately.
- Treats PDFs as metadata sources by default; attaching PDF files is a separate action.

## Required Dependency

This skill depends on `$zotero:Zotero`, the lower-level Zotero Desktop skill that provides helper commands for:

- checking Zotero local API and Connector readiness;
- listing collections and the currently selected Zotero target;
- searching existing Zotero records;
- importing BibTeX/RIS through Zotero Connector.

If `$zotero:Zotero` is not installed or cannot be loaded, Codex should first check whether it can safely install or configure the dependency in the current user's Codex environment. If the action is a new global configuration change, Codex should ask for permission. If the dependency cannot be provided, Zotero writes must not proceed.

## Installation

### Option 1: Ask Codex to install it

You can ask Codex:

```text
Install the zotero-import-literature skill from https://github.com/Leestars21/zotero-import-literature into my Codex skills directory and validate it.
```

Codex should:

1. Open or clone [Leestars21/zotero-import-literature](https://github.com/Leestars21/zotero-import-literature).
2. Copy the repository's `zotero-import-literature/` folder into the Codex skills directory.
3. Run `skill-creator`'s `quick_validate.py` on the installed skill.
4. Tell the user to start a new Codex chat or refresh the session if the skill does not appear immediately.

### Option 2: Install manually

Open [Leestars21/zotero-import-literature](https://github.com/Leestars21/zotero-import-literature), download or clone the repository, then copy the repository's `zotero-import-literature/` folder into your Codex skills directory.

Windows PowerShell example:

```powershell
Copy-Item -Recurse .\zotero-import-literature "$env:USERPROFILE\.codex\skills\zotero-import-literature"
```

Then validate it:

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

Zotero Connector imports into the currently selected Zotero library or collection. It does not import into a collection by passing a collection name on the command line.

Before any connector import, Codex should run the selected-target check provided by `$zotero:Zotero` and verify that the selected Zotero target matches the approved destination. Do not import to the library root unless the user explicitly chose the root library.

`key-audit` is not a hard gate for ordinary connector-based imports. Run structural audits only when the installed helper exposes such a command and the task involves low-level Zotero maintenance or repair.

PDF files are treated as metadata sources by default. The skill should use available local tooling such as `pypdf`, `pymupdf`, `pdfinfo`, or Zotero indexed full text to extract embedded XMP, first-page text, visible DOI strings, and visible titles. Do not infer bibliographic metadata from filenames alone.

## Feedback

If you run into problems during installation, importing, deduplication, PDF metadata extraction, Zotero collection selection, or `$zotero:Zotero` dependency setup, please send feedback to the author or open an issue/PR.

Useful feedback includes:

- operating system and Codex surface;
- whether Zotero Desktop is open;
- whether `$zotero:Zotero` is installed;
- input type that triggered the issue, such as DOI, title, BibTeX/RIS, or PDF;
- error messages or Codex blocker reports.

Do not include private Zotero libraries, Zotero databases, API keys, complete PDFs, or other sensitive data in public issues.

## License

MIT License. See `LICENSE`.
