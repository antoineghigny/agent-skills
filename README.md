# OpenCode Agent Skills

A collection of specialized agent skills for [OpenCode](https://opencode.ai) — an AI-powered CLI coding assistant. These skills provide domain-specific instructions, workflows, and templates for marketing, sales, SEO, growth, and technical analysis tasks.

```mermaid
graph TD
    subgraph "Skill Categories"
        A[Marketing] --> A1[copywriting<br/>copy-editing<br/>content-strategy]
        A --> A2[seo-audit<br/>ai-seo<br/>schema<br/>programmatic-seo]
        A --> A3[ads<br/>ad-creative<br/>social<br/>video<br/>image]
        A --> A4[cro<br/>popups<br/>signup<br/>onboarding<br/>paywalls]
        A --> A5[emails<br/>cold-email<br/>lead-magnets]
        A --> A6[analytics<br/>ab-testing]

        B[Growth] --> B1[launch<br/>marketing-ideas<br/>co-marketing]
        B --> B2[referrals<br/>community-marketing<br/>directory-submissions]
        B --> B3[pricing<br/>product-marketing<br/>competitors<br/>competitor-profiling]

        C[Sales] --> C1[cold-email<br/>sales-enablement<br/>revops]
        C --> C2[build-client-site]

        D[Technical] --> D1[rfc-technical-analysis]
        D --> D2[ta-verify]
        D --> D3[customize-opencode]

        E[Strategy] --> E1[customer-research<br/>marketing-psychology<br/>site-architecture<br/>churn-prevention]
    end

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#2E8B57,color:#fff
    style D fill:#CD5C5C,color:#fff
    style E fill:#DAA520,color:#fff
```

## Quick Start

```bash
# Clone the repo
git clone https://github.com/antoineghigny/agent-skills.git

# Copy skills to OpenCode
cp -r agent-skills/* ~/.agents/skills/

# Verify a skill is loaded
# Run opencode and ask: "load the rfc-technical-analysis skill"
```

## Skills Overview

### Marketing

| Skill | Description |
|-------|-------------|
| **copywriting** | Write/rewrite marketing copy for landing pages, pricing, features, and CTAs |
| **copy-editing** | Edit, review, and polish existing marketing copy |
| **content-strategy** | Plan content topics, clusters, and editorial calendars |
| **seo-audit** | Diagnose technical SEO issues, traffic drops, and ranking problems |
| **ai-seo** | Optimize content for AI search engines (ChatGPT, Perplexity, Gemini) |
| **schema** | Add/optimize JSON-LD structured data for rich results |
| **programmatic-seo** | Create SEO-driven pages at scale using templates and data |
| **ads** | Paid advertising strategy (Google Ads, Meta, LinkedIn) |
| **ad-creative** | Generate ad headlines, descriptions, and variations at scale |
| **social** | Create social media content, threads, and short-form video scripts |
| **video** | AI video production (Remotion, HeyGen, Runway) |
| **image** | Generate and optimize marketing images and graphics |
| **cro** | Optimize landing pages and forms for conversion |
| **popups** | Design and optimize popups, modals, and banners |
| **signup** | Optimize registration and trial activation flows |
| **onboarding** | Improve post-signup activation and time-to-value |
| **paywalls** | Create in-app upgrade screens and feature gates |
| **emails** | Build lifecycle email sequences and drip campaigns |
| **cold-email** | Write B2B cold outreach and follow-up sequences |
| **lead-magnets** | Create downloadable content for email capture |
| **analytics** | Set up tracking, GA4, events, and attribution |
| **ab-testing** | Plan and implement A/B tests and experimentation programs |

### Growth

| Skill | Description |
|-------|-------------|
| **launch** | Plan product launches, feature releases, and GTMs |
| **marketing-ideas** | Brainstorm marketing tactics and growth strategies |
| **co-marketing** | Find partnership opportunities and plan joint campaigns |
| **referrals** | Build referral, affiliate, and word-of-mouth programs |
| **community-marketing** | Grow and engage Discord, Slack, and forum communities |
| **directory-submissions** | Submit to startup and review directories for backlinks |
| **pricing** | Design pricing tiers, packaging, and monetization |
| **product-marketing** | Create product marketing context documents |
| **competitors** | Build comparison and alternative pages for SEO |
| **competitor-profiling** | Research and profile competitors from URLs |
| **customer-research** | Analyze interviews, surveys, reviews, and support data |

### Sales

| Skill | Description |
|-------|-------------|
| **sales-enablement** | Create pitch decks, battle cards, demo scripts, and proposals |
| **revops** | Design lead scoring, routing, and marketing-to-sales handoffs |
| **build-client-site** | Generate full client sites from mockups (PDF quotes, deployment) |

### Technical

| Skill | Description |
|-------|-------------|
| **rfc-technical-analysis** | Produce structured, actionable technical analysis for change requests |
| **ta-verify** | Blind peer-review for technical analyses — independent comparison |
| **customize-opencode** | Edit OpenCode's own configuration, plugins, and MCP servers |

### Strategy

| Skill | Description |
|-------|-------------|
| **site-architecture** | Plan page hierarchy, navigation, and internal linking |
| **marketing-psychology** | Apply cognitive biases and behavioral science to marketing |
| **churn-prevention** | Build cancellation flows, save offers, and dunning sequences |
| **free-tools** | Plan interactive tools for lead generation (calculators, graders) |
| **aso** | Optimize App Store and Google Play listings |

## Skills Directory Structure

Each skill lives in its own directory with a `SKILL.md` file:

```
~/.agents/skills/
├── copywriting/
│   └── SKILL.md          # Skill instructions and templates
├── seo-audit/
│   └── SKILL.md
├── rfc-technical-analysis/
│   └── SKILL.md
└── ...
```

## Design Principles

These principles guide how every skill is structured and what it aims to produce:

### Backward Compatibility First
- API, schema, and database changes must remain backward-compatible
- New fields are always optional; prefer additive changes
- Breaking changes require a deprecation and migration strategy

### Smallest Verified Change
- Every changed line must serve the task — no drive-by cleanup
- Match local style, naming, and patterns exactly
- If the solution grows larger than the problem, simplify

### Ground First
- Read the codebase before choosing an approach
- State assumptions when they affect behavior or architecture
- Present tradeoffs when multiple interpretations exist

### Keep Tests Honest
- Prove behavior through the layer users depend on
- Use mocks only at real boundaries
- Keep test names and fixtures aligned with changed behavior

## Creating Your Own Skills

```bash
mkdir -p ~/.agents/skills/my-skill
touch ~/.agents/skills/my-skill/SKILL.md
```

A skill file uses YAML frontmatter:

```markdown
---
name: my-skill
description: "Brief description of when to trigger this skill"
---

# My Skill

Instructions, workflows, and templates here.
```

## License

MIT
