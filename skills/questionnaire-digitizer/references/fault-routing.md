# Fault routing reference

Use the CLI error code and preserve its artifacts. Do not repair state by editing SQLite, JSON manifests, approvals, or lock files directly.

| Condition | Action |
|---|---|
| Source changed between snapshots or after preflight | Stop; wait for transfer/sync to finish; recreate both snapshots. |
| Corrupt, truncated, wrong-orientation, missing, duplicate, or wrong-page image | Hold the whole affected form; request a replacement or a human-corrected mapping. Do not infer from filenames. |
| 401/402/403/429, unpurchased model, arrears, quota | Stop immediately; report ledger and remaining work. Account recovery is not new budget approval. |
| Network/5xx wave | Preserve successes and stop. Resume only with a fresh explicit per-run budget; do not overwrite success records. |
| Invalid JSON or response shape/type drift | Keep the failed request audit; do not guess, partially store, or switch models. |
| Process interruption | Run `status`, `doctor`, and estimate; resume from recorded successful request IDs. |
| Active lock or review server | Do not start a second writer. Stop/wait for the owner. |
| Suspected stale lock | Run `lock inspect`; verify owner PID, local review port, and database handles are absent. Dry-run quarantine, then obtain user authority before `lock quarantine --apply`. Never delete it. |
| Database changed after verify | Treat verification as invalid; re-verify. Never force commit. |
| Review edit after final decision | Re-run QC and have the user save the decision again. |
| Very tall/wide spreadsheet preview failure | Keep full workbook data; reduce only QA preview rows/columns and rerun verification. |
| Key missing | Use `credentials status`; if needed let the user enter it interactively with `credentials set --apply`. Never accept a key in chat or a file. |

When recovery remains unsafe, stop at the earliest intact state and report the exact blocking evidence plus the smallest human action required.
