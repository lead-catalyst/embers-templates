# Zero-Waste Clay Waterfall Triggered by Embers Qualified Signals

Stop paying Clay enrichment credits on non-ICP post likers (peers, students, recruiters). Let Embers qualify public LinkedIn engagement first and push only ICP-fit buyers (`lead.created`) into Clay keyed on `linkedin_urn`.

## Step-by-Step Setup

1. In Clay, open a dedicated table -> **Add Source** -> **Webhook** -> copy the receiving URL.
2. In Embers (**Solo plan and above**, workspace admin), open **Integrations -> Clay -> Set up**, paste the Clay URL, open **Lead filters (optional)** (`ICP matches only = true`, `Minimum score >= 65`), click **Add endpoint**, and click **Send test**.
3. Map these exact Embers payload fields:

| Column | Payload Path | Purpose |
| --- | --- | --- |
| **Row Key (Dedup)** | `data.lead.linkedin_urn` (fallback: `data.lead.id`) | LinkedIn's immutable member ID (survives profile slug changes) |
| **Profile** | `data.lead.name`, `title`, `company`, `company_domain`, `linkedin_url` | Core identity |
| **Qualification** | `data.lead.score`, `icp_confidence`, `icp_reason`, `top_signals` | 0–100 priority score & plain-English fit reason |
| **Trigger Context** | `data.engagement.recent[0].engagement_type`, `comment_text`, `post_author_name`, `post_url` | Signal evidence for personalized copy |
| **Existing Contact Gate** | `data.lead.contact.included`, `data.lead.contact.email`, `data.lead.contact.phone` | Skip paid enrichment when Embers already stored verified contact info |

## Conditional Waterfall Formulas (Save 40–70% Clay Credits)

- **Work Email Waterfall Run Condition:**
  ```text
  !{{data.lead.contact.included}} && {{data.lead.score}} >= 65
  ```
- **Claygent Deep Account Research Run Condition:**
  ```text
  {{data.lead.score}} >= 80
  ```
- **Downstream Routing:** Push enriched, verified rows straight into HeyReach, Smartlead, Instantly, or HubSpot (or connect those destinations natively inside Embers without Clay credits).

Full Embers Clay docs: [useembers.com/help/integrations/clay/](https://useembers.com/help/integrations/clay/)
