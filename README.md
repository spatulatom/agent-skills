# Skills

Agent skills for Claude Code and other coding agents.

## Install

```bash
npx skills add spatulatom/agent-skills --skill teach-me-anything
```

Or run it without `--skill` to choose from all skills in this repo (currently just one).

Also listed on [skills.sh](https://skills.sh/spatulatom/agent-skills/teach-me-anything).

## Skills

### teach-me-anything

Learn any topic through high-pressure Socratic coaching:

- One multiple-choice question at a time, with exactly one correct answer.
- Difficulty adapts to you, from novice (0) to mastery (6).
- Small visuals (tables, diagrams, code) instead of long text.
- Any language, and you choose: it guides you, or you pick the topics.
- Keeps going until you say stop.

**Usage** (invoke it manually; agents won't trigger it on their own):

```
/teach-me-anything F1 aerodynamics
/teach-me-anything NASA's Roman vs James Webb telescopes
/teach-me-anything SQL joins
/teach-me-anything traffic rules in Ireland
```

#### Exam prep

Start with a whole subject to find weak areas, then drill specific topics. For example, A-levels:

```
/teach-me-anything A-level maths
/teach-me-anything A-level biology
/teach-me-anything A-level maths: quadratic equations
/teach-me-anything A-level English literature: Frankenstein by Mary Shelley
/teach-me-anything A-level history: the Tudors
```

The same in Polish, for the *matura* (the Polish equivalent of A-levels):

```
/teach-me-anything matura z matematyki, poziom podstawowy
/teach-me-anything matura z biologii, poziom rozszerzony
/teach-me-anything matura z matematyki, poziom podstawowy: funkcja kwadratowa
/teach-me-anything matura z polskiego, poziom podstawowy: "Lalka" Prusa
/teach-me-anything matura z historii, poziom rozszerzony: rozbiory Polski
```

Questions are multiple choice, so it checks knowledge but won't replace practising essays or open-ended problems..

## License

[MIT](LICENSE)
