# Contributing

Thanks for helping out. All changes to `main` go through a pull request.

## Workflow

1. For larger changes, open an issue first.
2. Fork the repository and create a branch from `main`, such as `fix/short-name` or `feat/short-name`.
3. Make one focused change.
4. Run `npm run build` and `npm run lint`. Lint has known errors on `main`; do not add new ones.
5. Open a pull request that explains what changed and why. Add screenshots for visual changes.

A maintainer's approval is required, and review comments must be resolved before merging.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/), such as `fix: handle empty input` or `feat: add a setting`.

## Setup

Requires Node.js 20 or later. Run `npm ci`, then `npm run dev`.

## Keep secrets out

Never commit API keys, passwords, certificates, `.env` files or build output.
