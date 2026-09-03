# Template drafting reference

Start with `template scaffold`; never hand-invent project state or approval records. A scaffold is intentionally invalid until it has fields.

## Required template content

- `schema_version: 1`, kebab-case `template_id`, title, full-match `form_id_pattern`, and positive `page_count`.
- One `page_layouts` entry per page with orientation and minimum dimensions.
- Fields with stable generic IDs, printed number, full paper wording, kind, page, required/sensitive flags, explicit `cloud/analysis/export` scopes, options, and multi-select limit where relevant.
- Fixed `page_regions` for every cloud-enabled closed field. Coordinates are normalized `[left, top, right, bottom]` in displayed orientation.
- `privacy_regions` physically covering every cloud-denied field, including every sensitive field. Sensitive fields must be cloud denied and normally analysis/export denied.
- `jump_rules`, where `trigger_values` means affected fields should be skipped; cross-page groups; allowed human screening reason codes.

Never encode historical project version names, page counts, field IDs, or screening decisions in Python. Put project-specific structure only in template YAML.

## Calibration checklist

Compare the draft with at least one paper sample:

1. Confirm page order from printed content, not filename or timestamp.
2. Confirm every printed question and option code, including handwritten/open fields.
3. Distinguish required, optional, and conditionally applicable questions.
4. Confirm both directions of each jump rule with examples.
5. Inspect each fixed recognition crop for complete option marks.
6. Inspect each privacy crop on the cloud-safe preview; no real identifiers may remain.
7. Confirm cross-page fields and human exclusion reason vocabulary.

Run `template validate` after every change. Approval binds the template hash and workflow configuration hash; any later change requires new approval and, once recognition begins, a new pilot.
