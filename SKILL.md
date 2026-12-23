---
name: "call-summary"
description: "Use this when the user asks to summarize a finished external call for their team in Slack and log it to a Notion CRM card."
---

# Call summary

Turn a finished external call into a verified Notion CRM update and an editable Slack team summary draft.

## 1. Gather every source before drafting

Read the available sources for the relevant workspace before writing anything. If a source such as a CRM card or transcript is missing, note the gap and do not invent details.

- **Notion:** Find both the call notes/transcript page and the company's existing CRM card. Note existing contacts, stage, properties, and stale next steps.
- **Call recorder or transcript source:** Read both the AI summary, if one exists, and the full transcript from whichever recorder or transcript note was actually used. Reconcile any discrepancy between Notion, the AI summary, and the transcript (for example, misattributed speakers or numbers) using the transcript as ground truth.
- **Email (Gmail / inbox):** Check whether the user already sent a follow-up email after the call. If they did, align numbers and reference that thread in Slack instead of repeating asks as if they were new.
- **Slack (team channel, optional):** Check recent call summaries only when needed to stay consistent with the team's conventions.

## 2. Verify LinkedIn profiles for external contacts

- Look up the verified `linkedin.com/in/...` URL for every external attendee on the call (and any key contact on the CRM card whose LinkedIn is missing).
- Search the web first, then check LinkedIn in a signed-in browser if search comes up empty.
- Never guess or attach an unverified profile. If a profile genuinely cannot be verified, leave the name as plain text and note the gap.

## 3. Update the Notion CRM card

Update the CRM card (or hand off a complete structured brief to the workspace's CRM agent/owner):

- **Contacts:** Add or update attendees with name, role, email, phone, and verified LinkedIn URL.
- **Next steps:** Replace stale next steps with concrete post-call action items and owners.
- **History of interactions:** Add a dated entry at the top linking both the Notion call notes page and the call recorder or transcript note that was used, summarizing attendees, what the counterparty wants, commercial or partnership models, follow-up emails already sent, and open questions.
- **Properties & Call Log:** Update clearly supported properties without inventing deal stages, and link or fill the company name on the Call Log page.

## 4. Draft the team Slack summary

- Keep prose direct, concrete, and scannable: no em dashes, no en-dash or double-hyphen clause breaks, no empty openers or chitchat, and verified facts only.
- Always present the Slack summary as an editable draft for the user to review and send. Never post directly unless the user explicitly instructs the agent to post directly. A request to skip drafting is not permission to post.
- Choose markup for the surface that will display the draft:
  - If the agent's draft UI converts standard Markdown, format the editable draft card with `**bold**`, `- ` bullets, and `[label](url)`.
  - If formatting directly for Slack, use native Slack `mrkdwn`: `*bold*`, `<https://example.com|label>`, and `<@USER_ID>`.
- Structure the draft as follows:
  - **Title line:** Company or topic, plus the call date, for example `Company / Topic (call, Day DD Mon)`, in bold.
  - **Intro line:** Tag relevant teammates, name external attendees with hyperlinked LinkedIn URLs, and link the call notes and Notion card.
  - **2 to 3 short bold sections** with bullets covering what the counterparty wants, commercial or partnership structure, key specs, volumes, timelines, and any risks or competitive dynamics.
  - **Next steps:** Concrete action items tagging the specific owner, referencing any follow-up email thread the user already sent.
- Briefly flag any discrepancy caught across Notion, the call recorder or transcript, and sent email when presenting the draft.

## 5. Iterate on feedback

When the user confirms a reusable preference for format, depth, tagging, or CRM fields, save that preference only to a writable private copy of this skill. Never write call-specific details, handles, or CRM IDs into shared skill files.
