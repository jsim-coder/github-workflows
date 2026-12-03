# Shared workflows

Reusable GitHub Actions for repositories under `jsim-coder`.

## Code review

There are two reviews. Both use Gemini, and both write the result to the Actions run **Summary**. Critical findings and error-level Semgrep findings fail the check. The default model is Gemini 4 Hydrogen, because Gemini 4 Neon has no free-tier quota. If that model is busy or unavailable, the review tries Gemini 3.8 Flash and then Gemini 3.5 Flash-Lite.

**Diff** uses `prompts/review-rubric.md`. It reviews the latest commit, or a pull request. Semgrep reports only findings introduced by that change. Use this once the design baseline is established.

**Design** uses `prompts/design-review-rubric.md`. It reviews the repository as a system: fitness for purpose, architecture and scale, deployment, secrets, documentation, and security. Semgrep scans the whole tree. Run it from time to time, not on every push. A pull request always uses the diff review.

A pull request run also posts the diff review as one comment and updates that comment on later pushes.

### Run a review on demand

This is the way to review a repository that you update by pushing to `main`.

1. Open the product repository on GitHub, not this repository.
2. Choose **Actions**, then **Code review**, then **Run workflow**.
3. Select the branch to review. For day-to-day work that is `main`.
4. Choose **diff** or **design**.
5. For a diff review, leave **base** empty to review the latest commit. Enter a branch or commit when you want the comparison to start somewhere else. The design review ignores **base**.
6. Open the finished run and read the **Summary**.

The **Code review** action appears only after `.github/workflows/code-review.yml` is on the repository's default branch.

### Pull requests

The same caller also runs for a pull request that is opened, updated, reopened, or marked ready. Draft pull requests are skipped. The review is posted on the pull request as well as the run summary. You can leave that trigger in place until you start using branches.

### Add a repository

Each product repository needs its own caller and its own copy of the API key. It does not need a Semgrep account or a GitHub App.

1. Create an Actions secret named `GEMINI_API_KEY`. Use a key from [Google AI Studio](https://aistudio.google.com/apikey).
2. Add `.github/workflows/code-review.yml` with the caller below.
3. Replace both copies of `<commit-sha>` with the same full 40-character commit from this repository. That commit must contain `.github/workflows/code-review.yml`, `prompts/review-rubric.md`, `prompts/design-review-rubric.md`, and `scripts/gemini_review.py`, and it must upload the review markdown. A known-good pin is `7735fb544927ff0a82f88a7f84ef199b847e3d8b`. Pin a commit rather than a branch: the workflow receives the API key, so a later change on a branch name would run with that secret.
4. Set `language` to the stack the reviewer should expect.
5. Allow GitHub Actions on the repository. The caller grants `contents: read`, `pull-requests: write`, and `actions: write`. `actions: write` lets the workflow upload the review markdown so a script can download it.

```yaml
name: Code review

on:
  workflow_dispatch:
    inputs:
      scope:
        description: "diff reviews the latest commit. design reviews the whole repository."
        required: true
        type: choice
        options:
          - diff
          - design
        default: diff
      base:
        description: "Diff reviews only. Compare against this ref. Leave empty to review the latest commit."
        required: false
        type: string
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]

permissions:
  contents: read
  pull-requests: write
  actions: write

concurrency:
  group: code-review-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

jobs:
  review:
    if: github.event_name != 'pull_request' || github.event.pull_request.draft == false
    uses: jsim-coder/github-workflows/.github/workflows/code-review.yml@<commit-sha>
    with:
      language: python
      workflows-ref: <commit-sha>
      scope: ${{ github.event_name == 'workflow_dispatch' && inputs.scope || 'diff' }}
      base: ${{ github.event_name == 'workflow_dispatch' && inputs.base || '' }}
    secrets:
      GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
```

`workflows-ref` is where the run downloads the rubric and `scripts/gemini_review.py`. It must be the same commit as `uses`. When you want a newer rubric or reviewer, update both values together.
