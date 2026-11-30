---
name: ig-rl-sviluppo-versioning
description: "Update only the last-updated date in the IG-RL-Sviluppo master.html and increment only the version in its guide.yaml."
argument-hint: "Describe the guide change; the master.html update is restricted to its last-updated date"
user-invocable: true
---

# IG-RL Sviluppo Changes and Versioning

Use this skill only for the development guide:

- `guides/IG-RL-sviluppo/styles/RL-css/master.html`
- `guides/IG-RL-sviluppo/guide.yaml`

Never edit `master.html` or `guide.yaml` in another guide set with this skill. In `master.html`, modify only the date value in the `Data ultimo aggiornamento` label. Set it to the current date when the requested changes are made, using the existing `DD/MM/YYYY` format (for example, `30/11/2026`). Do not change the label or any other content in that file. In `guide.yaml`, modify only the scalar value of the `version` key; preserve every other key, value, comment, and formatting.

## Required Version Decision

Before editing, ask the user to classify the release. Do not infer the category from the code change. Offer exactly these choices:

- **Minor fix**: increment the last number (patch), e.g. `3.18.2` → `3.18.3`.
- **Major fix**: increment the second number (minor), reset the last number to zero, e.g. `3.18.2` → `3.19.0`.
- **Cambiamento radicale**: increment the first number (major), reset the other numbers to zero, e.g. `3.18.2` → `4.0.0`.

Read the current version from `guides/IG-RL-sviluppo/guide.yaml` and calculate from that value, not from the examples above. Require a three-part numeric version (`X.Y.Z`). If it is missing, malformed, or ambiguous, stop and ask how to proceed. Do not change any version in `master.html` or in other files unless the user explicitly requests a separate change there.

## Procedure

1. Confirm the requested guide changes and the user's version category. If the category is not provided, ask before editing.
2. Read both allowed files and inspect the worktree diff for them. Preserve unrelated user edits; if an existing change conflicts with the request or prevents a reliable before/after comparison, stop and ask.
3. Update only the date value following `Data ultimo aggiornamento` in `master.html` to the current date, preserving its existing format. Change only `version` in `guide.yaml`.
4. Inspect the final diff. Confirm every modified path is one of the two allowed paths, that the only `master.html` content change is the date value, and that the only `guide.yaml` content change is the version scalar with the correctly calculated value. If other files were changed by this task, revert only those task-created changes; never discard pre-existing user changes.
5. Run the relevant validation explicitly requested by the user or configured for these guide files. Do not claim validation that was not run. If no suitable validation is available, perform focused checks and report that limitation.
6. Report the old and new version, category, exact files changed, validation performed and result. Do not commit changes unless the user asks.

## Guardrails

- Never edit files outside the two exact paths listed above.
- Never change `master.html` except for the date value in `Data ultimo aggiornamento`.
- Never edit YAML fields other than `version`; do not reformat or serialize the whole YAML file.
- Do not choose the version category on the user's behalf.
- Do not broaden a request into changes to guide pages, stylesheets, package files, or generated output.
- If an applicable change cannot be implemented without touching a forbidden path, stop and explain the blocker.
