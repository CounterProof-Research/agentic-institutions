# Sources and artifact checks

This directory records the public sources inspected on **1 December 2026** when preparing the initial repository. The [manifest](manifest.json) gives their URLs, retrieval date, byte counts and SHA-256 digests.

## Preserved excerpt

- [Readable Markdown](agentic-institutions-v0.4-section-7.md): section 7 of the founding paper, draft v0.4, 4 November 2026, converted from HTML with attribution and an extraction note.
- [HTML fragment](agentic-institutions-v0.4-section-7.html): the selected section serialized from the retrieved page. It preserves the section's text and structure; it is not the full original response or an independent paper edition.
- [SHA256SUMS](SHA256SUMS): digests of these two local files, with paths relative to the repository root.

The source is [Agentic Institutions](https://research.counterproof.io/paper/agentic-institutions/), by Luuk Joseph Soons. Its complete argument and references remain at that URL. The manifest's full-page digest identifies the response inspected at retrieval; a later page may legitimately differ. This repository preserves the bounded excerpt used by the outline, not complete snapshots of all the linked pages.

The other inspected pages are the [Introduction](https://agenticinstitutions.com/introduction/), [v0.4 editorial review note](https://research.counterproof.io/paper/v0.4-review-note-2026-11-04.md) and [copyright notice](https://agenticinstitutions.com/copyright/). Their hashes identify the retrieved versions; their current URLs remain useful reading links.

## Checking the excerpt files

From the repository root on a system with `sha256sum`:

```sh
sha256sum --check sources/SHA256SUMS
```

In PowerShell:

```powershell
Get-Content sources/SHA256SUMS | ForEach-Object {
    $expected, $relativePath = $_ -split '  ', 2
    $actual = (Get-FileHash -LiteralPath $relativePath -Algorithm SHA256).Hash.ToLowerInvariant()
    if ($actual -ne $expected) { throw "Hash mismatch: $relativePath" }
    "OK: $relativePath"
}
```

These checks compare the local files with the recorded digests. A matching digest does not establish that the source's claims are true, that a proposed experiment has run, or that its method is effective. The manifest is held with the files and has no independent timestamp or external anchor in this initial release. Inspect the Git commit used when comparing copies.

The excerpt's original text is covered by the author's [CC BY 4.0 notice](../LICENSE.md). Preserve its attribution and identify changes if adapting it. Add new versioned captures rather than replacing these files when the source is revised.
