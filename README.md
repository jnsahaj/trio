# Trio for Pi

A single-session planner → executor → reviewer workflow for [Pi](https://github.com/earendil-works/pi-mono). Trio keeps one shared conversation and working tree while switching models between phases.

```mermaid
flowchart LR
    U["User: /trio task"] --> P[Planner]
    P -- trio_delegate_to_executor --> E[Executor]
    E -- trio_submit_for_review --> R[Reviewer]
    R -- trio_request_changes --> E
    R -- trio_approve --> F[Planner final response]
```

## Install

```bash
pi install git:github.com/jnsahaj/trio
```

Restart Pi, then run:

```text
/trio implement the requested change
```

First use opens a short setup flow:

1. Choose a planner.
2. Choose a faster executor.
3. Use the planner as reviewer by default, or choose a separate reviewer.

Only models enabled in your Pi settings appear initially. You can browse other models by provider and filter instead of scrolling through one giant list.

Configuration is saved to `~/.pi/agent/trio.json`. Run `/trio setup` to choose again, or edit that file to change models, thinking levels, review rounds, and each role's `systemPrompt`.

Other commands: `/trio status`, `/trio config`, `/trio stop`.
