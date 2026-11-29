# Codestruction

A universal way to build code with AI coding agents: one standard for how a repo is laid out and named, and one step-by-step process for turning prompts into structured, connected, verified code.

## How it works

1. **Setup.** In the dashboard, fill out the setup form to set a universal standard for a repo (repo location, repo type, folder map, naming styles), or adopt a pre-made starter. The form writes the project's `profile.md`.
2. **Prompt.** Type a prompt in the prompt bar. Codestruction turns it into a directive for the stage the repo is in, using the profile, the stage's rules and your approved decisions.
3. **Step by step.** Work moves through six stages. Each stage repeats the same loop: agent PR → review → decisions for you → next directive → report. A stage ends only when its exit criteria are met.

| Stage | Name | Goal |
|---|---|---|
| 01 | Structure | A target tree that follows the structure principles |
| 02 | Skeleton | Every planned file exists with its declared responsibility |
| 03 | Contracts | Public surfaces, ownership and import directions fixed |
| 04 | Build | Component behaviour implemented |
| 05 | Connect | Every component wired to its real execution path |
| 06 | Verify | Formal verification |

## Where things live

| Folder | Holds |
|---|---|
| `docs/` | The method and the design decisions behind it |
| `dashboard/` | The local dashboard: setup form, prompt bar, stage tracker, decision queue, reviews, tree preview |
| `catalog/` | Every option the setup form offers: repo types, folder maps, naming styles, starters |
| `stages/` | One folder per stage, each with the same four files |
| `templates/` | The shapes of a profile, directive, review, decision and management decision |
| `agents/` | Instructions for the builder agent and the reviewer agent |
| `projects/` | One folder per repo being worked on: its profile, state and full history |
| `installs/` | The only files copied into a target repo |
