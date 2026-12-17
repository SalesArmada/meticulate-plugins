# Meticulate for Claude

Meticulate is a B2B sales platform. This plugin connects Claude to your Meticulate workspace through Meticulate's
remote MCP server, so you can work with your prospecting data in conversation: find companies, people and (for
workspaces with Meticulate Industrials) industrial sites; organize people, company and site lists and Audiences;
manage Plays and Sequences; review outbound Drafts; enrich contact details; and check sending activity.

## Setup

In Claude Code, install it from this repository's marketplace:

```
/plugin install meticulate --marketplace SalesArmada/meticulate-plugins
```

Then sign in with your Meticulate account when Claude asks you to connect. You need an active
Meticulate workspace. Claude sees only the tools and data your workspace and role give you in the Meticulate app.

## How it works

The plugin adds one remote MCP server, `https://brain.meticulate.ai/new-mcp/mcp`, with four tools:

- `meticulate_api_search` lists the Meticulate tools your workspace has, with guidance on using them.
- `meticulate_api_details` returns one tool's description and input schema.
- `meticulate_api_read` runs a tool that only reads data.
- `meticulate_api_write` runs a tool that changes data. Claude asks before it changes anything or spends credits.

Some tools spend Meticulate credits (finding people, enriching contact details, paid site and people profiles). Claude
says what a call will spend, using the tool's quote where it has one, and asks for your approval first.

## Data

The plugin contains no code and stores nothing on your machine. Requests go to Meticulate's server, signed in with
OAuth as you, and are handled under Meticulate's privacy policy: https://meticulate.ai/privacy. Data you ask for is
read from your Meticulate workspace; changes you ask for are made there, as they would be in the app.

## Data sources and opt-outs

Meticulate's company and business-contact data (names, job titles, work emails and phone numbers) comes from public
sources and third-party data providers. We process it on the basis of legitimate interests in business-to-business
prospecting (GDPR Art. 6(1)(f)). Requests about personal data, including removal, can be sent to info@meticulate.ai.
For outreach sent through Meticulate, a recipient who replies asking to stop, for themselves or their whole company, is
automatically excluded from further outreach, and workspaces can add an unsubscribe link to every email.

## Support

https://meticulate.ai
