# Embers OAuth MCP Daily & Weekly Pipeline Routines

Connect Claude, Cursor, Codex, or any OAuth MCP client to Embers in 60 seconds with **zero API keys**:

- **Remote MCP URL:** `https://mcp.useembers.com/mcp`
- **OAuth Client ID / Secret:** Leave blank (Dynamic Client Registration handles it automatically)
- **Safety guarantee:** No MCP tool sends or edits a LinkedIn message directly. Approval tools (`approve_outreach_draft`, `approve_comment`) show you the exact words first and act only after you say yes.

---

## 1. 10-Minute Morning Pipeline Routine

```text
Run my 10-minute Embers morning pipeline routine:

1. Call `workspace_summary` and `today_queue` to show my top 10 ICP buyers who engaged in the last 48 hours, ranked by score, with the exact post or comment that surfaced each person.
2. Call `list_companies` to highlight any company where 2+ people engaged this week (multi-threaded account lift).
3. For my top 5 uncontacted leads (score >= 75), call `get_lead` and `write_opener` to save a concise, signal-specific opener draft referencing what they actually commented on or reacted to (never a generic pitch).
4. If Outreach is enabled, call `list_pending_approvals` and `list_inbox_threads` (unreplied only) and summarize what needs my approval or reply — do NOT approve or enroll anyone until I explicitly say yes to the exact words.
5. If Commenting Agent is enabled, call `list_comment_queue` (waiting for review) and show me the top 5 buyer posts with their drafted comments so I can approve, redraft, or skip them one by one.
```

---

## 2. Weekly Friday Signal & Content Review

```text
Run my weekly Embers signal review:

1. Call `profile_stats` (last 30 days) and `list_sources` to rank which watched competitor and creator profiles brought the highest ratio of ICP engagers vs. noise, and flag any watched profile with zero ICP leads so I can swap it.
2. Call `content_strategy_brief` to pull the exact pains, questions, and objections ICP buyers wrote in comments over the last 90 days, and propose 3 LinkedIn post angles grounded strictly in those verbatim quotes.
3. Call `campaign_results` (if Outreach is on) and `comment_performance` (if Commenting is on) to summarize acceptance, reply, and lead-generation rates for the week.
```

---

Full 41-tool MCP documentation: [useembers.com/help/integrations/mcp/](https://useembers.com/help/integrations/mcp/)
