# Repository workflow

- Verify the remote and the current default branch. Use a dedicated working branch for each change.
- Run relevant checks and report what passed, failed, or was not run. Do not publish secrets, local paths, or private notes.
- Open a pull request against the default branch. Request Codex review when available and not already requested. Use `@codex review` if automatic review is off. Review feedback is not merge authorization.
- Do not push directly to the default branch, bypass protections, enable auto-merge, or merge pull requests. The repository owner decides whether to merge.
