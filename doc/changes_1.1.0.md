# OpenFastTrace AI Skills 1.1.0, released 2026-11-30

Code name: One Place For Open Issues

## Summary

The [OpenFastTrace Reverse Specs](../skills/openfasttrace-reverse-specs/SKILL.md) skill now records
every unresolved issue in a single `OPEN_ISSUES.md` file at the project root instead of adding
`Open Issues` sections to the generated requirements and design documents.

The workflow keeps that file small: it records only issues that block or materially weaken a
traceable draft, merges duplicates, prefers a recommended default over filing an issue, and omits
the file entirely when nothing is unresolved.

See [issue #8](https://github.com/itsallcode/openfasttrace-ai-skills/issues/8).

## Features

* Central `OPEN_ISSUES.md` for reverse-engineered specifications ([#8](https://github.com/itsallcode/openfasttrace-ai-skills/issues/8))
* Numbered open issue entries that name the affected specification items and files
* Removed `Open Issues` sections from the system requirements template and all arc42 design chapter templates
