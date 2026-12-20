# iLoveUsers for GTM lead enrichment

Give your agent a LinkedIn profile URL to find a verified work email or a direct phone number. Give it a CSV or Excel file to fill missing contact details across a prospect list.

The iLoveUsers skill helps B2B sales and go-to-market teams check the cost first, skip duplicates and keep the original spreadsheet intact.

[View on skills.sh](https://www.skills.sh/qkitnp/iloveusers-skills/iloveusers-gtm-lead-enrichment) · [Read the skill](skills/iloveusers-gtm-lead-enrichment/SKILL.md) · [Connect your agent](https://iloveusers.com/agents)

## Install

```sh
npx skills add qKitNp/iloveusers-skills --skill iloveusers-gtm-lead-enrichment
```

Choose your agent when prompted. Start a new session and ask this first.

> Check my iLoveUsers balance. If I’m not connected, show me how to sign in. Don’t run any lookups.

The skill can help you plan a spreadsheet job right away. Live lookups require a one-time connection to [iLoveUsers](https://iloveusers.com/agents) and prepaid credits. Approve sign-in in your browser. Checking your balance is free, even if you have zero credits.

<details>
<summary>Connect manually in OpenCode, Claude Code or Codex</summary>

If you already added the server, skip the add command. If you already signed in, skip setup entirely.

For OpenCode v2, run these commands in your project folder.

```sh
opencode mcp add iloveusers --url https://iloveusers.com/mcp
opencode mcp auth iloveusers
opencode mcp list
```

For Claude Code, run `claude mcp add --transport http iloveusers https://iloveusers.com/mcp`, then select iLoveUsers in `/mcp` to sign in.

For Codex, run `codex mcp add iloveusers --url https://iloveusers.com/mcp`. If sign-in doesn't start, run `codex mcp login iloveusers`.

For other clients, use `https://iloveusers.com/mcp` with Streamable HTTP. Reopen the agent if the new connection doesn't appear, then check your balance.

</details>

## Try it on a lead list

Attach a spreadsheet and ask for a quote first.

> My Excel file has LinkedIn URLs. Count the missing work emails and mobile numbers across the whole Leads tab. Show me the maximum cost after removing duplicate lookups. Wait for my approval.

Once the scope and price look right, ask the agent to fill the file.

> Fill those blanks within the approved budget. Keep existing values, formulas and other tabs unchanged. Save a new copy and tell me how many cells you filled and what I spent.

## More sales prospecting tasks

| Task | What to ask |
| --- | --- |
| LinkedIn email finder | Find the verified work email for this LinkedIn profile. Leave it blank if there’s no match. |
| Direct phone lookup | Find this person’s mobile number or direct dial. Skip company switchboards. |
| B2B lead generation | Find up to three decision-makers with work emails at each of these company domains. |
| Email verification | Check these addresses for deliverability. Show risky and catch-all addresses separately. |
| Reverse email lookup | Find names, job titles, companies and LinkedIn profiles for these email addresses. |
| CSV enrichment | Use the names and company domains in my CSV to fill missing work emails. |

## What it costs

Installation, account checks and estimates are free. Lookups use [prepaid iLoveUsers credits](https://iloveusers.com/pricing). Misses and malformed inputs are free. Email verification costs 3 credits per verdict, even when a mailbox is undeliverable. Ask the agent for a current quote before running a list.

Use contact data only for legitimate B2B work. The skill gives your agent instructions to read spreadsheets locally, submit only the fields needed for each lookup and leave missing results blank. It does not send outreach.
