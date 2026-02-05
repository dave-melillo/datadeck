# DataDeck Agent Kit 🃏

Everything you need to set up a personal AI assistant powered by Moltbot.

## What's This?

The Agent Kit makes it easy to deploy a personal AI that:
- Lives in apps you already use (Telegram, WhatsApp, iMessage)
- Knows your life (schedule, preferences, people)
- Helps proactively (not just when you ask)
- Is yours (self-hosted, your data, no vendor lock-in)

## Quick Start

*Coming soon: Setup wizard*

For now, see `REFERENCE-IMPLEMENTATION.md` for a detailed walkthrough.

## Persona Templates

Choose a starting personality for your agent:

| Persona | Best For |
|---------|----------|
| [Family Manager](templates/personas/family-manager/) | Parents juggling kids, activities, appointments |
| [Small Business](templates/personas/small-business/) | Entrepreneurs, freelancers, side hustlers |
| [Personal Assistant](templates/personas/personal-assistant/) | General life organization |

Each persona includes:
- `SOUL.md` — Personality and behavior
- `USER.md` — Profile template to fill in

## Files

```
agent-kit/
├── README.md                    # You're here
├── REFERENCE-IMPLEMENTATION.md  # Dave's "Gambit" setup documented
├── PRD.md                       # Product requirements (coming soon)
└── templates/
    ├── base/                    # Core workspace files
    │   ├── AGENTS.md
    │   ├── HEARTBEAT.md
    │   └── MEMORY.md
    └── personas/                # Personality templates
        ├── family-manager/
        ├── small-business/
        └── personal-assistant/
```

## The Value Proposition

**For regular people:** You get a personal assistant that actually knows your life — not a generic chatbot. It reminds you about things before you forget, notices when something needs attention, and works in the apps you already use.

**For service providers:** Tools to quickly deploy customized AI assistants for clients. Persona templates, setup automation, and a proven architecture.

## Requirements

- Moltbot (open source, MIT licensed)
- Anthropic API access (or Claude subscription)
- A place to run it (VPS, home server, or local machine)
- A messaging channel (Telegram recommended for simplicity)

## Learn More

- [Moltbot Documentation](https://docs.molt.bot)
- [Reference Implementation](REFERENCE-IMPLEMENTATION.md)
- [DataDeck Services](../offerings/)

---

*Built with ❤️ by DataDeck*
