# Contributing to Kratos AI

Thank you for showing interest in contributing to Kratos AI. This project is an agentic code reviewer, so changes should be small, well explained, and easy to verify.

## What to work on

Good contributions include:

- Bug fixes
- Prompt and review-quality improvements
- Parser, scrubber, or memory/indexing updates
- Documentation improvements
- Test coverage and validation helpers

If your change affects how reviews are generated, retrieved, or posted, include a clear explanation of the behavior change.

## Branching

- Create one branch per change.
- Use a short, descriptive name such as `docs/contributing-guide`.

## Local setup

1. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Create a `.env` file with the required values used by the application:

   ```bash
   HF_TOKEN=your_huggingface_token
   GITH_TOKEN=your_github_pat
   DB_PATH=kratos_memory
   ```

3. Run the main entry point with a repository and PR number when you need to validate the review flow:

   ```bash
   python src/main.py <repo_name> <pr_number>
   ```

4. Rebuild or refresh the repository memory when your change touches indexing or retrieval:

   ```bash
   python src/index_repo.py
   ```

## Development standards

- Match the existing style of the codebase.
- Prefer small, reviewable changes over broad refactors.
- Avoid unrelated formatting churn.
- Keep behavior deterministic where possible, especially in parsing, scrubbing, and review generation.
- Update documentation when user-facing behavior changes.

## Testing expectations

Before opening a pull request, verify the specific area you changed.

- For parser or diff handling changes, use focused sample input and confirm the output is correct.
- For scrubber changes, confirm sensitive strings are still redacted.
- For memory or indexing changes, confirm the relevant files are indexed and retrieved as expected.
- For review output changes, validate the final message still reads clearly and posts correctly.

If the repository does not yet have automated tests for your area, include a short manual validation note in the pull request description.

## Pull request process

1. Push your branch to the remote.
2. Open a pull request from that branch.
3. Write a concise PR description that explains:
   - what changed
   - why it changed
   - how you verified it
4. Link any related issue, diff, or context if one exists.
5. Keep PRs small enough to review in one pass.

## Review expectations

- Respond to review feedback in the same branch.
- Make follow-up commits that stay focused on the original change.
- Do not merge work that you cannot explain or verify.

## Reporting issues

When opening an issue, include:

- A short summary of the problem
- Expected behavior
- Actual behavior
- Steps to reproduce
- Relevant logs, diffs, or sample input when available

