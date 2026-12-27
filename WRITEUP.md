# LUCID HELP: evidence before context

LUCID HELP is a local search-and-extraction engine designed around a practical agent constraint: context is expensive, and a plausible page is not the same thing as evidence.

## The three-step interface

- `/find` discovers sources and explains why each one was ranked.
- `/inspect` converts a source into small, stable slices.
- `/open` returns only the selected slice, preserving the structure that makes the fact meaningful.

## Technical character

The service is modular without being distributed. Fetching, parsing, source signals, dates, trust, roles, ranking, slicing, and HTTP handling have separate files and clear data hand-offs. This keeps the engine inspectable and lets a failure be corrected at its source.

## Six difficult cases

1. **Ranking:** query evidence is scored before prestige; duplicate and affiliate pages are demoted.
2. **Dynamic pages:** static extraction is attempted first, with bounded fallback behavior.
3. **Freshness:** publication and modification dates are distinguished from dates discussed in text.
4. **Prompt injection:** instructions embedded in pages are treated as untrusted text.
5. **Sparse structure:** tables, lists, metadata, PDFs, release notes, and registries retain context.
6. **Multi-hop questions:** entity links and intermediate evidence are preserved for synthesis.

## Evidence

The local suite currently passes **51/51** checks. That measures repository fixtures and contract behavior, not an external benchmark score.

## Why this design

LUCID HELP favors transparent heuristics over an opaque dependency stack. An agent can see the source, slice, date, trust score, and warning state, then decide whether more retrieval is needed.

