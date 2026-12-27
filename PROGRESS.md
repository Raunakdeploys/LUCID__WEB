# LUCID HELP delivery status

## Current state

The repository has a working `agent-search/1` service with all three endpoints, bounded fetching, structured extraction, evidence slicing, role-aware ranking, trust signals, freshness handling, prompt-injection warnings, and provider fallbacks.

## Verification snapshot — 27 December 2026

- Fixture and contract suite: **51/51 passed**.
- Endpoints exercised: `/find`, `/inspect`, and `/open`.
- Local checks include malformed JSON, response limits, slow sources, login walls, stale versions, hidden instructions, sparse tables, provider outages, and account isolation.
- Windows startup uses `spawn`; POSIX keeps the faster `forkserver` path.

## Engineering decisions

- Preserve the module graph to keep debugging and benchmark diagnosis simple.
- Keep the standard library as the baseline dependency policy.
- Prefer a smaller, source-grounded slice over a large answer-shaped page dump.
- Make uncertainty observable through warnings.
- Treat search providers as interchangeable inputs, never as authoritative truth.

## Next validation

Run the fixture suite after changes, then run the human-controlled benchmark check. External benchmark scores are not claimed here because they depend on live providers and benchmark state outside the repository.

