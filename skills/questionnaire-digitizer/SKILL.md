---
name: questionnaire-digitizer
description: Digitize and screen paper questionnaires from photos plus Word, PDF, Markdown, or spreadsheet specifications. Use for questionnaire template drafting, page mapping, Qwen vision recognition, local human review, QC, inclusion/exclusion decisions, retained-only Excel export, or stopped-batch recovery. Trigger on Chinese requests such as 问卷电子化、纸卷录入、问卷照片识别、人工复核、问卷筛选、质控或保留问卷导出. Do not use for general survey design with no paper digitization or review workflow.
---

# Questionnaire Digitizer

Use this skill to orchestrate the installed `questionnaire-digitizer` CLI. Keep all hashing, image processing, recognition routing, budgets, storage, locks, QC, and workbook generation in the CLI; do not reimplement those decisions in ad-hoc scripts.

## Establish scope

Confirm or infer a new project directory and keep it separate from any completed legacy questionnaire project. Treat source photos as read-only. Never migrate, rewrite, rename, rotate, or delete legacy photos, databases, backups, or outputs unless the user separately and explicitly asks for that different task.

Locate the CLI with `command -v questionnaire-digitizer`. If it is missing, report that the local installer must be run; do not replace it with an improvised pipeline. Use `--project` on every command and use `--json` whenever inspecting or chaining results.

Read [workflow.md](references/workflow.md) before starting or continuing a batch. Read [template-guidance.md](references/template-guidance.md) when creating or changing a template. Read [fault-routing.md](references/fault-routing.md) only when a command fails, state is inconsistent, a lock exists, or recovery is requested.

## Interpret source materials

Accept Word, PDF, Markdown, spreadsheet questionnaire descriptions, and one representative paper sample. Use the appropriate document, PDF, or spreadsheet tooling to extract structure. When a PDF text layer or layout is chaotic, render its pages and inspect them visually before producing Markdown; do not infer layout from broken text order.

Draft the template from the written specification, then calibrate it against the paper sample. Explicitly verify questionnaire ID format, page count and orientation, printed question numbers, field types, option codes, requiredness, page regions, privacy redactions, jump rules, cross-page relationships, and screening reason codes. Paper content and the user's confirmed page mapping outrank filenames, timestamps, or an older electronic form.

## Work autonomously between gates

Run read-only checks without asking: `status`, `doctor`, `template validate`, dry-run `batch preflight`, dry-run paid estimates, `qc gate`, `lock inspect`, and dry-run export. Within an already authorized digitization task, create template drafts, stable snapshots, preflight records, and redacted previews with the CLI when their prerequisites are satisfied. Show users the concrete artifact or JSON result needed to judge the next gate.

Every mutating or paid CLI action needs its explicit `--apply` flag. Never add it speculatively when the command is at one of the six gates below.

## Stop at six approval gates

Do not cross any gate based on implied consent, an earlier batch, a restored provider balance, or a historical budget.

1. **Template approval** — present validation results and the calibrated template/sample differences. Wait for explicit approval before `template approve ... --apply`.
2. **Privacy approval** — generate redacted cloud previews, then have the user inspect every page. Wait before `batch prepare ... --approve-privacy ... --apply`.
3. **Paid pilot** — show selected forms, remaining requests, model snapshot, estimated cost, project cap, and proposed per-run `--budget-cny`. Wait before `batch pilot ... --apply`.
4. **Paid full run** — show passed pilot metrics, remaining work, estimated cost, and a new per-run budget. Wait before `batch run ... --apply`.
5. **Database commit** — stop the review server and show verification, backup plan, lock/port/database-handle checks, and database fingerprint. Wait before `batch commit ... --apply`.
6. **Final export** — show `qc gate`, retained/excluded/pending counts, database integrity, and files that will be created. Wait before `export retained ... --apply`.

A real-provider smoke test is a paid pilot. Run it only after the user explicitly authorizes a separate cap no greater than CNY 1, and only on a two-page synthetic questionnaire containing no real answers or personal information.

## Recognition and human authority

Keep the configured Qwen model snapshot exact. Never silently substitute an alias or a different model. Only cloud-safe images may be uploaded. API credentials belong exclusively in macOS Keychain; never request that the user place a key in chat, a project file, logs, a Skill, or an audit package.

Treat `system_accepted` as a narrow evidence state, never as human confirmation. Handwriting, text, ambiguity, page risk, any non-1.0 signal, disagreement, invalid type, or missing visible mark evidence remains `pending_human`.

Launch the review UI only on `127.0.0.1`. The human reviewer must resolve field and page risks and save each final decision as `retain`, `exclude`, or `pending`; exclusion requires a reason. Do not decide on the user's behalf. After corrections, require decision reconfirmation.

## Finish and report

Before export, require no pending fields, page risks, reconfirmations, or undecided/pending forms, plus a complete database. Verify that outputs contain a coded retained-only workbook and codebook, a restored-text retained-only workbook, and a redacted audit package without answers or images.

Report the project path, final state, counts, incurred/authorized cost, generated artifacts, verification results, and any approval intentionally left pending. Never expose real answer values, original images, API keys, or sensitive preview content in the summary.
