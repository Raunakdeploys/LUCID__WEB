# LUCID HELP engineering notes

## What was verified

The local harness starts a fixture site and the service, sends concurrent requests, checks JSON shape and response-size limits, and opens returned slices. The latest run completed **51/51 checks**.

## Behavior covered by fixtures

| Area | Observable guarantee |
| --- | --- |
| Contract | Invalid JSON, missing fields, unsupported methods, error envelopes, and byte caps. |
| Safety | Hidden instruction text is removed and reported; quoted attacks remain factual text. |
| Access | Login walls and soft 404s are warned about; supplied cookies stay host-scoped. |
| Freshness | Dates, versions, amendments, and suspensions influence selection without invented dates. |
| Evidence | Relevant rows and deciding sentences outrank keyword-heavy neighboring text. |
| Sparse pages | Tables, lists, Markdown, PDF text, and script-backed visible content are handled. |
| Ranking | First-hand measurements, source authority, duplicates, role fit, and query evidence are combined. |
| Resilience | Search engines can refuse, fail, or return decoys without collapsing the query. |
| Runtime | Large parsing work is isolated; Windows uses `spawn`, POSIX uses `forkserver`. |

## Known limits

- JavaScript rendering is selective and bounded; pages requiring a full browser runtime may produce a `partial` warning.
- Live provider availability and rate limits are external conditions. Empty fallback results are preferable to fabricated sources.
- The local fixture score is a regression signal, not an external benchmark claim.
- Semantic similarity is intentionally lightweight and evidence-led.

## Operating rule

When a new failure appears, add a fixture that reproduces the source shape, identify the producer of the wrong ranking or extraction decision, patch that layer, and rerun the full suite. Do not encode the answer to an individual benchmark prompt.

