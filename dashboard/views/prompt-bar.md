# View: prompt bar

An input bar at the bottom of every view. It never sends the user's text on its own.

## What happens on send
1. Read `projects/<repo>/state.md` to find the current stage, branch, open PR and target branch.
2. Read `stages/<stage>/` (all four files) and every decision in `projects/<repo>/decisions/` with status `approved`.
3. Fill `templates/directive.md` with the prompt, the profile, the stage rules and those decisions.
4. Show the directive for confirmation, then save it to `projects/<repo>/directives/<id>.md` and hand it to the builder agent.

## Guards
- Refuses prompts that ask for work belonging to a later stage, and says which stage owns it.
- Lists decisions still `pending` that the prompt depends on.
