# Agent Instructions

## Repository Shape

This repository is primarily a constitutional-amendment drafting workspace. Treat `README.md` as the authoritative amendment text unless a future file clearly supersedes it. The `.github/ISSUE_TEMPLATE` files support issue intake only.

## Working Principles

- Preserve the amendment's core purpose: binding legislative action to verified, deliberative constituent instruction.
- Keep drafting changes narrow, auditable, and tied to a named gap or issue.
- Avoid broad rewrites unless the user explicitly asks for a structural revision.
- When adding constitutional text, check nearby section numbering and update later headings consistently.
- Separate policy streams from a git perspective. Use separate branches and commits for unrelated gaps, even when they touch the same file.
- Do not introduce code tooling, build systems, or test churn for document-only work.

## Git Workflow

1. Start with `git status --short --branch`.
2. Fetch before answering branch freshness questions: `git fetch origin`.
3. For branch comparisons, prefer explicit ranges such as `git diff main..HEAD -- README.md`.
4. For documentation-only changes, run `git diff --check` before committing.
5. Use focused commit messages that describe the constitutional gap addressed.
6. If multiple drafts are requested, create one branch per draft.

## GitHub Workflow

- Prefer `gh api` for issue creation and issue comments when GitHub MCP tools are unavailable or not loaded.
- Useful commands:
  - `gh api repos/ReggieCarey/The-28th-Amendment/issues -X POST -f title='...' -F body=@/path/to/body.md`
  - `gh api repos/ReggieCarey/The-28th-Amendment/issues/<number>/comments -X POST -f body='...'`
- After pushing a draft branch, comment on the related issue with the branch name and commit hash.
- Do not open or merge pull requests unless the user asks.

## Drafting Checks

- Read the current `README.md` before drafting.
- Identify whether the requested change affects definitions, duties, procedure, enforcement, exceptions, or elections.
- Prefer adding a distinct section when a gap is conceptually separate from existing protections.
- Preserve petition rights and ordinary democratic participation when restricting PACs, parties, corporations, or special interests.
- For Senate-procedure work, consider holds, filibusters, unanimous-consent obstruction, motions to proceed, cloture, amendment-tree control, committee inaction, supermajority barriers, and final recorded votes.
- For executive-overreach or self-dealing work, discuss scope with the user before drafting because it may expand the amendment beyond constituent-directed legislation.

## Tool Access Notes

- `git fetch`, `git checkout`, `git add`, `git commit`, `git push`, and `gh api` have worked in this repo.
- If a higher-level GitHub skill path or connector is unavailable, continue with `gh api` and report the limitation.
- The repository has no local test suite at present; `git diff --check` is the expected validation gate for document-only edits.
