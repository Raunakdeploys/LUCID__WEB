# LUCID__WEB demo recording

This is a short, reproducible screen-recording flow for the live `agent-search/1`
pipeline. Keep the terminal visible so the `/find -> /inspect -> /open` handoff is
clear.

## 1. Start the server

In PowerShell:

```powershell
& .venv\Scripts\python.exe server.py --port 8787
```

Leave that terminal running.

## 2. Run the proof demo

In a second terminal:

```powershell
& 'C:\Program Files\Git\bin\bash.exe' -lc "bash demo.sh"
```

This shows six before/after scenes: prompt-injection removal, court-opinion
selection, locked-page recovery, date-aware rules, spam resistance, and
role-aware results. It uses the checked-in stand-in pages, so the recording is
repeatable and needs no API key.

## 3. Show the live pipeline

The following PowerShell sequence demonstrates the real HTTP contract against
`127.0.0.1:8787`:

```powershell
$q = 'Python 3.13 release date'
$findBody = @{ contract='agent-search/1'; query=$q; role=$null; freshness=$null } | ConvertTo-Json
$find = Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8787/find -ContentType 'application/json' -Body $findBody
$url = $find.results[0].url

$inspectBody = @{ contract='agent-search/1'; url=$url; query=$q } | ConvertTo-Json
$inspect = Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8787/inspect -ContentType 'application/json' -Body $inspectBody
$slice = $inspect.outline[0].slice_id

$openBody = @{ contract='agent-search/1'; url=$url; slice_id=$slice } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8787/open -ContentType 'application/json' -Body $openBody | ConvertTo-Json -Depth 5
```

The recording should highlight that `/inspect` returns a **41-token** relevant
slice and `/open` returns the exact supporting passage, instead of passing the
whole page into the agent context.

## Verification

```powershell
& .venv\Scripts\python.exe tests\run_tests.py
```

Expected result: `51/51 passed`.
