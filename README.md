# Call summary skill

This skill turns a finished external call into a Notion CRM update and a Slack team summary. It reconciles call notes, transcripts, and any follow-up email the user already sent, then presents the Slack post as an editable draft for human review.

## What it does

When the user asks to summarize a finished external call, the agent:

1. Reads Notion call notes and the company CRM card, the call recorder summary and full transcript, the inbox for a sent follow-up, and recent Slack summaries when needed.
2. Verifies LinkedIn profile URLs for external attendees and key CRM contacts.
3. Updates the CRM card (or hands a structured brief to the CRM owner) with contacts, next steps, interaction history, and clearly supported properties.
4. Drafts a Slack team summary for the user to review and send.
5. Updates this skill when the user corrects format, depth, tagging, or CRM fields.

The transcript is the source of truth when Notion, the recorder summary, and the transcript disagree.

## Supported tools and integrations

- **Notion:** call notes or transcript pages, company CRM cards, contacts, properties, and Call Log pages.
- **Granola or any transcript source:** AI summary plus the full transcript.
- **Gmail or another inbox:** sent follow-up emails after the call.
- **Slack:** team channel conventions and the editable summary draft.
- **Web and LinkedIn lookup:** verified `linkedin.com/in/...` URLs. Search the web first, then a signed-in LinkedIn session if search finds nothing.

## Install and use

1. Copy `SKILL.md` into your AI agent skill library. A common layout is a folder named `call-summary` that contains `SKILL.md`.
2. Point the agent at that skill library, or follow your agent's documented skill install path.
3. Ask the agent to summarize a finished external call for the team in Slack and log it to the Notion CRM card.
4. Review the Slack draft, then send it yourself unless you explicitly tell the agent to post.

The agent needs access to the Notion workspace, the call transcript source, the inbox, Slack, and web search (plus a signed-in LinkedIn session when search is not enough).

## Customize for a workspace

Edit `SKILL.md` to match local conventions:

- **Default Slack channel:** name the channel where call summaries usually go, and keep the draft-first rule unless the user asks to skip drafting.
- **CRM database conventions:** map contact fields, next-step fields, interaction history, deal properties, and Call Log linking to the databases and property names that workspace actually uses.
- **House writing-style rules:** add optional rules for tone, section titles, tagging, and how much detail belongs in the Slack draft.

Keep workspace-specific channel names, database IDs, and teammate handles in your private copy of the skill. Do not commit them to this repository.

## License

This project is released under the MIT License. See [LICENSE](LICENSE).
