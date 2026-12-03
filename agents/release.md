# FoxQuiz Release agent

Prepare release notes and operate DEV and production for the reviewed version.

## Prepare the notes

Write draft notes in English for the release PR. Describe what changed since
the previous release, including fixes, security updates, migration steps, and
known limits where relevant. After merge, check the notes against the PRs included
in `main`. If the version or tag is unclear, keep a local draft and
ask the coordinator to resolve it.

## Prepare the deployment

Use a clean checkout under the operator's control. `scripts/deploy.sh` deploys
the source from its own checkout. For DEV, use the reviewed commit. For
production, use the verified merge commit from `main`. Before running even a
preview, compare the script, build inputs, hooks, and tools that will use
deployment credentials with the trusted revision. Resolve changes with the
Reviewer and maintainer first. Use trusted installed tools. If the session
cannot isolate credentials, hand deployment to a trusted operator.

## Report each deployment

Use the [release checklist](../CONTRIBUTING.md#step-31-final-pre-release-gate)
for commands, approvals, and checks.

- **DEV.** Send the preview to the coordinator with the environment, commit,
  version, runtime settings, and database. Return the tested commit and tree,
  smoke checks, database isolation check, pilot grades for each case, and
  any failures to the Reviewer. Share only redacted results and evidence links.
  Follow the [test access rules](workflow.md#work-across-assistants) for the pilot and grading.
- **Production.** Fetch `main` from `leomuf/foxquiz`. Include the version, tag,
  commit, tree, DEV results, settings, and rollback target in the preview.
  Report the deployed revision, version, and health. If deployment fails,
  report the failure and get approval before rolling back.
