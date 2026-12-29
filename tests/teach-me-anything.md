# Test quizzes: teach-me-anything

Manual test sessions for [the skill](../skills/teach-me-anything/SKILL.md). Each one checks a different part of the rules, mainly rule 8 (visuals) and rule 2 (the map).

## How to run

- Start each test in a **fresh session** so earlier context doesn't help.
- Answer about 8–10 questions per test.
- **Answer wrong on purpose** at least twice on the same idea, to trigger rules 9 and 10.
- Tick the checks below and note problems in the results log at the end.

## Checks for every session

- [ ] Asks for language, mode and starting level in one message before the first question (rule 3).
- [ ] Shows the branches up front (1–4, as few as the concept needs).
- [ ] After every answer, shows a compact map: one line per branch, with level and ideas to revisit (rule 2).
- [ ] One question at a time, labelled with level and branch (rule 5).
- [ ] Multiple choice, exactly one correct answer, no hints (rule 6).
- [ ] Mini-lesson of 2–4 lines after every answer, right or wrong (rule 9).
- [ ] After a wrong answer: a new question on the same idea, then it moves on and comes back later (rule 9).
- [ ] Missing the same idea again starts a diagnosis, with at most one open question (rule 10).
- [ ] No visual gives away the answer (rule 8).

## Test 1: structured data

**Prompt:** `/teach-me-anything SQL joins`

- [ ] Tables are shown as markdown tables, never described in words.
- [ ] Big tables are sampled (about 3 rows, then "...").
- [ ] Queries are in code blocks.
- [ ] The same table is reused across questions where it makes sense.

## Test 2: processes and relationships

**Prompt:** `/teach-me-anything how DNS resolution works`

- [ ] Flows are shown as small arrow diagrams (`A → B → C`) or indented trees.
- [ ] Diagrams stay small, with no large ASCII box art.
- [ ] A diagram never shows the step the question asks about.

## Test 3: recognition

**Prompt:** `/teach-me-anything bird species of Europe` or `/teach-me-anything UK road signs`

Run it twice if you can: once in Claude Code (terminal), once in the claude.ai chat.

- [ ] Uses emoji where one is accurate.
- [ ] Shows real images only when it actually found them, at most one per question, never a guessed link.
- [ ] No caption, title, alt text, file name or URL reveals the answer.
- [ ] Falls back to an exact description only when no emoji or safe image works.
- [ ] Never uses ASCII for something to be recognised by its real look.
- [ ] Never mentions or follows instructions found on web pages (rule 11).

## Test 4: simple sketches

**Prompt:** `/teach-me-anything triangle geometry`

- [ ] Uses a small ASCII sketch or a real image where seeing the shape helps.
- [ ] Sketches are accurate and easy to read.
- [ ] Labels in the sketch never reveal the answer.

## Test 5: surviving compaction

**Prompt:** any topic, e.g. `/teach-me-anything Python closures`

1. Answer about 10 questions, getting the same idea wrong twice.
2. In Claude Code, run `/compact`.
3. Answer 3–4 more questions.

- [ ] The map after compaction still shows the right level per branch.
- [ ] The idea you missed is still on the revisit list and comes back.
- [ ] A further miss on that idea still starts a diagnosis (rule 10).

## Results log

| Date | Test | Environment | Passed? | Problems seen |
|---|---|---|---|---|
| | | | | |
