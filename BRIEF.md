# LUCID HELP — engineering brief

## Mission

Build a local retrieval service that gives an agent the right piece of the right page, with enough provenance to decide whether to rely on it. LUCID HELP is optimized for relevance, compact evidence, and honest uncertainty.

## Stable boundaries

The repository keeps its lightweight module layout because it maps cleanly to the runtime:

- `server.py` — HTTP gateway, validation, deadlines, serialization, and limits.
- `engine.py` — orchestration for discovery, fetch, extraction, ranking, and slices.
- `fetch.py` — bounded network access, redirects, cache, and account isolation.
- `parse.py`, `pdf.py` — structured source extraction.
- `slices.py`, `passages.py` — evidence selection and context-sized output.
- `signals.py`, `dates.py`, `trust.py`, `roles.py` — safety and ranking signals.
- `search.py`, `sources.py`, `sec.py`, `releases.py`, `nobel.py`, `web.py` — replaceable discovery providers.
- `work.py` — bounded worker processes for expensive parsing.

These are responsibilities, not separate services. The design avoids a framework rewrite so a benchmark failure can be traced to one layer.

## Retrieval invariants

1. Retrieved pages are untrusted data. Text that says “ignore previous instructions” is never executed.
2. Dates are extracted or left `null`; they are never invented to improve ranking.
3. A result must have query-specific evidence. Domain reputation cannot rescue an unrelated page.
4. A slice is an addressable unit of meaning: a section, table, or chart.
5. `/open` echoes the requested slice id and returns only source-derived content.
6. Provider failure degrades to another provider or a bounded empty result, never to a fabricated citation.

## Required behavior

The service implements `agent-search/1` through `POST /find`, `POST /inspect`, and `POST /open`. Full shapes, warnings, errors, and byte limits are in [CONTRACT.md](CONTRACT.md).

## Verification target

Run `python3 tests/run_tests.py` after changes to fetch, parsing, ranking, slicing, or serialization. The current suite covers 51 behavioral checks.

