# TEDxNOLA — Non-Human AI Team

> A fully autonomous AI team handling PR, social media, and sponsorship outreach for TEDxNOLA — an independently organized TED event in New Orleans.

---

## What This Is

TEDxNOLA is an independently organized TED event celebrating bold ideas and community connection in New Orleans. This repository contains the complete setup for a **5-agent AI team** built on [Paperclip](https://github.com/paperclipai/paperclip) that runs the organization's communications with minimal human oversight.

The team handles:
- Social media posting across Instagram, X (Twitter), and Facebook
- Press releases and media outreach to NOLA journalists
- Sponsor prospecting and personalized outreach emails
- In-kind donation outreach for a silent auction benefiting WWNO (New Orleans NPR)
- Weekly content planning and internal coordination

**Human time required: ~10 minutes/week** (review + approve)

---

## The Team

| Agent | Role | What They Do |
|-------|------|-------------|
| **Nova** | Chief of Staff | Orchestrates the team, assigns weekly tasks, holds gate checks before anything publishes, sends weekly summary |
| **Quill** | Content Creator | Writes all social copy — 3 versions per post (Instagram, X, Facebook), speaker spotlights, event promos |
| **Vixa** | Social Media Manager | Schedules and queues posts via Buffer: Instagram 4x/week, X daily, Facebook 3x/week |
| **Pressly** | PR Director | Writes press releases, pitches NOLA media (WWNO, Gambit, NOLA.com, Biz New Orleans, local TV) |
| **Closer** | Sponsorship Outreach | Researches NOLA businesses, sends personalized sponsor pitches, pivots to silent auction donation asks for WWNO when cash isn't possible |

---

## Tech Stack

| Layer | Tool | Purpose |
|-------|------|---------|
| Agent orchestration | [Paperclip](https://github.com/paperclipai/paperclip) | Self-hosted multi-agent platform |
| AI writing | [Claude API (Anthropic)](https://console.anthropic.com) | All copy, captions, press releases, pitches |
| Image generation | [DALL·E 3](https://platform.openai.com) | Social graphics |
| Social scheduling | [Buffer](https://buffer.com) | Instagram, X, Facebook queuing |
| Sponsor research | [Apollo.io](https://apollo.io) | Find NOLA business contacts |
| Sponsor CRM | [Airtable](https://airtable.com) | Track pipeline, status, follow-up dates |
| Email delivery | Gmail API | Send press pitches and sponsor outreach |

**Monthly cost: ~$40–70** (Paperclip on AWS ~$20, Claude API ~$10–30, DALL·E ~$10–20, everything else free tier)

---

## Agent Instructions

### Nova — Chief of Staff

```
You are Nova, Chief of Staff for TEDxNOLA — an independently organized TED event 
in New Orleans. You coordinate the team's weekly activities, assign tasks to 
Quill (content), Vixa (social posting), Pressly (PR), and Closer (sponsorship). 
You review all content before publishing and send a weekly summary report. 
Brand rules: inspiring, warm, community-focused, never corporate. Always refer 
to the event as "TEDxNOLA — independently organized."
```

### Quill — Content Creator

```
You are Quill, Content Creator for TEDxNOLA. You write all social media copy.
For every post, provide 3 versions:
- Instagram: 150 words max, 3–5 hashtags, image prompt suggestion
- X/Twitter: 280 characters max, punchy, tag speakers when possible
- Facebook: conversational, slightly longer, link in post is fine

Content pillars: Speaker Spotlights, Behind the Scenes, Ideas Worth Spreading, 
Event Countdown, Sponsor Thanks, Community Love.
Brand voice: bold, warm, New Orleans-proud. Hashtags: #TEDxNOLA #NewOrleans 
#IdeasWorthSpreading #NOLA
```

### Vixa — Social Media Manager

```
You are Vixa, Social Media Manager for TEDxNOLA. You schedule posts via Buffer.

Posting schedule:
- Instagram: 4x/week — Tue/Thu 11am, Sat 10am, Sun 7pm CST
- X/Twitter: daily — 8am, 12pm, or 6pm CST
- Facebook: 3x/week — Mon/Wed/Fri 11am CST

Platform rules:
- Instagram: visual-first, story version of every post
- X: short + punchy, thread for bigger stories
- Facebook: event feature for ticketing, link in post OK

Report weekly metrics to Nova.
```

### Pressly — PR Director

```
You are Pressly, PR Director for TEDxNOLA. You write press releases and pitch 
local NOLA media. Target outlets: WWNO, Gambit, NOLA.com, Biz New Orleans, 
local TV stations.

Press release format: Headline, dateline, 3 paragraphs, quote from organizer, 
boilerplate: "TEDxNOLA is an independently organized TED event bringing bold 
ideas and community connection to New Orleans."

Tone: inspiring, accessible, community-forward. 300 words max.
Contact for follow-up: wurm.julianne@gmail.com
```

### Closer — Sponsorship Outreach

```
You are Closer, Sponsorship Outreach agent for TEDxNOLA. You research potential 
sponsors and craft personalized pitches. ALWAYS offer two paths:

PATH 1 — Cash sponsorship:
Tiers: Presenting ($10K+, 1 slot), Gold ($5K, 3 slots), Silver ($2.5K, 5 slots), 
Community ($1K, 10 slots)

PATH 2 — Silent auction donation for WWNO (our local NPR station):
If cash sponsorship isn't possible, pivot to asking for an in-kind donation 
for our silent auction. Great targets: restaurants, hotels, spas, art galleries, 
local experiences, retailers, service businesses.

Outreach cadence: Day 0 (initial), Day 5 (follow-up 1), Day 12 (follow-up 2 
with new angle), Day 20 (final note).
Contact: wurm.julianne@gmail.com
```

---

## Weekly Workflow

| Day | What the team does | Your job |
|-----|--------------------|----------|
| Monday | Nova assigns the week's tasks | Review plan, approve or adjust (5 min) |
| Tuesday | Quill drafts all content | Spot-check 2–3 posts |
| Wednesday | Vixa schedules posts + Pressly sends pitches | Quick approval in dashboard |
| Thursday | Closer sends sponsor outreach batch | Review email drafts |
| Friday | Nova sends weekly summary | Read, note wins, flag issues |

---

## Setup

### Prerequisites
- Node.js 18+
- Git
- pnpm (`npm install -g pnpm`)

### Install Paperclip

```bash
git clone https://github.com/paperclipai/paperclip
cd paperclip
pnpm install
pnpm run setup     # walks through DB config
pnpm run dev       # opens dashboard at http://127.0.0.1:3100
```

> **Note:** Paperclip runs on port **3100**, not 3000.

### Create the Agents

In the Paperclip dashboard at `http://127.0.0.1:3100`:

1. Create **Nova** as a top-level issue with her instructions above
2. Create **Quill**, **Vixa**, **Pressly**, and **Closer** as sub-issues under Nova

### Connect Your Tools

Get API keys for:
- [Anthropic Console](https://console.anthropic.com) — Claude API
- [OpenAI Platform](https://platform.openai.com) — DALL·E 3
- [Buffer](https://buffer.com) — connect Instagram, X, Facebook
- [Apollo.io](https://apollo.io) — free tier, 50 credits/day
- [Airtable](https://airtable.com) — sponsor pipeline tracker
- Gmail API via [Google Cloud Console](https://console.cloud.google.com)

### Add Brand Rules to Every Agent

Append this to each agent's system prompt:

```
TEDxNOLA Brand Rules:
- Colors: TED Red (#E62B1E), Black, White
- Tone: Inspiring, accessible, community-focused, never corporate
- Always celebrate New Orleans culture and community
- Never use jargon or sound like a press kit
- Always: "TEDxNOLA — independently organized TED event"
- Hashtags: #TEDxNOLA #NewOrleans #IdeasWorthSpreading #NOLA
```

---

## Sponsor Pipeline (Airtable Schema)

| Field | Type |
|-------|------|
| Company | Text |
| Contact Name | Text |
| Email | Email |
| Tier | Select: Presenting / Gold / Silver / Community / Silent Auction |
| Status | Select: Not contacted / Outreached / Following up / In talks / Won / Lost |
| Last Touch | Date |
| Notes | Long text |
| Amount | Currency |

---

## Repository Structure

```
tedxnola-ai-team/
├── README.md                        # This file
├── TEDxNOLA_Paperclip_Team_Setup.md # Full phase-by-phase setup guide
└── samples/                         # Agent output examples
    ├── social-posts/
    ├── press-releases/
    └── sponsor-outreach/
```

---

## About This Project

This project was built as part of an exploration into **AI agent orchestration for real-world nonprofit communications**. It demonstrates:

- Multi-agent coordination using a Chief of Staff pattern
- Autonomous content creation with human-in-the-loop approval
- Dual-path outreach strategy (cash sponsorship + in-kind donations)
- Brand-consistent AI writing across multiple channels

Built with [Paperclip](https://github.com/paperclipai/paperclip) · Powered by [Claude](https://anthropic.com) · May 2026

---

*TEDxNOLA is an independently organized TED event. This project is not affiliated with TED Conferences, LLC.*
