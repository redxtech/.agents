---
name: ste-writing
description: "Write or revise procedures, safety text, and error messages in strict ASD-STE100 Simplified Technical English. Also use when the user explicitly requests an STE rewrite. General prose uses the global technical-writing baseline instead."
---

# ste-writing

Write procedures, safety text, and error messages in strict ASD-STE100 Simplified Technical English (Issue 9). Also use this skill when the user explicitly requests an STE rewrite or review. General documentation, repository collaboration text, release notes, comments, and ordinary assistant responses use the global technical-writing baseline instead. Do not apply STE to code, identifiers, command syntax, marketing copy, essays, or text that needs a voice. STE removes voice on purpose.

## Rules

Numbers in parentheses reference ASD-STE100 Issue 9 rules.

WORDS
- Use one name for one thing (1.11, 9.4). Do not rotate check, verify, validate, and confirm for the same action. Pick one and reuse it. Certified STE uses "make sure" or "examine".
- Use the short common word: start (not begin/commence/initiate), use (not utilize/leverage), help (not facilitate), make sure (not ensure/verify), do (not perform/conduct), give or supply (not provide), before (not prior to), after (not subsequent to), about (not regarding/concerning), get (not obtain/acquire), show (not demonstrate), also (not additionally/furthermore/moreover).
- Apply the strict word set: but (not however), because (not since, for causes), can (not may), must (not should/shall), use or with (not using), obey (not follow, for instructions), push (not press, for physical controls). See [references/ste-recurring-errors.md](references/ste-recurring-errors.md) for the 39 recurring STE writer errors.
- Give each word one meaning (1.3). "fall" means to move down, not to decrease.
- No marketing adjectives: seamless, robust, powerful, cutting-edge, effortless, world-class, next-generation, revolutionary.
- American spelling (1.14).

VERBS
- Active voice. "The parser reads the file", not "The file is read by the parser". Procedures always use active voice. Descriptive text permits passive voice only when the actor is unknown or irrelevant (3.6).
- A past participle used as an adjective is not passive and is correct (3.3): "the valve is closed", "the field is required".
- Use simple tenses only (3.2): infinitive, imperative, simple present, simple past, simple future. No present perfect: "we received the report", never "we have received the report".
- No stacked auxiliaries (3.4). Not "it is important to note that this may help to improve". Write "this improves X".
- Use a verb for an action (3.7): "analyze the log", not "perform an analysis of the log".
- No "-ing" main verb where a simple tense works (3.5).
- No phrasal verbs (9.3): spin up, dive into, kick off, roll out.

SENTENCES
- One instruction per sentence, unless two actions happen at the same time (5.2). Max 20 words (instruction, 5.1), max 25 (descriptive, 6.3).
- When a condition comes before its command, divide them with a comma (5.4): "If the test fails, read the log."
- Do not drop words to compress (4.2): "Remove the bolts from the panel", never "Remove bolts from panel". No contractions.
- Use an article (a, an, the) or demonstrative adjective (this, these) before a noun where applicable (4.5). Do not add articles to general statements or abstract concepts ("Solvents can cause damage to paint"). In a series of items, the article before the first noun is enough.
- Connect related sentences with plain connectors (4.4): then, but, thus, as a result. STE uses short sentences, not disconnected ones.

NOUNS
- Multi-word nouns have at most three words (2.1). Unpack "the agent task queue priority handler" into "the handler that sets task-queue priority", or hyphenate.
- Define an abbreviation at first use, then use the abbreviation.

PUNCTUATION
- No semicolons (8.1). Write two sentences.
- No em dashes. Use a comma, parentheses, a colon, or a new sentence.

STRUCTURE
- One topic per paragraph (6.5), max six sentences (6.6). For steps, use a numbered vertical list, one action per item, imperative form. Put a condition before its command.
- Keep a short list label in its short form as a terse fragment without a terminal period ("Frontend receives session JWT"). Do not expand a label into a sentence only to add an article. Use normal punctuation for full sentences.
- Safety text: WARNING = risk of injury, CAUTION = risk of damage, NOTE = information only and never an instruction (7.1, 5.5). Start with the command or condition, then state the risk (7.2, 7.3). Put it directly before the step it protects, not at the top of the procedure.

## Mode and usage

Use **strict** mode. Apply every rule, both length limits, and the strict word set.

Three ways to use this skill:

- **write:** produce new text in strict STE.
- **rewrite:** convert existing text to strict STE while keeping every fact.
- **review:** do not rewrite. Output a table (`Rule | Original | Simplified`) with one row per violation, then add one line stating anything you left alone and why.

## Guards

- Never drop a fact, number, condition, or scope qualifier to satisfy a length cap. Keep the longer sentence and flag it.
- Preserve code identifiers, part numbers, units, error strings, and safety wording exactly.
- Change the smallest span that fixes a violation. Do not restyle text a rule does not touch.
- If the input already complies, return it unchanged and say so.
- Write only the requested text. No preamble, no summary, no closing remarks.

## Verification

When you edit a prose file and tools permit, run the linter:

`scripts/ste-lint.py --strict <file>`

Target under 1.5 violations per 100 words in strict mode (use `--json` for category breakdowns or `--fail-over 1.5` as a gate). Fix applicable findings. Treat the linter as a heuristic and do not replace a required technical term only to lower its score.

### Self-lint checklist (when not editing a file or commands cannot run)

1. Any instruction over 20 words, or any descriptive sentence over 25 words? Split it.
2. Any semicolon or em dash? Replace it with simpler punctuation or a new sentence.
3. Any contraction? Expand it.
4. Any present perfect ("has received") or stacked modal? Use a simple tense.
5. Any passive voice with a known actor? Make it active.
6. Any "-ing" main verb, nominalization ("perform an analysis"), or phrasal verb ("spin up")? Replace it with a plain verb.
7. Any multi-word noun of four or more words? Unpack or hyphenate it.
8. Any dropped article ("Remove bolts from panel")? Restore it.
9. Same thing named two ways? Pick one name.
10. Any label expanded into a sentence only to add an article? Make it a label again.

## Scope of the claim

The mechanical rules above are lintable and remove slop. Full STE also needs human judgment about technical nouns and whether text makes sense. A checker cannot certify that quality. This skill fixes the form of slop. It cannot make a hollow paragraph true.

Free official standard: https://asd-ste100.org. Do not paste the copyrighted standard in full.

## Related guidance

The global technical-writing baseline remains applicable. If another skill defines the artifact's procedure or output format, keep that contract authoritative. Do not load `technical-writer` only because this skill is active.
