# Embers Workflow Templates (n8n, Clay, and OAuth MCP)

Production-ready, copy-paste workflow templates for [Embers](https://useembers.com/?utm_source=github&utm_medium=templates&utm_campaign=embers_templates) — turning public LinkedIn engagement (your posts, competitor audiences, and category keywords) into ICP-scored pipeline with **no LinkedIn login, cookies, or browser extension required to find leads**.

- **Try Embers free:** [Start with your first 2,000 engagers free (no card)](https://useembers.com/?utm_source=github&utm_medium=templates&utm_campaign=embers_templates)
- **Test any public post live (no signup):** [LinkedIn Post Buyer Finder](https://useembers.com/tools/linkedin-post-buyer-finder/?utm_source=github&utm_medium=templates&utm_campaign=embers_templates)
- **Remote OAuth MCP Server (41 tools, zero API keys):** `https://mcp.useembers.com/mcp` ([MCP setup guide](https://useembers.com/help/integrations/mcp/))

---

## Included Templates

| Folder / File | Stack | What It Does |
| --- | --- | --- |
| [`n8n/01-competitor-engager-to-slack-hubspot.json`](./n8n/01-competitor-engager-to-slack-hubspot.json) | n8n + Slack + HubSpot | Receives Embers `lead.created` webhooks, verifies Standard Webhooks HMAC-SHA256 (`whsec_`), filters hot ICP leads (`score >= 70`), posts a buyer card to Slack, and upserts HubSpot. |
| [`n8n/02-lead-and-company-change-radar-slack.json`](./n8n/02-lead-and-company-change-radar-slack.json) | n8n + Slack | Subscribes to Embers `lead.changed` (job changes, funding rounds, leadership hires, team hiring spikes) and posts instant expansion/renewal alerts to Slack. |
| [`n8n/03-exact-comment-intent-to-instantly.json`](./n8n/03-exact-comment-intent-to-instantly.json) | n8n + Instantly v2 | Verifies HMAC, filters strictly for exact-timestamp comments (`engaged_at_precision === "exact"` & `engagement_category === "comment"`), and pushes stored-email leads with verbatim comment context into an Instantly v2 campaign. |
| [`n8n/04-linkedin-signal-to-slack-approval-hubspot-heyreach.json`](./n8n/04-linkedin-signal-to-slack-approval-hubspot-heyreach.json) | `n8n-nodes-embers` + Slack + HubSpot + HeyReach | Flagship 21-node GTM workflow: verified `Embers Trigger` -> URN dedup & payload validation -> 3-tier ICP Switch (`>=80` Hot, `60-79` Warm, Non-ICP) -> AI signal-grounded opener draft -> interactive Slack approval (`Approve & Enroll` vs `Reject as Non-ICP`) -> HubSpot upsert + HeyReach enrollment + Embers `contacted` status or negative ICP feedback writeback. |
| [`clay/zero-waste-clay-waterfall.md`](./clay/zero-waste-clay-waterfall.md) | Clay | Key your Clay webhook table on `data.lead.linkedin_urn` and gate email waterfalls on `!data.lead.contact.included && data.lead.score >= 65` to cut wasted enrichment credits by 40–70%. |
| [`mcp/daily-pipeline-routine.md`](./mcp/daily-pipeline-routine.md) | Claude / Cursor / Codex (MCP) | Copy-paste 10-minute morning pipeline loop and Friday weekly signal review built on Embers' 41 OAuth MCP tools (`workspace_summary`, `today_queue`, `list_companies`, `write_opener`, `list_pending_approvals`, `list_comment_queue`, `profile_stats`, `content_strategy_brief`). |

---

## Quick Start

### 1. n8n Signed Webhooks (Solo Plan & Above)
1. Import any JSON file from [`n8n/`](./n8n/) into your n8n instance.
2. On self-hosted n8n, allow Node's built-in `crypto` module (`NODE_FUNCTION_ALLOW_BUILTIN=crypto`).
3. Activate the workflow and copy the **Production URL** (do not register the Test URL; an HTTP 404 pauses the endpoint).
4. In Embers, go to **Integrations -> Webhooks -> Add endpoint**, paste the Production URL, subscribe to `lead.created` (or `lead.changed`), and save the `whsec_` signing secret as `EMBERS_WEBHOOK_SECRET` in n8n.
5. Click **Send test** in Embers to confirm signature verification passes.

Full webhook reference: [useembers.com/help/integrations/n8n/](https://useembers.com/help/integrations/n8n/)

### 2. AI Assistant Setup via OAuth MCP (60 Seconds, Zero API Keys)
1. In Claude, Cursor, Codex, or any OAuth-capable MCP client, add remote MCP URL:
   ```text
   https://mcp.useembers.com/mcp
   ```
2. Leave OAuth Client ID and Client Secret blank and approve access in your browser.
3. Paste the prompts from [`mcp/daily-pipeline-routine.md`](./mcp/daily-pipeline-routine.md).

Full MCP docs: [useembers.com/agents/](https://useembers.com/agents/?utm_source=github&utm_medium=templates&utm_campaign=embers_templates)

---

## License

MIT — see [`LICENSE`](./LICENSE).
