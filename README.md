# AI Personal Assistant (n8n)

A text-driven personal assistant built on **n8n**. You message a **Telegram** bot in plain language, and an orchestrator agent routes your request to the right specialist sub-agent — email, calendar, contacts, tasks, notes, or content — all backed by **Google Sheets**, **Gmail**, and **Google Calendar**, with an LLM via **OpenRouter**.

It's a small **multi-agent system**: one parent agent that delegates, and six focused sub-agents that each own one job.

---

## Architecture

```mermaid
flowchart TD
    U([Telegram message]) --> O[Personal Assistant<br/>orchestrator agent]
    O -->|emailAgent| E[Email Agent · Gmail]
    O -->|calendarAgent| C[Calendar Agent · Google Calendar]
    O -->|contactAgent| K[Contacts Agent · Sheets]
    O -->|taskAgent| T[Tasks Agent · Sheets]
    O -->|notesAgent| N[Notes Agent · Sheets]
    O -->|contentAgent| B[Content Agent · web research]
    O -->|Tavily| W[(Web search)]
    O -. memory .-> M[(Conversation memory)]

    K --> SH[(Google Sheet<br/>Contacts · Tasks · Notes)]
    T --> SH
    N --> SH
    E --> GM[(Gmail)]
    C --> CAL[(Google Calendar)]
```

The orchestrator looks up contact details before any action that needs an email/phone, then hands off to the relevant agent. A "Think" step and short conversation memory keep multi-step requests coherent.

---

## The agents

| Agent | Backend | What it does |
|-------|---------|--------------|
| **Personal Assistant** (orchestrator) | — | Reads your message and routes it to the right tool. Never writes content itself. |
| **Email Agent** | Gmail | Send, draft, reply to, read, and label emails (signed off as you). |
| **Calendar Agent** | Google Calendar | Create, fetch, update, and delete events (solo or with attendees). |
| **Contacts Agent** | Google Sheets | Look up, add, and update contacts. |
| **Tasks Agent** | Google Sheets | Capture, list, and update tasks & reminders. |
| **Notes Agent** | Google Sheets | Save and retrieve notes / journal entries. |
| **Content Agent** | Tavily + LLM | Research a topic and draft an HTML blog post. |

---

## Tech stack

- **n8n** — orchestration (self-hosted or cloud)
- **Telegram Bot API** — the interface
- **OpenRouter** — LLM for every agent (`google/gemini-2.5-flash-lite`, swappable)
- **Google Sheets** — data layer (Contacts / Tasks / Notes)
- **Gmail** + **Google Calendar** — actions
- **Tavily** — web search

---

## Quick start

1. Import the seven JSON files from [`workflows/`](workflows) into n8n.
2. Create the credentials (Telegram, OpenRouter, Google Sheets, Gmail, Google Calendar, Tavily).
3. Set up the Google Sheet (3 tabs) and replace the placeholders.
4. Re-link the sub-agent tool nodes in the orchestrator, then activate it.

👉 Full instructions: **[docs/SETUP.md](docs/SETUP.md)**

---

## Repository structure

```
ai-personal-assistant/
├── README.md
├── LICENSE
├── docs/
│   └── SETUP.md
└── workflows/
    ├── personal-assistant-orchestrator.json
    ├── email-agent.json
    ├── calendar-agent.json
    ├── contacts-agent.json
    ├── tasks-agent.json
    ├── notes-agent.json
    └── content-agent.json
```

---

## Credits

Inspired by the multi-agent assistant pattern that's popular in the n8n community. This version is reimplemented from scratch with my own agent prompts, a Google Sheets data layer (in place of a third-party database), and the **Tasks** and **Notes/Journal** agents added on top.

## Author

**Shashank Y K** — Generative AI & Automation Engineer
[Portfolio](https://shashank-yk.github.io/Portfolio-website/) · [GitHub](https://github.com/shashank-yk) · [LinkedIn](https://www.linkedin.com/in/shashank-yk)

## License

[MIT](LICENSE)
