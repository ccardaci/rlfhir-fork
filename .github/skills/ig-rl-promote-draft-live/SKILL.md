---
name: ig-rl-promote-draft-live
description: "Promote committed and validated IG-RL-Sviluppo master.html and version changes to the IG-RL-Draft and IG-RL-Live guide sets."
argument-hint: "Provide the source commit or describe the committed and validated Sviluppo changes to promote"
user-invocable: true
---

# Promote IG-RL Sviluppo Changes to Draft and Live

Promote only committed and validated changes made to the development guide by `ig-rl-sviluppo-versioning`. The only permitted paths are:

- Source: `guides/IG-RL-sviluppo/styles/RL-css/master.html` and `guides/IG-RL-sviluppo/guide.yaml`
- Draft: `guides/IG-RL-draft/styles/RL-css/master.html` and `guides/IG-RL-draft/guide.yaml`
- Live: `guides/IG-RL-live/styles/RL-css/master.html` and `guides/IG-RL-live/guide.yaml`

In `master.html`, the only promotable source change is the date value in the `Data ultimo aggiornamento` label. Promote that value from the committed Sviluppo file to both destinations without recalculating it at promotion time. In each destination `guide.yaml`, promote only the source `version` value. Preserve all other destination YAML content, including its title and description. Never edit any other path.

## Preconditions

1. Identify the source commit containing the Sviluppo changes. Use the commit supplied by the user or establish it unambiguously from repository history. If the source commit cannot be identified, ask; do not use uncommitted or merely staged source changes.
2. Verify that the source `master.html` and `guide.yaml` changes are committed and that no later uncommitted source edits would be included in the promotion. If there are later edits, stop and ask which state to promote.
3. Confirm that the source changes have been validated. Inspect available validation evidence or run the relevant configured validation. If validation cannot be established, stop and report what is missing; do not describe the changes as validated.
4. Read the source and both destinations. Check that the source `guide.yaml` has a three-part numeric version, that the source `master.html` date is in `DD/MM/YYYY` format, and that the committed source changes are limited to that date value and the `version` key.
5. Inspect current changes to all six paths. If either destination has uncommitted or independent changes that the promotion would overwrite, stop and ask before proceeding.

## Procedure

1. Prepare a preview for both targets. Show the source commit, validation evidence, source version, the exact version value to apply, and a concise diff for each destination's `master.html` and `guide.yaml`.
2. Ask for approval before applying the promotion unless the user has already explicitly approved this exact promotion.
3. After approval, update only the date value in each destination `master.html` to match the identified committed source date. Preserve every other destination `master.html` byte/content. In each destination `guide.yaml`, change only the `version` scalar to the source version. Do not copy the full source files.
4. Inspect the final diff and verify:
   - Only the four destination paths listed above were changed by this promotion.
   - Both destination `master.html` date values match the identified source date value; no other destination `master.html` content changed.
   - Each destination's `version` equals the source version.
   - All other destination YAML content is unchanged.
5. Run the relevant validation for the promoted guides. Report exactly what was run and its result. Do not commit unless the user asks.

## Guardrails

- Do not make new content edits during promotion; this skill transfers the already committed and validated source state.
- Do not change the `Data ultimo aggiornamento` value to the promotion date; use the committed Sviluppo date.
- Do not change the Sviluppo source files.
- Do not copy other source YAML fields, including title, description, or style settings.
- Do not promote if source provenance, validation, or destination safety is unclear. Ask or stop instead of guessing.
- Do not edit other files, publish releases, push branches, or create commits.

## Completion Report

Report the source commit, validation evidence, promoted destination files, version applied, post-promotion validation, and any target intentionally left unchanged.
