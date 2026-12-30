# Clean Comms

![Clean Comms banner — Few, short messages for any AI agent](<https://ghrb.waren.build/render/banner?header=Clean+Comms&subheader=Few%2C+short+messages+for+any+AI+agent&bg=1C2430-3D5A73&color=FFFFFF&subheadercolor=E4EEF6&headerfont=DM+Sans&subheaderfont=Inter&support=true&watermarkpos=bottom-right>)
<!-- Created with GitHub Repo Banner by Waren Gonzaga: https://ghrb.waren.build -->

[![License: MIT](https://img.shields.io/badge/license-MIT-3D5A73)](LICENSE)

**Clean Comms** is a generic skill that teaches an AI agent to talk to its user in short, clear messages.

It is for anyone whose agent can load an Agent Skills folder. Talking to the agent should feel like chatting with a person. The agent sends few, natural messages and keeps only the information needed. It adds detail when the user asks or when omitting it would matter.

The skill covers messages that a person reads or hears. Agent-to-agent handoffs that no person reads or hears are out of scope, so those can carry full context.

You can pair it with [Clean Vibes](https://github.com/wgtechlabs/clean-vibes) when you also want warmth and a small emoji set in chat with the person who runs the agent. Clean Vibes is optional. It does not change this skill. Clean Comms still uses no emoji.

[Skill rules](skills/clean-comms/SKILL.md) · [Repository instructions](AGENTS.md)

## ✨ Features

- **Short by default.** A reply is one short sentence or two lines if needed. The answer comes first.
- **One message per update.** The agent writes for a result, a decision you must make, or a blocker. It does not narrate progress.
- **No extra information.** It cuts filler, recaps, routine offers, and unrequested options in chat and voice.
- **Plain detail when you ask.** Give more detail when asked or when leaving it out would materially change the answer.
- **Your language and register.** The agent matches how you write, including mixed language, without making the reply longer.

## 🚀 Getting Started

You need an agent host that loads a skill from a folder containing `SKILL.md`. This repository has no package to install and no plugin manifest, so there is no marketplace command.

1. Copy `skills/clean-comms/` into the skills directory your host already uses.
2. Start a new session so the host loads the skill. Its name is `clean-comms`.

### Codex

Codex discovers project skills from `.agents/skills/`. Copy `skills/clean-comms/` to `.agents/skills/clean-comms/` in your project, then start a new Codex session. The included `SKILL.md` uses the required `name` and `description` metadata. See [OpenAI's Codex skill guidance](https://developers.openai.com/blog/skills-agents-sdk).

Ask a short status question. The first useful result is a one- or two-line answer, with the result in the first line.

## 📖 Usage

After the skill is loaded, a normal update stays short. The skill's own example of a finished update is:

```text
Button renamed. Tests passed.
```

That sample shows the reply shape. It is not a test result from this repository. The agent does not first send "On it." and then recap the same work.

A quick status answer is just the current state and any important blocker:

```text
CI green. Review pending.
```

It does not recap the work or routinely offer more details.

A long message is for an explicit request, such as "explain" or "detailed", or for a full document. Keep essential qualifications with the answer even when no detail is requested. Otherwise, stay short. The same limit applies in every language.

A finished update carries one short proof, such as a check result or a link. The agent does not say "done" without it. If it could not verify the result, it names the next check.

When something breaks, the agent adds a little more in the same message: what broke, the cause if known, and the next step. It includes the key error line only when you need it to act.

### What the agent leaves out

The agent does not restate your request. It leaves out logs, tool names, and side facts unless you need them to act. In chat it does not add headers, tables, or a list longer than three short bullets unless you ask.

## 📚 Documentation

- [clean-comms skill](skills/clean-comms/SKILL.md): the rules, limits, and good and bad examples.
- [Repository instructions](AGENTS.md): how to change this repository without widening its scope.
- [Clean Vibes](https://github.com/wgtechlabs/clean-vibes): an optional pair for warmth and a small emoji set in that chat. Clean Comms stays free of emoji.

GitHub Actions creates releases from `main` with [Release Build Flow Action](https://github.com/wgtechlabs/release-build-flow-action).

## 🛠️ Development

There is no application build and no automated test suite.

For a documentation or skill change:

1. Inspect the diff and run `git diff --check`.
2. Check that relative Markdown links resolve.
3. Check that the frontmatter `name` in `skills/clean-comms/SKILL.md` is `clean-comms`.

[AGENTS.md](AGENTS.md) is the full contributor checklist.

## 🤝 Contributing

Documentation and skill fixes are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md) before you open a pull request.

- Create a short-lived branch from `dev`.
- Open the pull request against `dev`.
- Do not push directly to `dev` or `main` for routine changes.
- Promote `dev` to `main` only when a maintainer has authorized it.
- Use [Clean Commit](https://github.com/wgtechlabs/clean-commit) messages: `<emoji> <type>: <description>`, in lowercase present tense, with no final period. Everything under `skills/` is functional behavior; use a version-bumping type when changing it. Standalone root documentation changes use `docs`.

Keep the skill generic. Do not add a plugin manifest, release workflow, or sync script unless a maintainer asks for it.

## 🐛 Issues & Support

Search [existing issues](https://github.com/wgtechlabs/clean-comms/issues) before you open a [new issue](https://github.com/wgtechlabs/clean-comms/issues/new).

For a skill question, include the behavior you expected and a short example of the message. Do not include credentials, private logs, or other secrets.

This repository has no separate security-reporting policy and no private support address.

## 📄 License

Clean Comms is licensed under the [MIT License](LICENSE).

Copyright (c) 2026 WG Technology Labs.

## 👥 Authors & Contributors

Created by **[Waren Gonzaga](https://github.com/warengonzaga)** under **[WG Technology Labs](https://github.com/wgtechlabs)**, with contributions from the [community](https://github.com/wgtechlabs/clean-comms/graphs/contributors).
