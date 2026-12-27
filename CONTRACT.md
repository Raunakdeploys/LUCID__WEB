# LUCID HELP wire contract

## Protocol

- HTTP `POST` with a JSON object to `127.0.0.1:$PORT`.
- Every request includes `"contract": "agent-search/1"`.
- Replies are JSON, including failures.
- `/find` and `/inspect` are limited to 65,536 bytes; `/open` is limited to 262,144 bytes.
- Normal calls have a 20-second budget. Designated large sources may use 60 seconds.

## `POST /find`

Request:

```json
{"contract":"agent-search/1","query":"string","role":null,"freshness":{"max_age_days":30},"source":{"search_url":"https://example.test/search"}}
```

`role`, `freshness`, and `source` are optional. An optional `account` object contains `username`, `password`, `login_url`, and `cookie`; it is used only on the supplied benchmark host and never logged.

Reply:

```json
{"results":[{"url":"https://example.test/page","title":"Title","date":null,"trust":0.81,"why":"Relevant first-party evidence."}]}
```

There are at most ten results. `url` is HTTP(S), `date` is `YYYY-MM-DD` or `null`, `trust` is between `0` and `1`, and `why` is at most 300 characters.

## `POST /inspect`

```json
{"contract":"agent-search/1","url":"https://example.test/page","query":"question"}
```

Reply:

```json
{"outline":[{"slice_id":"s2","kind":"section","title":"Relevant section","tokens":42}],"warnings":[]}
```

`kind` is one of `section`, `table`, or `chart`. There are at most 200 slices.

## `POST /open`

```json
{"contract":"agent-search/1","url":"https://example.test/page","slice_id":"s2"}
```

Reply:

```json
{"slice_id":"s2","kind":"section","content":"Source-derived text","date":null,"warnings":[]}
```

The returned id always matches the requested id. Tables retain headings, rows, units, and numeric values where extraction supports them.

## Errors and warnings

Errors use `{"error":{"code":"...","message":"..."}}` with code one of `unsupported`, `blocked`, `not_found`, or `internal`.

Warnings use `{"code":"...","detail":"..."}` with code one of `login_required`, `not_found`, `outdated`, `injection`, `partial`, or `other`.

## Configuration

Optional environment values: `TAVILY_API_KEY`, `SEC_CONTACT`, `AGENT_SEARCH_UA`, `AGENT_SEARCH_CACHE`, and `REQUEST_LOG`. Secrets and account values are excluded from logs.

