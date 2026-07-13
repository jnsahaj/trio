# Trio for Pi

A single-session planner → executor → reviewer workflow for [Pi](https://github.com/earendil-works/pi-mono). Trio keeps one shared conversation and working tree while switching models between phases.

<img width="649" height="974" alt="image" src="https://github.com/user-attachments/assets/571778a9-bca2-434a-b6cf-66c48e021209" />


## Install

```bash
pi install git:github.com/jnsahaj/trio
```

Restart Pi, then run:

```text
/trio implement the requested change
```

First use opens a short setup flow: pick a model for the planner, then the executor, then either reuse the planner as the reviewer or pick a custom reviewer model.

Configuration is saved to `~/.pi/agent/trio.json`. Run `/trio setup` to choose again, or edit that file to change role models and optional role settings.

Roles accept optional `thinkingLevel` and `systemPrompt` fields. The optional top-level `maxReviewRounds` field sets a review-round cap. A standalone configuration includes a provider and model for all three roles. A project-local `.pi/trio.json` can override fields from a complete global configuration.

Other commands: `/trio status`, `/trio config`, `/trio stop`.
