---
repository: "CAOShurong/coldshelf"
github_id: 1328648798
url: "https://github.com/CAOShurong/coldshelf"
description: "Private offline drive catalog: search unplugged disks, snapshots, hashes, and QR labels."
starred_at: "2026-12-18T18:27:51Z"
language: "Go"
topics: ["cross-platform", "datahoarder", "external-drive", "file-catalog", "file-search", "golang", "linux", "macos", "offline", "offline-first", "privacy", "qr-code", "sqlite", "storage-management", "windows"]
homepage: "https://github.com/CAOShurong/coldshelf/releases/latest"
license: "MIT"
archived: false
---

# CAOShurong/coldshelf

Private offline drive catalog: search unplugged disks, snapshots, hashes, and QR labels.

**GitHub:** https://github.com/CAOShurong/coldshelf

## README excerpt

> # ColdShelf
> ### Know which unplugged drive holds your file.
> **A private, cross-platform catalog for external drives that spend most of their life on a shelf.**
> You have twelve external disks, three plastic cases, and one question: *where did I put that file?* ColdShelf reads a mounted drive once and keeps a compact catalog of names, paths, sizes, timestamps, and optional fingerprints. Unplug the drive; search still works.
> ColdShelf is one executable with an embedded local web interface. There is no server to assemble, no account, no Electron runtime, and no cloud copy of your catalog.
> ## What it does
> - **Search every unplugged drive at once.** SQLite FTS5 indexes file names and complete paths.
> - **Browse the original folder trees offline.** The catalog preserves paths, sizes, types, and modification times—not file contents.
> - **Remember every rescan.** Compare the latest two snapshots to see additions, removals, and changes.
> - **Prove exact duplicates.** Optional full SHA-256 scanning finds byte-for-byte copies across different drives. Quick fingerprints are never presented as proof.
> - **Connect the database to the hardware.** Each drive gets a stable catalog ID and a printable, scannable QR label with its physical location.
> - **Import an existing Everything index.** Windows users can ingest an [Everything File List (EFU)](docs/EFU_IMPORT.md) instead of rescanning.
> - **Merge catalogs from another computer.** Import every complete snapshot while preserving stable drive IDs, with a [dry-run and explicit conflict policy](docs/CATALOG_IMPORT.md).
> - **Leave whenever you want.** Export the latest catalog as readable JSON or CSV.
> ## Quick start
> Download the archive for your platform from [Releases](https://github.com/CAOShurong/coldshelf/releases/latest), verify it with the [installation guide](docs/INSTALL.md), extract it, then run:
> # Windows
> coldshelf.exe scan "D:\" --name "Archive 01" --location "Blue case · shelf B"
> coldshelf.exe serve --open
> # macOS / Linux
> ./coldshelf scan /Volumes/Archive-01 --name "Archive 01" --location "Blue case · shelf B"
> ./coldshelf serve --open
> `--open` opens `http://127.0.0.1:4877` in your default browser. Omit it for
> background, service, or automated use: explicit `coldshelf serve` never launches
> a browser. Running `coldshelf` with no subcommand remains the convenient
> interactive shortcut and opens the interface. The server refuses non-loopback
> addresses, so another device cannot read your catalog by accident.
> You can also start f

## Personal notes

<!-- Optional. Manual notes are never overwritten by sync. -->


<!-- github-radar:enrichment:start -->

## AI-generated catalog summary

ColdShelf is a Go application that catalogs external drives' file names, paths, sizes, and timestamps in a local SQLite database so they stay searchable while unplugged. It ships as a single executable with an embedded local web interface, snapshot comparison, optional SHA-256 duplicate detection, and printable QR labels.

### Classification

```json
{
  "enrichment": {
    "version": 1,
    "model": "claude-haiku-5.5",
    "source_sha256": "24d22cf89cac514971a0f9acdb985088c605f3b384f51535a66f360edb27609a"
  },
  "primary_domain": "productivity",
  "secondary_domains": [
    "databases"
  ],
  "repository_type": "application",
  "capabilities": [
    "indexing",
    "search-retrieval",
    "data-ingestion",
    "storage"
  ],
  "technologies": [
    "Go",
    "SQLite",
    "SQLite FTS5",
    "SHA-256",
    "QR codes",
    "JSON",
    "CSV",
    "Everything File List (EFU)"
  ],
  "summary": "ColdShelf is a Go application that catalogs external drives' file names, paths, sizes, and timestamps in a local SQLite database so they stay searchable while unplugged. It ships as a single executable with an embedded local web interface, snapshot comparison, optional SHA-256 duplicate detection, and printable QR labels.",
  "use_cases": [
    "Locating files across unplugged external drives",
    "Comparing drive snapshots to see added, removed, or changed files",
    "Finding exact duplicate files across different drives"
  ],
  "limitations": [
    "Catalogs file metadata only, not file contents",
    "Full SHA-256 duplicate detection is optional; quick fingerprints are not proof of identity",
    "Web interface accepts only loopback addresses"
  ],
  "suggested_terms": [
    "offline drive catalog",
    "external drive file search",
    "SQLite file index",
    "duplicate file finder",
    "datahoarder tools"
  ],
  "confidence": "high"
}
```

<!-- github-radar:enrichment:end -->
