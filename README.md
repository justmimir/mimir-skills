# Mimir skills

Agent skills for [Mimir](https://justmimir.com), a notebook for working
things out. They teach an AI agent to work with the notes you keep in Mimir,
through the `mimir` command on your Mac.

| Skill | What it does |
| --- | --- |
| `mimir-learning` | Helps you study what you wrote: a quiz, explaining a topic back, asking why a claim holds, and reviewing what you missed before. |
| `mimir` | Searches and reads your notes, and adds bullets in Mimir's own format. The study skill relies on it. |
| `mimir-widget` | Builds your own embed: a small tool that runs inside a bullet, such as a countdown or a timer. |

These are the skills for Mimir 2026.11.260804.

## Installing

Mimir installs `mimir` and `mimir-learning` itself. Choose **Automation** > **Install Agent
Skills…** in the menu bar, and pick your agent's skills folder. That copy
always matches your version of Mimir.

In Claude Code:

```sh
claude plugin marketplace add justmimir/mimir-skills
claude plugin install mimir@justmimir
claude plugin install mimir-widget@justmimir   # only if you want the embed skill
```

In Codex, Cursor, and other agents that read skills:

```sh
npx skills add justmimir/mimir-skills -g
```

It asks which skills to install.

## What you need

The `mimir` and `mimir-learning` skills need:

- Mimir, open on your Mac.
- **Automation** > **Allow Automation** turned on in Mimir's menu bar.
- The `mimir` command, from **Automation** > **Install Command Line Tool…**.

[Skills for AI agents](https://docs.justmimir.com/resources/llm-skills) in
the Mimir manual has the details.

## What the agent sends

Mimir sends nothing to an AI model. What the agent reads from your notes
becomes part of its conversation, and the agent sends that conversation to
the AI model it runs on. Check the privacy policy of the company behind your
agent before you let it read your notes.
