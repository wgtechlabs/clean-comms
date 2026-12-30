# Contributing to Clean Comms

Thank you for helping make agent communication shorter, clearer, and more natural.

## Before you start

- Read [AGENTS.md](AGENTS.md) and the canonical [Clean Comms skill](skills/clean-comms/SKILL.md).
- Search existing [issues](https://github.com/wgtechlabs/clean-comms/issues) and pull requests. Open an issue for a substantial behavior change before implementation so scope can be agreed.
- Keep the skill generic: no owner-specific names, products, or language defaults. Include a short failing and improved example if you change communication behavior.

## Contribution workflow

1. Fork or clone the repository and create a short-lived branch from `dev`.
2. Make a focused change; keep the skill folder and frontmatter name `clean-comms` stable.
3. Inspect the diff, run `git diff --check`, confirm relative Markdown links resolve, and verify that examples agree with the skill rules. There is no application build or automated test suite.
4. Open a pull request targeting `dev` with the problem, change, and validation results. Address review findings and wait for maintainer approval. Do not push routine changes directly to `dev` or `main`.
5. A maintainer promotes `dev` to `main` when authorized. The main-branch release workflow applies the version-bumping commit types; do not create manual tags or edit released changelog entries.

## Commit classification

Follow [Clean Commit](https://github.com/wgtechlabs/clean-commit): `<emoji> <type>: <description>` using lowercase, present-tense descriptions with no final period.

Everything under `skills/` is functional agent behavior, not ordinary docs. Use a functional commit type for those changes. Standalone changes to root `AGENTS.md`, `README.md`, `LICENSE`, and `CONTRIBUTING.md` use `📖 docs`. The release workflow generates `CHANGELOG.md`; do not edit it manually.

- `🔧 update: improve quick status replies` — changes existing behavior (patch release).
- `📦 new: add a new communication capability` — adds behavior (minor release).
- `📖 docs: fix a readme typo` — explanatory documentation only, no behavior or rule change.

If one change includes skill instructions and corresponding README examples, use a functional classification for the complete change. See [repository instructions](AGENTS.md) for the canonical rules.

## Scope and license

Avoid new dependencies, plugin manifests, or release tooling unless requested by a maintainer. Do not submit credentials, private messages, or personal information. Contributions are licensed under the existing [MIT License](LICENSE).
