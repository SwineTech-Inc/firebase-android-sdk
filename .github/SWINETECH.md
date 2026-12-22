# SwineTech Firestore pull requests

Every pull request needs a passing check, including documentation changes.
Keep `.github/workflows/swinetech-firestore.yml` on `pull_request`
without branch, path or changed-module filters.

The **Firestore unit tests** job builds the fork and runs its local JVM tests
on Ubuntu with JDK 17. Use the Firestore module directly, following the unit
test job in `ci_tests.yml`. The job needs only read access to the source.
Leave the upstream workflows disabled. Device tests need separate infrastructure
and Firebase credentials.

## When the check doesn't run

Some pull requests start no run, and an older pass can cover the wrong base.
Before merging, confirm that **Firestore unit tests** passed on the latest
commit against the current base branch.

- Don't use skip markers such as `[skip ci]` or a `skip-checks: true` trailer
  in commit messages.
- After changing the base branch, push a commit or close and reopen the pull
  request. Changing the base alone doesn't start a run.
- Approve the workflow run if a first-time contributor's pull request is
  waiting for it.
- If the check is missing for any other reason, push a commit or close and
  reopen the pull request.

A failed run keeps its test reports for seven days in the
`firestore-test-reports` artifact.

## Replay on a new release

1. Start the work branch at the new upstream baseline. Replay the previous
   fork's commits, including the workflow and this guide. The new default
   branch starts without either file.
2. Before opening the replay PR, check that the workflow is present on the
   work branch and still targets the Firestore module.
3. On the PR into the new `SwineTech/bom_<version>-a` branch, verify that
   **Firestore unit tests** ran on the latest revision and passed before merging.
   If the check is missing, check the replay diff and the fork's Actions settings.
4. If a ruleset requires **Firestore unit tests**, confirm that it covers the new
   branch. Without one, a pull request can merge with the check failing or
   missing.
