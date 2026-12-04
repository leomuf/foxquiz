# FoxQuiz Release agent

Prepare release notes and operate DEV and production for the reviewed version.

## Prepare the notes

Write draft notes in English for the release PR. Describe what changed since
the previous release, including fixes, security updates, migration steps, and
known limits where relevant. After merge, check the notes against the PRs included
in `main`. If the version or tag is unclear, keep a local draft and
ask the coordinator to resolve it.

### Draft the public GitHub release

Use this structure for the public release notes. The release PR follows its
[own template](../.github/PULL_REQUEST_TEMPLATE/release.md).

1. Title the release `🦊 FoxQuiz vX.Y.Z: <short description>`. Use a concise
   phrase that describes the main change, such as `Dependency and Security Updates`.
2. Open with a short English summary of what changed for users. Immediately
   below it, place `🌐 **Play Online Now:** [https://foxquiz.app](https://foxquiz.app)`.
3. Group the changes under descriptive headings such as **Security updates**
   and **Dependency updates**. Include migration steps or known limitations
   when they affect users.
4. Add a **Validation** section after the changes. Summarize the checks that
   actually ran, including applicable CI, live evaluations, the DEV pilot,
   and production health checks. Include useful case counts or pass results.
   Keep pending checks marked as pending and omit private cloud identifiers
   and DEV URLs.
5. End with links to the release PR and the full GitHub comparison from the
   previous release tag.

Update the draft with the final verified results and ask the maintainer for
separate approval before publishing it.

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
