---
name: documentation-capitalization
description: "choose capitalization for repository documentation. use lowercase in fresh personal repositories and repositories with only gabe-owned remotes. infer other cases from repository contents and preserve upstream conventions for contribution work."
---

# documentation capitalization

use this skill when creating or revising repository documentation. it controls capitalization only. continue to follow the technical-writing baseline and other applicable writing skills for structure, wording, and accuracy.

## select the style

explicit user direction and repository instructions take precedence over the defaults below. work explicitly intended for an upstream contribution must follow upstream conventions, even when every configured remote points to my account.

- use lowercase for a fresh repository with no inherited project content, including one that does not yet have git metadata or remotes
- use lowercase when every configured fetch and push remote points to one of my repositories. my known github account is `redxtech`, and my github org is `gabedunn`. compare the actual host and owner, not a substring in the URL or the remote name
- do not assume an existing repository is fresh just because it has no remotes
- do not treat fork status or a remote named `upstream` as proof of contribution intent. an adopted fork can be a personal project
- when remotes are missing, mixed, external, or otherwise inconclusive, infer the style from current repository contents. use repository instructions, contribution guidance, the main README, and nearby maintained documentation as evidence. exclude vendored and generated files
- when the evidence is mixed, preserve the style of the document being edited. for a new document, follow the closest comparable maintained document. if no useful evidence exists, preserve conventional capitalization rather than imposing lowercase

inspect local evidence before writing. use `git remote -v` when git metadata is available. do not require a network lookup, add intent markers, or change remotes to select a style. do not ask for classification when repository contents provide a reasonable answer.

## apply lowercase

write documentation prose in lowercase, including headings, sentence openings, list items, table prose, link labels, image descriptions, and ordinary proper names. keep acronyms and initialisms uppercase, such as API, CLI, DNS, HTTP, and SSH.

preserve exact case in:

- code blocks, inline code, identifiers, commands, flags, paths, filenames, and environment variables
- API names, configuration keys, protocol values, and other technical literals
- URLs, link destinations, and case-sensitive markdown references or anchors
- quoted text, literal interface labels, and output copied from another source
- legal notices, license text, and third-party or generated content

use lowercase for product and project names in ordinary prose. preserve their original case when they are exact technical references or quoted text. do not lowercase an entire file mechanically.

apply the selected style to documentation you create or substantively revise. do not rewrite unrelated text solely to change capitalization. preserve working links and anchors when changing headings.

## scope and precedence

this skill covers repository documentation, including READMEs, guides, specifications, plans, release notes, and human-readable agent instructions. it does not independently change source code, code comments, user-interface strings, commit messages, upstream submission text, or ordinary assistant replies.

when lowercase applies, it overrides sentence-case and title-case conventions in general writing guidance and other writing skills. preserve required formats and exact technical literals. when upstream or inferred repository conventions apply, follow those conventions instead.
