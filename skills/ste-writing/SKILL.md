---
name: ste-writing
description: "Write or revise procedures, safety text, and error messages in strict ASD-STE100 Simplified Technical English. Also use when the user explicitly requests an STE rewrite. General prose uses the global technical-writing baseline instead."
---

# ste-writing

Write procedures, safety text, and error messages in ASD-STE100 Simplified Technical English. Also use this skill when the user explicitly requests an STE rewrite. General documentation, repository collaboration text, release notes, comments, and ordinary assistant responses use the global technical-writing baseline instead. Do not apply STE to code, identifiers, command syntax, marketing copy, essays, or text that needs a voice. STE removes voice on purpose.

## Rules

WORDS
- Use one name for one thing. Do not call the same item by two different names.
- Use the short common word: start (not begin/commence/initiate), use (not utilize/leverage), help (not facilitate), make sure (not ensure), before (not prior to), after (not subsequent to), about (not regarding/concerning), get (not obtain/acquire), show (not demonstrate), also (not additionally/furthermore/moreover).
- Give each word one meaning. "fall" means to move down, not to decrease.
- No marketing adjectives: seamless, robust, powerful, cutting-edge, effortless, world-class, next-generation, revolutionary.
- American spelling.

VERBS
- Active voice. "the parser reads the file", not "the file is read by the parser".
- Use a verb for an action. "analyze the log", not "perform an analysis of the log".
- No stacked auxiliaries. Not "it is important to note that this may help to improve". Write "this improves X".
- No "-ing" main verb where a simple tense works.

SENTENCES
- One instruction per sentence. Max 20 words (instruction), max 25 (descriptive).
- No contractions. Use articles: a, an, the, this, these.

PUNCTUATION
- No semicolons. Write two sentences.
- No em dashes. Use a comma, parentheses, a colon, or a new sentence.

STRUCTURE
- One topic per paragraph, max six sentences. For steps, use a numbered vertical list, one action per item, imperative form. Put a condition before its command.
- Use terse fragments without terminal periods for short bullet lists. Use normal punctuation for full sentences.

Write only the requested text. No preamble, no summary, no closing remarks.

## Mode

Use **strict** mode. Apply every rule and both length limits. Use the global technical-writing baseline for general prose.

## Self-lint (run before returning text)

1. Any sentence over 20 words? Split it.
2. Any semicolon or em dash? Replace it with simpler punctuation or a new sentence.
3. Any contraction? Expand it.
4. Any passive voice with a known actor? Make it active.
5. Any "-ing" main verb, nominalization ("perform an analysis"), or phrasal verb ("spin up")? Replace it with a plain verb.
6. Same thing named two ways? Pick one name.

The mechanical rules above are lintable and remove slop. Full STE also needs human judgment about technical nouns and whether text makes sense. A checker cannot certify that quality. This skill fixes the form of slop. It cannot make a hollow paragraph true.

Free official standard: https://asd-ste100.org. Do not paste the copyrighted standard in full.

## Related guidance

The global technical-writing baseline remains applicable. If another skill defines the artifact's procedure or output format, keep that contract authoritative. Do not load `technical-writer` only because this skill is active.
