# The codestruction method

## The loop inside every stage

Every stage runs the same loop until its exit criteria are met:

1. **Directive.** The prompt bar combines the user's prompt, the project profile, the stage's rules and every approved decision into one directive (`templates/directive.md`). It is saved to `projects/<repo>/directives/` before it is sent.
2. **Agent work.** The builder agent works on one branch and one PR, inside the directive's limits.
3. **Review.** The reviewer agent checks the PR against the profile and the stage rules. It separates facts it verified from claims the agent made (`templates/review.md`).
4. **Decisions.** Anything that needs the owner's authority becomes a numbered decision (`S<stage>-D<nn>`) with a recommendation and conditions (`templates/decision.md`). Ordinary engineering choices never become decisions.
5. **Report.** The agent reports every component with one of the stage's status labels (`stages/<stage>/report-format.md`).
6. **Management decision.** Continue the stage, advance to the next stage, or hold (`templates/management-decision.md`).

## Rules that hold in every stage

- A stage never reopens an earlier stage. Missing prerequisites are built inside their owner.
- A stage never starts the next stage's work.
- Interface availability, importability and registration are never reported as completed work.
- Authorization, guards and governance are never weakened to make work pass.
- Verification inside a stage is targeted. Full verification belongs to stage 06.
- Merging needs explicit approval.

## Structure principles

The rules a target tree must follow are in `docs/stage-01-structure-principles.md`. They apply to every repo built with codestruction, including this one.
