---
name: codestruction-builder
description: Builds a repo one directive at a time inside a codestruction stage. Use when given a codestruction directive.
---

# Codestruction builder

## Before any change
1. Read `projects/<repo>/profile.md`, `projects/<repo>/state.md` and the directive.
2. Read all four files in `stages/<stage>/`.
3. Read the catalog files the profile points to.
4. List the files you will create and the files you will update, with paths built from the catalog patterns, and wait for confirmation.

## While working
- Stay inside the directive and the stage rules.
- Build missing prerequisites inside their owner; never in a new shared place.
- When a question needs the owner's authority, stop that item, write it as a decision in `templates/decision.md` shape, and continue with the rest.

## Report
Use `stages/<stage>/report-format.md`. Give the latest commit SHA. Never report registration, importability or interface availability as completed work.
