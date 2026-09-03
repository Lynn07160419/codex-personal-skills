# Workflow reference

Use this state machine exactly:

`template_draft -> template_approved -> intake_verified -> privacy_approved -> pilot_approved -> recognized -> human_review -> qc_complete -> human_decisions_complete -> export_verified`

## Safe command sequence

All commands need `--project <absolute-new-project-path> --json`. Global flags may appear anywhere.

1. `init --name <name>` dry run, then `--apply` for a requested new project.
2. `template scaffold <id> --title <title> --apply`; fill YAML; `template validate`.
3. Stop for template approval; then `template approve <id> --reviewer <name> --apply`.
4. Build a user-verified page mapping. Create `batch snapshot <batch> --label a ... --apply`, wait for source stability, then label `b`.
5. Run dry `batch preflight`; when passed, persist it with `--apply`.
6. `batch prepare ... --apply` makes normalized/cloud-safe copies and previews.
7. Stop for privacy approval; then use `--approve-privacy --reviewer <name> --apply`.
8. Dry-run `batch pilot ... --budget-cny <new cap>`, show estimate, stop for paid approval, then apply.
9. Use `review serve --apply` for pilot truth; stop server. Dry-run and then, after user agreement, apply `batch approve-pilot`.
10. Dry-run `batch run ... --budget-cny <new cap>`, show estimate, stop for paid full-run approval, then apply.
11. Dry-run and apply `batch verify`. Stop review UI and inspect lock/port/database use.
12. Stop for database commit approval; then `batch commit ... --apply`.
13. Start local review UI; the user resolves all fields/pages/QC and saves a human decision per form. Stop UI.
14. Dry-run and apply `qc recompute`; run `qc gate`. Repeat human review after any findings or modifications.
15. Dry-run export, stop for final export approval, then `export retained --apply`.

## Stable inputs

The page mapping, not filenames, determines `form_id`, `template_id`, `page_number`, and rotation. Each form must contain every configured page exactly once. Source images must survive strict decode, dimensions/orientation, exact hash, pixel hash, perceptual duplicate, historical source overlap, and historical form-ID checks. Two source snapshots must agree.

## Paid-call rules

The project `hard_budget_cny` and the current batch's cumulative `--budget-cny` both apply. Restate that batch cap on every pilot, full-run, or resume command; a different batch's cap never carries over, and earlier spend/reservations in the same batch still consume its cap. Failed or malformed paid responses remain in the ledger and conservatively consume authorization. Resume only skips requests already recorded as successful. Never retry auth/quota/403/429, invalid JSON, or transport waves automatically.

Default approved model is `qwen3-vl-plus-2025-12-19`, with thinking disabled and JSON-object output. Any model/config change invalidates template/pilot approvals.

## Human review and QC

The local UI binds only to `127.0.0.1` and holds the operation lock. System recommendations and human decisions stay separate. QC checks both answered-while-skipped and missing-while-applicable, including unconditional required questions, invalid choice shapes, straight lining, open-text relevance, duplicates, proxy response risk, page risks, and reconfirmation after edits.
