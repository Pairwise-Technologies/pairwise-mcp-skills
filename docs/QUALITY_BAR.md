# QUALITY_BAR

A skill in this repo helps an AI assistant work with Pairwise for a Pairwise user. Someone who has never seen the skill should be able to follow it from the file alone: when to use it, what to gather, what steps to take, and what a good answer looks like.

Skills **report** what is recorded in the user's Pairwise workspace: facts, and notes and ratings that people recorded. They do not score, rank, shortlist or screen candidates, and they do not recommend hiring or rejecting anyone. The hiring team makes every decision.

## Completeness checklist

| Section | Required content |
|---|---|
| Frontmatter | name (matches the folder, follows docs/SKILL_NAMING.md) and description |
| Title + when to use | 1-2 lines: the skill name and the situation that triggers it |
| Inputs | What the user gives, or what the assistant must find first |
| Procedure | Numbered, concrete steps, each described by what it does, not by tool name |
| Output | What a good answer looks like, with links to the Pairwise pages it mentions |
| Worked synthetic example | One short example with fake names and placeholder IDs |
| Failure modes | What usually goes wrong, and what to do instead |
| Guardrails | The guardrail text below, word for word |
| Don'ts | Hard bans |

Target length: roughly 40-100 lines.

## Content rules

- User-facing only. Follow "What may go in this repo" in [CONTRIBUTING.md](../CONTRIBUTING.md#what-may-go-in-this-repo).
- No tool names, tool counts or parameters.
- No web addresses. Use the link that Pairwise returns, as the pairwise-mcp skill says.
- No fenced or monospace text. Describe a format in words, and show it in the worked example as a quote.
- Synthetic examples only. No real people, companies, IDs or links that contain real IDs.
- Use only what Pairwise returns. Never guess a candidate, rating, status or ID.
- To change something, the user goes to the Pairwise web app. The exceptions are a candidate search and a candidate import, which only add candidates. Each needs the user's explicit yes first. A skill never claims a change that Pairwise did not confirm.
- A step that spends credits needs the user's explicit yes first, with the most it can cost.
- No em-dashes.
- No example prompt or output may ask for or show a candidate score, ranking, shortlist, screening result, "fit" judgment, "best" or "strongest" pick, or hire or reject recommendation.
- Show each rating as given, with who recorded it. Never total, average or summarize ratings into a verdict.
- Order candidate lists by stage or date, and state the ordering.

## Guardrail text

Every SKILL.md includes this section:

> **Guardrails** (as a level 2 heading)
>
> - Report recorded facts and human ratings with attribution. Show each rating as given, with who recorded it. Never total or average ratings, or turn them into a verdict. Ordering by date, stage or days in stage is not ranking.
> - Never score, rank, shortlist, screen, judge a candidate's "fit", or recommend hiring or rejecting anyone. If asked, say the hiring team decides, and offer the recorded facts instead.
> - All hiring decisions belong to the hiring team.

## Landing bar

Do not merge a skill unless:

1. It passes the checklist above.
2. Someone has run it against the live Pairwise MCP server with a real account and checked the answer.
3. A Pairwise maintainer has reviewed it. A self-check by an AI assistant does not count as review.
