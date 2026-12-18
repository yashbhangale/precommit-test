# precommit-test

Use this repository to try a local secret check and a Jenkins release workflow.

Install Gitleaks v8.19 or newer. From the repository root, run

```sh
git config --local core.hooksPath .githooks
```

The hook checks staged changes before each commit. To try it, stage a harmless edit to the greeting in `hello.py` and commit on a new branch. Open a pull request against `main` and merge it using a merge commit or squash.

Local hooks can be skipped. The separate Jenkins job is designed to rescan the merged commit and require approval before promotion. Merging here alone does not release code.
