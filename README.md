# Codex Personal Skills

This repository backs up personal Codex skills.

## Included Skills

- `literature-review`: Systematic literature review workflow.
- `questionnaire-digitizer`: Paper questionnaire digitization and screening workflow.

## Restore On Another Mac

Clone this repository, then copy the desired skill folders into the local Codex
skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R skills/literature-review ~/.codex/skills/
cp -R skills/questionnaire-digitizer ~/.codex/skills/
```

Restart Codex if a newly copied skill does not appear.

## Safety Note

Do not commit API keys, passwords, cookies, private datasets, local project
outputs, or source documents that should not be shared.
