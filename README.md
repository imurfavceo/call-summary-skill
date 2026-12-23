# Call summary skill

This skill turns a finished external call into a Notion CRM update and a Slack team summary. It reconciles call notes, transcripts, and any follow-up email the user already sent, then presents the Slack post as an editable draft for human review.

## What it does

When the user asks to summarize a finished external call, the agent:

1. Reads Notion call notes and the company CRM card, the call recorder summary and full transcript, and the inbox for a sent follow-up. Recent Slack summaries are optional when needed for team conventions.
2. Verifies LinkedIn profile URLs for external attendees and key CRM contacts.
3. Updates the CRM card (or hands a structured brief to the CRM owner) with contacts, next steps, interaction history, and clearly supported properties.
4. Drafts a Slack team summary for the user to review. The agent posts only when the user explicitly instructs it to post directly.
5. Saves confirmed, reusable preferences to a writable private copy of the skill. Call-specific details, handles, and CRM IDs stay out of shared skill files.

The transcript is the source of truth when Notion, the recorder summary, and the transcript disagree. If a source such as a CRM card or transcript is missing, the agent notes the gap and does not invent details.

## Supported tools and integrations

- **Notion:** call notes or transcript pages, company CRM cards, contacts, properties, and Call Log pages.
- **Call recorder or any transcript source:** AI summary plus the full transcript. Link whichever recorder or transcript note was actually used.
- **Gmail or another inbox:** sent follow-up emails after the call.
- **Slack:** optional recent channel history, plus the editable summary draft.
- **Web and LinkedIn lookup:** verified `linkedin.com/in/...` URLs. Search the web first, then a signed-in LinkedIn session if search finds nothing.

## Install and use

1. Copy `SKILL.md` into your AI agent skill library. A common layout is a folder named `call-summary` that contains `SKILL.md`.
2. Point the agent at that skill library, or follow your agent's documented skill install path.
3. Ask the agent to summarize a finished external call for the team in Slack and log it to the Notion CRM card.
4. Review the Slack draft, then send it yourself. The agent never posts directly unless you explicitly instruct it to post directly. Asking it to skip drafting is not permission to post.

The agent needs access to the Notion workspace, the call transcript source, the inbox, Slack, and web search (plus a signed-in LinkedIn session when search is not enough).

Format the editable draft in standard Markdown (`**bold**`, `- ` bullets, `[label](url)`) when the agent draft UI converts that markup. Use native Slack `mrkdwn` (`*bold*`, `<https://example.com|label>`, `<@USER_ID>`) when formatting directly for Slack.

## Customize for a workspace

Keep a writable private copy of `SKILL.md` for local conventions:

- **Default Slack channel:** name the channel where call summaries usually go, and keep the draft-first rule. Posting still requires an explicit instruction to post directly.
- **CRM database conventions:** map contact fields, next-step fields, interaction history, deal properties, and Call Log linking to the databases and property names that workspace actually uses.
- **House writing-style rules:** add optional rules for tone, section titles, tagging, and how much detail belongs in the Slack draft.
- **Confirmed preferences only:** save a preference after the user confirms it is reusable. Do not copy one-off call details into the skill.

Keep workspace-specific channel names, database IDs, teammate handles, and CRM IDs in that private copy. Do not commit them to this repository or write them into shared skill files.

## License

This project is released under the MIT License. See [LICENSE](LICENSE).
