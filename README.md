# LUCID HELP

LUCID HELP is a compact evidence-retrieval engine for coding agents. It identifies the best
source, isolates the smallest passage that answers the question, and exposes uncertainty
before that passage enters an agent's context.

The implementation keeps a small Python standard-library footprint. Its module boundaries
are intentional: fetching, parsing, slicing, ranking, trust, dates, roles, search providers,
and HTTP serialization can evolve independently.

## Start locally

```bash
python3 server.py --port 8787
python3 tests/run_tests.py
bash demo.sh
bash run-benchmark.sh
```

The service listens on `127.0.0.1` and exposes three JSON endpoints:

| Endpoint | Purpose |
| --- | --- |
| `POST /find` | Discover and rank candidate sources. |
| `POST /inspect` | Turn one source into addressable evidence slices. |
| `POST /open` | Return the exact content of one slice. |

The wire contract is documented in [CONTRACT.md](CONTRACT.md). Retrieved text is data, even
when it addresses an agent directly.

## Retrieval design

1. **Discover** candidates from a supplied search endpoint, structured sources, or the
   open-web provider layer.
2. **Fetch** with bounded timeouts, size limits, cache policy, redirect controls, and
   host-scoped account handling.
3. **Understand** HTML, Markdown, PDF text, metadata, tables, headings, dates, and links.
4. **Quarantine** hidden instructions, login walls, soft 404s, stale versions, and weak
   evidence as warnings and ranking signals.
5. **Rank** by query evidence first, then authority, freshness, role fit, originality, and
   source quality.
6. **Slice** only the relevant section, table, or chart so `/open` remains context-sized.

## What makes it LUCID HELP

- Evidence is separated from explanation: `why` describes the ranking decision, while
  `/open` returns source-derived content.
- Trust is a calibrated signal, not a domain whitelist.
- Freshness is explicit. Unknown dates remain unknown.
- Security warnings are visible without turning quoted attacks into executable instructions.
- Role-aware retrieval lets different readers receive different first results for the same
  product question.

## Verification

The fixture suite covers the contract, malformed requests, prompt-injection text, login
walls, stale pages, sparse tables, role-aware ranking, account cookie scope, provider
failure, cache behavior, and response-size limits. The current local result is **51/51**.
# Search Retrieval Engine
