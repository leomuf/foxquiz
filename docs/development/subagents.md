# Use the FoxQuiz maintenance agents

Give the main chat a task in your own words.

> Review the open Dependabot updates together and tell me which packages are ready.

The roles run when you assign work in chat. For the steps and who handles each
one, see the [maintenance workflow](../../agents/workflow.md).

## Set up your assistant

Start from a checkout the maintainer trusts. Open the proposed changes in a
separate checkout so that the PR cannot set the assistant's instructions.

- **Codex.** Open a new session in the trusted checkout. The
  [agent settings](../../.codex/agents/) define each role's name, model, and
  reasoning effort. Report an unavailable model before switching it.
- **Other assistants.** Provide the [project guide](../../AGENTS.md), workflow,
  and assigned role file as context. If your assistant supports custom roles,
  configure it to load these files from the repository root. Keep your model
  and provider settings in that assistant's configuration.

For changes that apply to every assistant, edit the role file for the
[Developer](../../agents/developer.md), [Reviewer](../../agents/reviewer.md),
or [Release](../../agents/release.md).
