# Skills

Agent skills for Claude Code and other coding agents.

## Install

```bash
npx skills add spatulatom/agent-skills
```

## Skills

### teach-concept

Learn any concept through high-pressure Socratic coaching:

- The concept is split into 2–4 branches, with a coverage map kept visible.
- You get one multiple-choice question at a time, labelled with its level (0 novice → 6 mastery) and branch.
- The difficulty adapts to your answers and keeps pushing toward mastery.
- The session keeps going until you say stop.

**Usage** (invoke it manually; agents won't trigger it on their own):

```
/teach-concept JavaScript closures
```

## License

[MIT](LICENSE)
