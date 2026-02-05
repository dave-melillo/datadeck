# Mission Control Reference

**Source:** https://x.com/pbteja1998/status/2017662163540971756
**Author:** Bhanu Teja P (@pbteja1998), Founder of SiteGPT
**Date:** January 31, 2026
**Engagement:** 3.4M views, 7.6K likes, 29K bookmarks, 813 retweets

---

## Overview

A viral guide on building a multi-agent AI system called "Mission Control" — 10 AI agents working together like a real team. Built on Clawdbot (now OpenClaw), an open-source AI agent framework.

---

## Key Insights

### The Problem He Solved
- No continuity in AI assistants
- Context from yesterday? Gone
- Research from last week? Lost in chat threads
- AI tools felt like search boxes, not teammates

### What He Wanted
- Agents that remember what they're working on
- Multiple agents with different skills working together
- Shared workspace where all context lives
- Ability to assign tasks and track progress
- **"AI to work like a team, not like a search box"**

### The Foundation: Clawdbot/OpenClaw
- Open-source AI agent framework
- Runs as a persistent daemon
- Connects Claude (or other models) to tools: file system, shell, web browsing, APIs
- Maintains persistent sessions (conversation history survives restarts)
- Routes messages (Telegram, Discord, Slack, etc.)

### Architecture Components

**Gateway:**
- Core process running 24/7
- Manages all active sessions
- Handles cron jobs (scheduled tasks)
- Routes messages between channels and sessions
- Provides WebSocket API for control

**Sessions:**
- Persistent conversations with context
- Each has: session key, conversation history, model, tools
- Sessions are independent — each has own history/memory
- Multiple agents = multiple sessions with different identities

---

## Why This Resonated (29K Bookmarks)

1. **Clear pain point:** Everyone's frustrated with AI amnesia
2. **Tangible solution:** "Team" metaphor is intuitive
3. **Replicable:** He showed how to build it, not just what it does
4. **Proof it works:** Running his own business with it

---

## Relevance to DataDeck Agent Kit

| Mission Control | X-Men System |
|-----------------|--------------|
| 10 agents | 7 agents (Gambit, Wolverine, Beast, etc.) |
| Clawdbot/OpenClaw | Moltbot |
| Gateway | Moltbot Gateway |
| Sessions | Moltbot sessions |
| Jarvis (main) | Gambit (main) |
| Specialists | Wolverine, Beast, Cyclops, etc. |

**We're building the same thing.** This validates our approach and shows market demand.

---

## Ideas to Steal

1. **Framing:** "AI agent squad" / team metaphor
2. **The pitch:** "Work like a team, not a search box"
3. **Content angle:** Full replication guide (this got 29K saves)
4. **Pain point emphasis:** Context/continuity, not just features

---

## Action Items

- [ ] Study full guide for techniques we might be missing
- [ ] Consider writing similar content for DataDeck
- [ ] Use "team not search box" in marketing copy
- [ ] Validate our architecture against his recommendations

---

*Saved for reference — February 5, 2026*
