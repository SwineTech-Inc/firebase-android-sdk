# SwineTech Firestore pull requests

Vanta checks each pull request for automated checks. Even a documentation change
needs a run. Keep `.github/workflows/swinetech-firestore.yml` on `pull_request`
without branch, path or changed-module filters.

The **Firestore unit tests** job builds the fork and runs its local JVM tests
on Ubuntu with JDK 17. Use the Firestore module directly, following the unit
test job in `ci_tests.yml`. The job needs only read access to the source.
Leave the upstream workflows disabled. Device tests need separate infrastructure
and Firebase credentials.

## Replay on a new release

1. Start the work branch at the new upstream baseline. Replay the previous
   fork's commits, including the workflow and this guide. The new default
   branch starts without either file.
2. Before opening the replay PR, check that the workflow is present on the
   work branch and still targets the Firestore module.
3. On the PR into the new `SwineTech/bom_<version>-a` branch, verify that
   **Firestore unit tests** ran on the latest revision and passed before merging.
   If the check is missing, check the replay diff and the fork's Actions settings.
