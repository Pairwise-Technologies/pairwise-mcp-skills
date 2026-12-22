# Contributing

Thanks for helping. Anyone can open an issue or a pull request. Pairwise maintainers review and merge every change.

## Good contributions

- Fixes to the connection steps, for example when an assistant changes its settings screens.
- Steps for an assistant that is not listed yet, after you have connected it yourself.
- Improvements to a skill, or a new skill, checked against [docs/QUALITY_BAR.md](docs/QUALITY_BAR.md).

## How to contribute

1. Open an issue first for anything larger than a small fix, so we can agree on the approach.
2. Keep each pull request small: one fix, or one skill.
3. Follow the [repo rules](#repo-rules) below. They apply to people and AI agents alike.
4. Use synthetic examples only. Never include real candidate, company or account data.

## Repo rules

This repo is public. It tells Pairwise customers how to connect an AI assistant to the hosted Pairwise MCP server, and it holds Agent Skills for using that server. It does not contain or run the server.

### Layout

```
skills/<skill-name>/SKILL.md
```

One folder per skill, one `SKILL.md` per folder. Each `SKILL.md` starts with YAML frontmatter:

```yaml
---
name: <skill-name>        # must match the folder name
description: "<what it does and when to use it>"
---
```

Do not create `.cursor/skills` or `.claude/skills` duplicates.

### Naming

Every skill name starts with `pairwise-`, then a group (`recruiting`, `interviewing`, `delivery`, `domain`) unless the skill is a basic every user needs. See `docs/SKILL_NAMING.md`.

### What may go in this repo

User-facing content only: how to connect, what users can ask, and skills that help an assistant use Pairwise.

Never add:

- How the server works inside: authentication, authorization, tokens, scopes, permission rules, rate limits, hosting or infrastructure.
- Known bugs, weaknesses or security issues. Report those privately (see [Security](#security)).
- Steps for running the server locally, or links to internal docs, tickets or channels.
- Tool names, tool counts or tool parameters. Skills describe each step by what it does ("get the pipeline summary"), so they keep working when tools change.
- Anything that scores, ranks, shortlists or screens candidates, judges "fit", picks the "best" or "strongest" candidates, or recommends hiring or rejecting. This includes example prompts. Skills report recorded facts and human-recorded notes and ratings, with who recorded them. Never total or average ratings. Ordering by date, stage or days in stage is fine. The hiring team makes every decision.
- Real data: candidate names, emails, company names, IDs, or links that contain real IDs. Use synthetic examples and placeholders.

### Style

- Plain, short sentences. Second person ("you") in the README.
- Product words: Pairwise customers use two sets of words for the same things. Staffing and professional services firms say **service request** and **evaluation**. Companies hiring for themselves say **job** and **interview**. Both are correct. Write services wording by default, and make skills follow the user's wording (see the vocabulary in `skills/pairwise-mcp/SKILL.md`).
- Other product words: **pipeline**, **stage**.
- No em-dashes. Use commas, periods, colons or hyphens.

### Changes

- One skill per PR. Check it against `docs/QUALITY_BAR.md` before you open the PR.
- Every `SKILL.md` carries the guardrail section (see `docs/QUALITY_BAR.md`).
- Add each new skill to the **Skills** section of `README.md`.
- Pairwise maintainers review every PR (`.github/CODEOWNERS`).
- PR descriptions and commit messages are public. Follow [Pull request descriptions](#pull-request-descriptions).

## Pull request descriptions

Everything in this repo is public, including pull request descriptions and commit messages. Use these sections:

- **Summary:** what the change does, in 1-2 sentences.
- **What changed:** the files or sections changed.
- **Why:** the reasons for the main choices, in product terms.
- **How to check:** steps any reader can repeat, for example `claude plugin validate .` or following a setup section.

Leave out anything a reader outside Pairwise cannot check or should not see: account details, real counts or names from Pairwise data, internal links, and private discussions.

## Security

Do not report security issues in a public issue or pull request. See [SECURITY.md](SECURITY.md).

## License

By contributing, you agree that your contribution is licensed under the [MIT License](LICENSE).
