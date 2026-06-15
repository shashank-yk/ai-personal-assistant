# Setup Guide

Get the AI Personal Assistant running in your own n8n instance.

---

## 1. Prerequisites

- An **n8n** instance (self-hosted or cloud).
- A **Telegram bot** token from [@BotFather](https://t.me/BotFather).
- An **OpenRouter** API key — [openrouter.ai](https://openrouter.ai).
- A **Google account** (Sheets, Gmail, Calendar).
- A **Tavily** API key — [tavily.com](https://tavily.com) (for web search / content research).

---

## 2. Credentials to create in n8n

| Credential type | Used by |
|-----------------|---------|
| **Telegram API** | orchestrator |
| **OpenRouter API** | every agent's chat model |
| **Google Sheets OAuth2** | contacts, tasks, notes |
| **Gmail OAuth2** | email agent |
| **Google Calendar OAuth2** | calendar agent |

> The Tavily key isn't an n8n credential here — it's set directly in the Tavily nodes (see step 4).

---

## 3. Set up the Google Sheet

Create one Google Sheet with **three tabs** (header row exactly as shown):

**`Contacts`**
```
name | email | phone | notes
```

**`Tasks`**
```
task | dueDate | priority | status | notes
```

**`Notes`**
```
timestamp | category | note
```

Copy the Sheet ID from its URL: `https://docs.google.com/spreadsheets/d/`**`THIS_IS_THE_ID`**`/edit`

---

## 4. Replace the placeholders

| Placeholder | Where | Replace with |
|-------------|-------|--------------|
| `YOUR_ASSISTANT_SHEET_ID` | contacts / tasks / notes agents | Your Google Sheet ID. |
| `YOUR_CALENDAR_ID` | calendar agent | Your calendar (usually your Google email). |
| `YOUR_TAVILY_API_KEY` | orchestrator + content agent (Tavily node body) | Your Tavily API key. |

---

## 5. Import & link the workflows

1. Import all **seven** JSON files from `workflows/`.
2. Open **`personal-assistant-orchestrator`**. Its six sub-agent tool nodes (`emailAgent`, `calendarAgent`, `contactAgent`, `taskAgent`, `notesAgent`, `contentAgent`) have `workflowId` set to `REPLACE_AFTER_IMPORT` — open each and select the matching imported sub-workflow from the dropdown.
3. Attach the OpenRouter chat-model credential to each agent (one per workflow).

---

## 6. Choose your LLM (optional)

Every agent uses `google/gemini-2.5-flash-lite`. To change it, edit the model on each **OpenRouter Chat Model** node.

---

## 7. Activate & test

Activate the **orchestrator** workflow (the sub-agents run when called). Then message your bot:

| Message | Result |
|---------|--------|
| `Add a task to call the bank tomorrow, high priority` | Row added to the `Tasks` tab. |
| `Note: idea for a new automation video about lead gen` | Row added to the `Notes` tab. |
| `Schedule a meeting with Priya Friday 4-5pm` | Calendar event created. |
| `Draft an email to Ramesh about the project update` | Looks up Ramesh in Contacts, drafts the email. |
| `What's on my calendar today?` | Reads today's events. |

---

## Troubleshooting

- **Sub-agent "not found" / tool does nothing** → re-link the tool nodes in the orchestrator (step 5.2).
- **401 on an agent** → its OpenRouter credential isn't attached.
- **Sheet errors** → tab names must be exactly `Contacts` / `Tasks` / `Notes` with the header rows above.
- **Web search fails** → replace `YOUR_TAVILY_API_KEY` in both Tavily nodes.
- **Wrong relative dates** → set your n8n instance timezone (Settings → timezone).
