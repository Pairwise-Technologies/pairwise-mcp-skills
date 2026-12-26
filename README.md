# Pairwise MCP skills

Connect your AI assistant to Pairwise, then ask it about your hiring work in plain language.

Pairwise hosts an MCP server for its customers. This repo shows you how to connect your assistant to it. It also holds optional skills that help your assistant give better answers.

## Who it is for

Hiring managers, recruiters and delivery managers at companies that use Pairwise.

The Pairwise MCP server is available to Pairwise customers with a registered company account. Sign in with the same account you use for the Pairwise web app.

## What you can ask

Once connected, your assistant sees the same service requests (or jobs), candidates and evaluations (or interviews) that you see in Pairwise. Use whichever words your team uses. For example:

- "What needs my attention in Pairwise today?"
- "How is the Data Engineer request going?"
- "Who is in evaluation for that request? Summarize the two candidates in evaluation."
- "How many people have we interviewed for the Product Designer job?"
- "Show me new feedback from this week."
- "Find 5 more candidates for the Data Engineer request." (a paid search, described under Candidate search below)
- "Import the candidates in this spreadsheet into the Data Engineer request."

The assistant reports what is recorded in Pairwise: stages, dates, evaluations, and notes and ratings that people on your team wrote, with who wrote them. It does not score, rank, shortlist or screen candidates, and it does not recommend hiring or rejecting anyone. Your hiring team makes every decision.

To create or change anything else, use the Pairwise web app.

### Candidate search

Your assistant can search for new candidates for one service request and add them to its Sourcing stage in your Pairwise workspace. You write the criteria. Before it starts, it shows you the search description, how many candidates it will look for and the most it can cost, and it waits for your yes. Each candidate delivered who is not already on the service request costs 1 credit, including people already in Pairwise. It does not contact anyone. Your hiring team reviews the candidates.

### Candidate import

Your assistant can also add candidates you already have, such as a list or resumes you share with it, to a service request or to your company's candidates. It shows you who it will add and where, and waits for your yes. An import costs no credits. It does not change the profile of anyone who is already in Pairwise, and it does not contact anyone.

## Connect

Server URL: [https://mcp.pairwise.ai/mcp](https://mcp.pairwise.ai/mcp)

Every assistant connects the same way: add the server URL as a custom connector, then sign in with your Pairwise account when asked and approve access.

For step-by-step instructions for Claude, Claude Code, ChatGPT, Codex, Cursor, Grok and other assistants, see [pairwise.ai/mcp](https://pairwise.ai/mcp).

If your assistant does not offer custom connectors, your plan or your workspace admin may need to allow them.

### Check the connection

Ask your assistant: "Who am I signed in as on Pairwise?" It should answer with your email and your company.

## Skills

Skills are short instructions that teach your assistant how to work with Pairwise: which steps to take, which words to use, and how to link back to Pairwise pages. They are optional. Your assistant works without them.

| Skill | What it does |
|---|---|
| [pairwise-daily-briefing](skills/pairwise-daily-briefing/SKILL.md) | A short briefing on what needs your attention: new feedback and offers, and the progress of your open service requests. |
| [pairwise-delivery-client-roles-summary](skills/pairwise-delivery-client-roles-summary/SKILL.md) | For staffing and services teams: the open service requests for each client, their recent activity, and which roles have gone quiet, with an optional nudge message for recruiters. |
| [pairwise-mcp](skills/pairwise-mcp/SKILL.md) | The basics: Pairwise words, the order to look things up in, links back to Pairwise pages for every service request, candidate and evaluation, and how to import candidates you already have. |
| [pairwise-recruiting-candidate-sourcing](skills/pairwise-recruiting-candidate-sourcing/SKILL.md) | Search for new candidates for one service request and add them to its Sourcing stage: a clear description from your criteria, your yes before any credits are spent, and a link to every candidate added. |
| [pairwise-recruiting-pipeline-review](skills/pairwise-recruiting-pipeline-review/SKILL.md) | A status view of one service request: how many candidates are sourced, contacted, interested and in evaluation, and which evaluations wait for feedback. |

The Pairwise plugin for Claude includes all of them. For other assistants, copy the folders under [skills/](skills/). Each folder is one skill.

## Your data

Your assistant can read the hiring data you can see in Pairwise, including candidate information. When you confirm a candidate search, it sends your search description to Pairwise, and Pairwise adds the candidates it finds to your service request. When you confirm an import, it sends the candidate details you gave it to Pairwise. Follow your company's policy on AI tools. See the [Pairwise privacy policy](https://pairwise.ai/privacy).

To disconnect, remove the Pairwise connector from your assistant.

### People in candidate results

**Where the data comes from.** Candidates in Pairwise come from:

- Your company: people you import, resumes you upload, and your connected applicant tracking system.
- People who sign up or apply through Pairwise.
- Outside data providers. A candidate search gets its results from a people search provider. The provider collects them from publicly available professional profiles and from licensed data providers, including providers of contact details. Results include professional details, such as work history, education and skills, and an email address where one is available.

**Why Pairwise may hold it.** For candidate records in a customer's hiring process, the customer decides how the data is used, and Pairwise processes it for that customer under contract. For profiles from outside data providers, Pairwise relies on legitimate interests, under Article 6(1)(f) of the GDPR and the UK GDPR: helping hiring teams find people for relevant jobs.

**How to be removed.** If you are listed in Pairwise and do not want to be, email [support@pairwise.ai](mailto:support@pairwise.ai) with your name and the email address or profile link that is listed. You do not need a Pairwise account. Pairwise will delete your profile.

## Troubleshooting

- **The assistant says Pairwise is not connected, or asks you to sign in again.** Sign in again from your assistant. Sessions expire after a while.
- **"Your account is not eligible for MCP."** The server is available to Pairwise customers with a registered company account. Contact support if you think your account should have access.
- **"Permission denied" for a service request, job or candidate.** Your account cannot see it in the Pairwise web app either. Ask your company's Pairwise admin for access.
- **Anything else.** Email [support@pairwise.ai](mailto:support@pairwise.ai) with the name of your assistant, what you asked, and the error text.

## Contributing

Suggestions and fixes are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). To report a security issue, see [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE). Copyright (c) 2026 Pairwise.

The license covers the content of this repo only. It grants no rights to the Pairwise name or logo.
