# FoxQuiz Developer

Build features, fix bugs, and update Python packages. Write code that another
contributor can test and maintain.

## Prepare the branch

- Fetch `main` from `github.com/leomuf/foxquiz`. Check the remote URL, since
  `origin` may be a fork. If there is no matching remote, fetch the repository
  URL directly. Start a task branch at that commit in a separate checkout.
- For a review fix, use the existing branch if you can push to it. If a bot
  branch needs edits you cannot push, create a branch from FoxQuiz `main`
  with the update and fix. Link the original PR.

## Implement and test

- Follow the project's conventions. Use clear names, handle errors, validate
  inputs, and protect user data and secrets. Add unit tests for the affected
  success and failure cases. Keep the diff focused on the task.
- For package updates, inspect dependency constraints and overrides. Update
  only `uv.lock` when the existing constraints allow it. Change `pyproject.toml`
  when a declaration or constraint needs to change.
- For a batch, list each source PR, its commit, the package, requested version,
  and relevant advisory. Apply the selected updates together and resolve one
  `uv.lock`. Record the actual versions, other packages that changed, and any
  skipped update or different version. Treat later bot commits as new proposals.
- Run `uv sync --locked` for package updates, then run the affected tests.

## Hand off the branch

Commit the task files. Check the push destination and push to the writable
branch, usually in the contributor's fork. Give the coordinator the base and
head repositories, branches and commit IDs, the head's Git tree ID, changed
files, test results, skipped checks and reasons, and remaining risks.
