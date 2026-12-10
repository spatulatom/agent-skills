# Skills

Agent skills for Claude Code and other coding agents.

## Install

```bash
npx skills add spatulatom/agent-skills --skill teach-me-anything
```

Or run it without `--skill` to choose from all skills in this repo (currently just one).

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
/teach-me-anything probability vs statistics
```

It works for any topic, not just code:

```
/teach-me-anything F1 aerodynamics
/teach-me-anything NASA's Roman vs James Webb telescopes
/teach-me-anything music theory
/teach-me-anything the 1916 Easter Rising in Ireland
/teach-me-anything Post Malone's discography
```

## License

[MIT](LICENSE)
