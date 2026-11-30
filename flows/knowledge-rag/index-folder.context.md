# Index Folder

Walks a directory under the filesystem connector's sandbox root, reads each matching
file, and indexes it into the semantic vector store — a RAG ingest for local
files (a docs folder, a notes tree, a folder of reports) with no external system
involved at all. Re-running replaces a file's chunks in place rather than
duplicating them.

**Connectors:** filesystem, knowledge
**Capabilities:** vector-index, rag, filesystem-sandbox, format-conversion
**Domain:** knowledge, ai

## Supported formats

| extension | how it reaches the index | chunking |
| --- | --- | --- |
| `.md`, `.markdown` | read directly by the filesystem connector | heading-aware |
| `.txt` | read directly | character window |
| `.htm`, `.html` | read directly, normalised to markdown by `knowledge.index` | heading-aware |
| `.docx` | `convert: from: word to: markdown` | heading-aware |
| `.pdf` | `convert: from: pdf to: text` | character window |
| `.xlsx` | `convert: from: excel to: markdown` | heading-aware |

The default `Pattern` admits exactly those extensions, case-insensitively (the
`(?i)` inline modifier). An explicit `Pattern` replaces that default entirely and
is the caller's own policy — including whether it is case-insensitive.

**The converter packs must be installed** for `.docx`, `.pdf` and `.xlsx`: packs
are install-on-demand, and without one the `convert:` step fails with an error
naming the missing pack rather than indexing the raw bytes. `.pdf` extraction is
text-layer only — a scanned or image-only PDF fails with a typed validation
error instead of indexing an empty document.

## What an Excel workbook indexes as

Every worksheet is walked in workbook order, **hidden sheets included**; each
sheet's first used row is read as its header row. Each data row becomes a record,
and each field within it a heading section, so a retrieved cell carries a
`Sheet > Row > Column` breadcrumb naming the worksheet, the physical row number
and the column's letter plus header:

```markdown
# Sheet: Inventory

## Row 2

### A: Product
Replacement battery

### B: Quantity
12
```

That shape is deliberate: a sheet-sized markdown table would put its headers only
at the start, so the chunker's character-window fallback would separate later
values from the labels they belong to. A blank cell inside a populated row keeps
its heading; an entirely empty row is skipped, as is an empty or header-only
worksheet. The whole workbook is **one source** (`SourceId` is the file path), so
re-indexing a changed workbook replaces its chunks rather than accumulating a
separate source per worksheet. A workbook whose every sheet is empty or
header-only fails the step with a typed validation error rather than indexing a
document with nothing to find.

## Limits

`knowledge.index` refuses content past its own per-document character ceiling
rather than truncating it, so a very large document — a long workbook especially
— must be split before indexing. The Excel converter independently refuses a
workbook whose used ranges span more cells than its budget, and refuses rather
than truncates if the rendered document would exceed its output byte budget.
Either way the step fails with a typed error; neither limit silently shortens a
document.

## Deployment note

A deployment picks up the `.xlsx` route from two places, and **both** must be
current: the Excel converter pack (which supplies `excel → markdown`) and this
flow definition. A stored flow entity is not assumed to update merely because an
embedded seed changed — upgrading an already-stored `index-folder` definition is
an operator action.

**What to look for when you run it:** `output.indexed` reports the number of files
embedded; `knowledge.retrieve` against the same collection then surfaces their
content, and each hit names the file it came from plus its heading breadcrumb.

See [`index-folder.flow.yaml`](./index-folder.flow.yaml) for the full definition.
