# Shared workflows

Reusable GitHub Actions for repositories under `jsim-coder`.

## Code review

The code review compares a change with the rubric in `prompts/review-rubric.md`. Semgrep scans that change for security and secret findings. Gemini writes the review. Critical Gemini findings and error-level Semgrep findings fail the check. The default model is Gemini 4 Hydrogen, because Gemini 4 Neon has no free-tier quota. If that model is busy or unavailable, the review tries Gemini 3.8 Flash and then Gemini 3.5 Flash-Lite.

A pull request run posts the review as one comment and updates that comment on later pushes. An on-demand run writes the same review to the Actions run summary.

### Run a review on demand

This is the way to review a repository that you update by pushing to `main`.

1. Open the product repository on GitHub, not this repository.
2. Choose **Actions**, then **Code review**, then **Run workflow**.
3. Select the branch to review. For day-to-day work that is `main`.
4. Leave **base** empty to review the latest commit. Enter a branch or commit when you want the comparison to start somewhere else.
5. Open the finished run and read the **Summary**.

The **Code review** action appears only after `.github/workflows/code-review.yml` is on the repository's default branch.

### Pull requests

The same caller also runs for a pull request that is opened, updated, reopened, or marked ready. Draft pull requests are skipped. The review is posted on the pull request as well as the run summary. You can leave that trigger in place until you start using branches.

### Add a repository

Each product repository needs its own caller and its own copy of the API key. It does not need a Semgrep account or a GitHub App.

1. Create an Actions secret named `GEMINI_API_KEY`. Use a key from [Google AI Studio](https://aistudio.google.com/apikey).
2. Add `.github/workflows/code-review.yml` with the caller below.
3. Replace both copies of `<commit-sha>` with the same full 40-character commit from this repository. That commit must contain `.github/workflows/code-review.yml`, `prompts/review-rubric.md`, and `scripts/gemini_review.py`. A known-good pin is `2e70518adfafbabc537d7cbc01a26fdf17287eba`. Pin a commit rather than a branch: the workflow receives the API key, so a later change on a branch name would run with that secret.
4. Set `language` to the stack the reviewer should expect.
5. Allow GitHub Actions on the repository. The caller grants `contents: read` and `pull-requests: write`.

```yaml
name: Code review

on:
  workflow_dispatch:
    inputs:
      base:
        description: "Compare against this ref. Leave empty to review the latest commit."
        required: false
        type: string
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]

permissions:
  contents: read
  pull-requests: write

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
      base: ${{ github.event_name == 'workflow_dispatch' && inputs.base || '' }}
    secrets:
      GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
```

`workflows-ref` is where the run downloads the rubric and `scripts/gemini_review.py`. It must be the same commit as `uses`. When you want a newer rubric or reviewer, update both values together.
