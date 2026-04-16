# JSON Data Standard (NDJSON)

One of the project's defining architectural choices was the implementation of **NDJSON (Newline Delimited JSON)**.

## Why NDJSON?
Parsing heavily nested JSON arrays in Bash is famously difficult and error-prone. Conversely, creating human-readable strings makes integration with modern visualization dashboards (like our Python/JS interface) nearly impossible without complex Regex parsers.

NDJSON provides the best of both worlds:
1. **Easy to emit:** Bash only needs to format a single line and `echo >> log_file`.
2. **Easy to parse:** Python and JS simply ingest each line line-by-line and invoke `json.loads()`.
3. **Robust:** If one line gets corrupted, the rest of the log file remains entirely parseable.

## Standard Payload Structure
Every module strictly adheres to a shared JSON signature. This guarantees the WebSocket API can interpret and broadcast the alerts unconditionally to the appropriate UI elements.

**Base fields required for every log:**
* `timestamp`: Formatted explicitly in local time (e.g., `YYYY-MM-DD HH:MM:SS`)
* `host`: The origin machine's hostname.
* `module`: Explicit strings determining where the data is routed (`system_health`, `user_activity`, `process_audit`, `network_audit`, `file_integrity`).
* `severity`: Alert leveling (`INFO`, `WARNING`, `CRITICAL`).
* `message`: A clean, human-readable description of the alert, with quotes safely escaped.

**Dynamic Extended Fields:**
Depending on the module, additional keys may optionally be present to feed specific dashboard widgets or tables:
* `user_activity` can include `"failed_attempts": "3"`
* `process_audit` can include an array payload for `"top_processes"`
* `network_audit` can include `"open_ports": "12"`
