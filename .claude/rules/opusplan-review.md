# Commits under opusplan

In opusplan mode Opus plans and reviews, Sonnet carries out the plan. You are in this mode if you are Sonnet and the plan you are carrying out was approved in plan mode.

- **Sonnet, carrying out a plan:** make the changes and run the checks, but do not run `git commit`, `git push` or `git tag`. Finish with the list of changed files and the checks you ran, and ask the user to switch to plan mode for an Opus review.
- **Opus, in plan mode:** review the uncommitted changes (`git status`, `git diff`). Put any fixes in the plan. When the changes are ready, the plan names what to commit, the commit message, and whether to push or tag.
- **Sonnet, after the review plan is approved:** commit, push or tag exactly what that plan names, nothing more.

Outside opusplan this rule does not apply.
