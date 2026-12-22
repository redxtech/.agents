---
name: technical-writer
description: "Write or revise substantial text artifacts that need artifact-specific structure or conventions. Use for documentation, translations, repository collaboration text, commit messages, plans, specifications, release notes, UI text, support text, and reusable prompts. Do not use for ordinary responses or brief status summaries."
---

# Technical writer

Use this skill when the text is a substantial deliverable that needs artifact-specific structure or conventions. Apply the global technical-writing baseline throughout.

## Covered text

Use this skill for:

- documentation, READMEs, tutorials, how-to guides, reference text, explanations, runbooks, and examples
- translations
- pull-request, issue, discussion, and review text
- commit messages
- plans, specifications, RFCs, ADRs, and design documents
- release notes and changelogs
- user-interface text, CLI help, error messages, and notifications
- substantial status reports, handoff notes, and review reports
- support responses and announcements
- prompts and templates that people will read or reuse

This skill applies when the text is the main output or a substantial supporting artifact. It does not apply to code, identifiers, command syntax, or quoted text. Do not load it for ordinary assistant responses, brief coordination, short status updates, or implementation summaries.

## Artifact conventions

Follow repository-specific conventions when they differ from these defaults.

- Quantify a claim when verified numbers make it more useful. Prefix an approximate value with `~`.
- Use Conventional Commits unless the repository specifies another format. Start the description after the type in lowercase. Prefer comma-separated clauses. Add a body only for a non-obvious reason or an issue link such as `Closes #123`.

## Method

1. Identify the audience, purpose, document type, and required output format.
2. Verify technical claims against the repository or a primary source.
3. Preserve code, identifiers, commands, paths, API names, links, and quoted text exactly.
4. For a translation, preserve the source meaning and terminology. Do not translate technical literals.
5. For procedures, safety text, or error messages, load the `ste-writing` skill and use strict mode. Do not load it for other prose because the global baseline covers that text.
6. Write only the requested artifact unless the task asks for analysis or explanation.
7. Check the result for accuracy, consistent terminology, direct language, and the required structure.

If another skill defines a procedure or output format, keep that contract authoritative. Apply this skill to the wording without changing the required structure.

When you edit a prose file and the tools permit it, run:

`<ste-writing-skill-dir>/scripts/ste-lint.py <file>`

Default flavored mode targets under 2.5 violations per 100 words. Add flags when needed:

- `--strict`: enforce strict STE rules for procedures, safety text, and error messages (target under 1.5 per 100 words)
- `--shape`: include reply-shape counts for pull-request descriptions, issues, tasks, and commit messages
- `--json`: inspect per-category counts and sample violations
- `--fail-over <N>` or `--fail-shape <N>`: exit 1 when a score exceeds a threshold

Fix applicable findings. Treat the linter as a heuristic. Do not replace a required technical term only to reduce its score. For text that is not stored in a file, check it against the global technical-writing baseline.
