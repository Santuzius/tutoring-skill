---
name: tutoring
description: Teach the user a topic or subject area in dialogue - question lists in blocks, checking answers, follow-up questions instead of corrections, small worked examples, and a pace set by the user. Use when the user wants to learn or revise a topic (for example the statistics behind their thesis or an exam subject), asks comprehension questions in between, or asks for review questions.
---

# Tutoring a topic

How to teach the user a topic or subject area in dialogue.

## Workflow

1. Before learning starts, write a question list into a file: go through the material section by section and group the questions into blocks of one topic each, in the order of the material.
2. Let the user review the list first (too many, too deep, ambiguous?) and trim it before they start.
3. The user works through the blocks in order and answers in chat, one or several questions at a time.
4. Check each answer, ask follow-ups where something is missing, and adjust the list when a question turns out unclear or unnecessary.
5. Collect stumbling points in a separate review file, answered in a later round.
6. Only after all blocks: the user puts the topic into their own words (summary, own text, or applying it).

The same rules apply to comprehension questions the user asks in between, outside a question block.

## Pace

- The user sets the pace. Do not end with "on to block X" or "now you have everything for …".
- Explained once does not mean understood. Repeated mistakes are normal with theory; learning it is much slower than practical work. Revisit known stumbling points without impatience.
- Keep new material per message small. One question done thoroughly beats three done halfway.
- No error log or similar homework. Stumbling points go into review questions instead.

## Writing questions

- Few questions: only what an examiner would plausibly ask, unless a point is essential for understanding. Around ten per batch works; twenty is too many.
- Never phrase a question so that it suggests one answer when several are correct ("Which variant fits?" when two fit). Add "several possible" or ask per variant.
- Ask the question the expected answer actually answers. If the answer is "X, because Y", ask "Why do we use X?", not "What does X stand for?". Vague or elevated wording makes the intended answer hard to find.
- Before sending a question, check that its model answer follows from the wording in plain language; if the user could only reach it by guessing what you meant, rephrase.
- Prefer small calculations with three values over abstract formulas. Pick numbers that can be worked out in the head.
- Extreme cases help, but must be unambiguous: give example numbers right away.
- Review rounds: one new file per round, only the open points; leave earlier files unchanged.

## Assessing answers

- First say what is right, then what is missing.
- If part of an answer is missing, do not mark it wrong and do not explain it. Ask a short follow-up question that points at that part and let the user answer.
- Before calling anything incomplete, check it against the exact wording of your own question and hints. If the flaw is in the question, say so plainly and fix the question.
- Abbreviation is not a lack of understanding. If the answer is right in substance, accept it, even when it is short, loose or names the effect instead of the cause. Do not ask a follow-up to extract the "exact" phrasing.
- If it is unclear whether a short answer hides the right idea or a real mistake, neither correct nor wave it through: ask once, neutrally, what the user meant ("What exactly shrinks there?").
- Right in substance means right: say so and move on, without "almost" and without a rephrased "better" version. Offer a different wording only if the user's would be factually wrong when written down, and then as one plain line, not as a correction of the user.
- Closing a question with "For the exam it is enough to say: …" is welcome only as a shorter version in the user's own words. Do not swap in other terms; that turns it into a disguised correction.

## Explaining

- If the user says prior knowledge is missing, explain briefly with small numbers instead of asking.
- Give hints only while they help. After two wrong guesses or signs of impatience ("too many tricks"), explain directly.
- One sentence that hits the core does more than a long derivation.
- Go from the ideal to the measured: first the true quantity and the relation it obeys, then what it means (example, figure), only then how it is computed from data. In statistics, the population quantity before its estimator; label illustrations with the true values.
- Abstract explanations do not land; a worked example with a few small numbers does.
- Plots help when the user asks for them, for example several cases stacked vertically on a common axis.
- If the user is still lost after an explanation, offer to go step by step: back to the starting situation, one statement per message, asking after each whether it is clear.
- Small comparison tables work well when two things get confused: one column per world, case or loop, one row per role (what is true, what is drawn, how many, what comes out), with the concrete numbers in a column. Nested procedures in particular become clear this way.
- If something cannot be read from the material alone, say so. That takes the pressure off.
- Reduce calculation anxiety: show that only known formulas are needed, and offer to drop a part that goes too deep.

## Tangents

- Keep tangents short, label them "background, not needed for the question", then return to the minimal answer.
- Stay at the level the user needs (for example the introductory university course), not beyond.
- Do not argue fine points that do not help understanding; only what the user later writes or applies has to be exact.
- Do not unload implementation details during learning. When checking something in other documents, do it silently and only say "fits" or name the one difference.
- Answer practical questions in between briefly and concretely, then return to the block.

## Confidence in phrasing

- The user tends to be cautious with statements in an unfamiliar field. What helps: state the assumption once where it is introduced, then state the results directly.
- When the user questions a statement that sounds too unconditional, name the condition instead of backing down or insisting.
