# Plan: Claude Plugins Upgrade + New Marketing & Sales Plugins

**Date:** 2026-04-01
**Author:** Atlas (Agent67)
**Status:** active
**Repo:** https://github.com/BloclabsHQ/claude-plugins

---

## Executive Summary

Three workstreams:
1. **UPGRADE** existing 4 plugins with insights from Claude Code leak (compaction awareness, anti-hallucination, context optimization)
2. **NEW: `fabricbloc-marketing`** — brand voice, copy, homepage, startup launch toolkit
3. **NEW: `fabricbloc-sales`** — lead scraping, outreach, pipeline tracking

Philosophy: **simple tools, native commands, human-improvable**. No external APIs, no SaaS dependencies. `grep`, `curl`, `jq`, `sed`, `awk`, markdown files as databases.

---

## WORKSTREAM 1: Upgrade Existing Plugins

### 1A. New Hooks (apply to `fabricbloc-core`)

Based on the leaked source revealing compaction destroys context at ~167K tokens, file reads >2000 lines hallucinate, and silent model downgrades happen:

| Hook | Event | What It Does |
|------|-------|-------------|
| **context-size-warning.sh** | `PreToolUse(Bash)` | Estimates session token count from conversation length. Warns at 60%, recommends `/compact` at 80%. Prevents the silent auto-compaction surprise. |
| **file-size-guard.sh** | `PreToolUse(Read)` | Checks target file line count. If >1500 lines, injects warning: "This file has N lines. Read specific ranges to avoid hallucination. Use grep to find relevant sections first." |
| **read-before-write.sh** | `PreToolUse(Edit\|Write)` | Checks if the target file was read in this session (tracks in `/tmp/.claude-session-reads`). If not, warns: "You haven't read this file yet. Read first to ground your edit." |
| **anti-hallucination-gate.sh** | `PreToolUse(Bash)` | If command contains `curl` to test an endpoint that was just "implemented", verify the server process is actually running first. Prevents testing against dead services. |

### 1B. New Skills (apply to `fabricbloc-eng`)

| Skill | Description |
|-------|-------------|
| **context-doctor** | Diagnoses context health: estimates tokens used, lists files read, shows compaction risk. Recommends what to compact and what to preserve. |
| **read-map** | Before a multi-file task, creates a targeted reading plan: which files to read, in what order, which line ranges. Prevents the "read everything" antipattern. |
| **verify-v2** | Upgraded verify that requires LIVE proof for every claim. No "tests pass" without showing output. No "endpoint works" without curl response. Builds on leaked insight that Anthropic's internal verify had 29-30% false-claims. |

### 1C. Upgrade Existing Skills

| Skill | Change |
|-------|--------|
| **plan** | Add "Context Budget" section to plan template: estimate how many files need reading, flag if >15 files (compaction risk). Add sub-agent parallelism recommendation for multi-service work. |
| **fix-loop** | Add `--model-check` flag: if quality drops between batches, suggest starting fresh session (silent downgrade detection). |
| **guide** | Add new topics: `context` (teach context management), `speed` (teach how to get faster results), `accuracy` (teach anti-hallucination). |

### 1D. Core CLAUDE.md Injection

New `SessionStart` hook that injects critical context rules into every session:

```
💡 Session Rules (auto-injected):
• Read files before editing. Use line ranges for files >500 lines.
• Use grep/glob to navigate. Don't read entire directories.
• Run build/test after every change. Cite file:line.
• If quality degrades: /compact or start new session.
```

---

## WORKSTREAM 2: `fabricbloc-marketing` Plugin

**For:** Founders, marketers, content creators
**Philosophy:** Everything is a markdown file. Copy lives in `brand/`. No external APIs. Native tools only.

### Plugin Structure

```
plugins/fabricbloc-marketing/
├── .claude-plugin/
│   └── plugin.json
├── commands/
│   ├── voice.md              # Define/refine brand voice
│   ├── headline.md           # Generate headlines for any context
│   ├── copy.md               # Write copy (landing, email, ad, social)
│   ├── homepage.md           # Full homepage copy structure
│   ├── pitch.md              # Investor/customer pitch deck copy
│   ├── compare.md            # Competitive comparison copy
│   ├── launch-checklist.md   # Pre-launch copy audit
│   └── repurpose.md          # Repurpose content across formats
├── skills/
│   ├── brand-voice/
│   │   ├── SKILL.md          # Brand voice definition + enforcement
│   │   └── references/
│   │       ├── voice-dimensions.md    # Formal/casual, bold/subtle, etc.
│   │       ├── anti-patterns.md       # Common startup copy mistakes
│   │       └── swipe-file.md          # Great copy examples by category
│   ├── startup-launch/
│   │   ├── SKILL.md          # Full launch copy package generator
│   │   └── references/
│   │       ├── homepage-anatomy.md    # Section-by-section homepage guide
│   │       ├── email-sequences.md     # Welcome, onboard, win-back templates
│   │       └── social-templates.md    # Platform-specific post formats
│   └── content-engine/
│       ├── SKILL.md          # Repurpose 1 piece into 10 formats
│       └── references/
│           └── format-matrix.md       # Blog → tweets → email → video script
├── hooks/
│   ├── hooks.json
│   └── scripts/
│       ├── voice-consistency.sh  # PostToolUse: check copy against brand voice file
│       └── jargon-guard.sh       # PostToolUse: flag startup buzzwords/fluff
├── agents/
│   └── brand-strategist.md       # Agent persona: senior brand strategist
└── references/
    └── brand-config.md           # Where brand voice/tone/values live
```

### Key Design: `brand/` Directory Convention

Every project using this plugin creates a `brand/` directory:

```
brand/
├── voice.md          # Brand voice definition (generated by /voice)
├── keywords.md       # SEO + messaging keywords
├── competitors.md    # Competitive landscape
├── audience.md       # Target personas
└── assets.md         # Taglines, boilerplate, elevator pitches
```

All commands READ from `brand/` before generating. The `/voice` command WRITES to `brand/voice.md`. This is the memory system — simple files, version-controlled, human-editable.

### Commands Detail

| Command | Input | Output | Native Tools Used |
|---------|-------|--------|-------------------|
| `/voice` | Interview questions about brand | `brand/voice.md` with tone, vocabulary, examples, anti-patterns | Read, Write |
| `/headline` | Context (feature, page, campaign) | 10 headlines ranked by clarity + specificity | Read (brand/voice.md), Grep |
| `/copy` | Type (landing/email/ad/social) + context | Copy in brand voice with A/B variants | Read (brand/*), Write |
| `/homepage` | Product description, audience | Full homepage: hero → problem → solution → features → social proof → CTA → footer | Read, Write, Grep |
| `/pitch` | Audience (investor/customer/partner) | Slide-by-slide copy for pitch deck | Read (brand/*) |
| `/compare` | Competitor names/URLs | Comparison page copy, feature matrix | Read, Bash(curl), Write |
| `/launch-checklist` | — | Audit of all copy assets needed for launch | Glob, Read, Grep |
| `/repurpose` | Source content file | Same content in 5-10 formats (tweet thread, email, LinkedIn, blog summary) | Read, Write |

### Hooks Detail

**voice-consistency.sh** (PostToolUse: Edit|Write)
```bash
# Checks if written content matches brand/voice.md
# Uses grep to find brand voice keywords and anti-patterns
# Warns if copy uses forbidden words from voice.md "never say" list
# Light touch — warn, don't block
```

**jargon-guard.sh** (PostToolUse: Edit|Write)
```bash
# Scans for startup fluff: "synergy", "leverage", "disrupt", "paradigm",
# "revolutionary", "game-changing", "next-gen", "cutting-edge", "best-in-class"
# Warns with specific alternatives
```

### Token Budget
- 3 skills × ~50 tokens = ~150 tokens
- 1 agent × ~150 tokens = ~150 tokens
- **Total: ~300 tokens** (lighter than eng plugin)

---

## WORKSTREAM 3: `fabricbloc-sales` Plugin

**For:** Founders doing outbound, SDRs, growth hackers
**Philosophy:** Files as database. `grep`/`jq`/`curl`/`sed` as tools. No CRM dependency. CSV + JSON + markdown.

### Plugin Structure

```
plugins/fabricbloc-sales/
├── .claude-plugin/
│   └── plugin.json
├── commands/
│   ├── prospect.md           # Find leads from a source (website, directory, GitHub)
│   ├── enrich.md             # Enrich a lead with public data
│   ├── score.md              # Score leads against ICP
│   ├── outreach.md           # Generate personalized outreach
│   ├── sequence.md           # Create multi-touch email sequence
│   ├── pipeline.md           # View/update deal pipeline
│   ├── follow-up.md          # Generate follow-up based on context
│   └── report.md             # Pipeline report + metrics
├── skills/
│   ├── lead-scraper/
│   │   ├── SKILL.md          # Scrape leads from public sources
│   │   └── references/
│   │       ├── scraping-patterns.md   # curl + grep + jq patterns for common sites
│   │       └── data-schema.md         # Lead JSON schema
│   ├── outreach-writer/
│   │   ├── SKILL.md          # Write personalized cold outreach
│   │   └── references/
│   │       ├── templates.md           # Proven email/DM templates
│   │       ├── subject-lines.md       # High-open-rate subject lines
│   │       └── personalization.md     # How to personalize at scale
│   └── pipeline-tracker/
│       ├── SKILL.md          # Manage deals in flat files
│       └── references/
│           └── stages.md              # Default pipeline stages
├── hooks/
│   ├── hooks.json
│   └── scripts/
│       └── outreach-tone-check.sh    # Ensure outreach isn't spammy
├── agents/
│   └── sales-strategist.md           # Agent: experienced B2B sales advisor
├── references/
│   └── icp-template.md              # Ideal Customer Profile template
└── scripts/
    ├── scrape-website-contacts.sh    # Extract emails/names from a website
    ├── scrape-github-org.sh          # Extract contributors from GitHub orgs
    ├── enrich-lead.sh                # Public data enrichment via curl
    └── pipeline-report.sh            # Generate pipeline summary from JSON
```

### Key Design: `sales/` Directory Convention

```
sales/
├── icp.md                # Ideal Customer Profile (generated by /prospect)
├── leads/
│   ├── leads.jsonl       # One JSON object per line (appendable, greppable)
│   └── sources.md        # Where leads came from
├── outreach/
│   ├── templates/        # Saved outreach templates
│   └── sent/             # Sent outreach log (JSONL)
├── pipeline/
│   └── deals.jsonl       # Deal pipeline (stage, value, next action, date)
└── reports/
    └── weekly/           # Generated reports
```

**Why JSONL?** One JSON object per line. `grep` works. `jq` works. `wc -l` gives you count. `tail -5` gives you recent. No database needed. Human-readable. Git-trackable.

### Lead Schema

```json
{
  "id": "lead-001",
  "name": "Jane Smith",
  "company": "Acme Corp",
  "title": "CTO",
  "email": "jane@acme.com",
  "source": "github/acme-org",
  "score": 85,
  "tags": ["b2b", "saas", "series-a"],
  "notes": "Active in web3, 50+ employees, raised $12M",
  "created": "2026-04-01",
  "status": "new"
}
```

### Commands Detail

| Command | What It Does | Native Tools |
|---------|-------------|--------------|
| `/prospect <source>` | Scrape public leads from URL/GitHub org/directory. Appends to `sales/leads/leads.jsonl` | `curl`, `grep`, `sed`, `jq`, Write |
| `/enrich <lead-id>` | Add public info (company size, funding, tech stack) via curl to public sources | `curl`, `jq`, Read, Edit |
| `/score` | Score all unscored leads against `sales/icp.md`. Updates score field. | Read, `jq`, `grep`, Edit |
| `/outreach <lead-id>` | Generate personalized email/DM using lead data + brand voice + templates | Read (sales/*, brand/*), Write |
| `/sequence <lead-id>` | Generate 3-5 touch email sequence with timing | Read, Write |
| `/pipeline` | Show pipeline: leads by stage, total value, stale deals, next actions | `jq`, `grep`, Read |
| `/follow-up` | Find leads needing follow-up (>3 days since last touch), draft messages | `jq`, `grep`, Read, Write |
| `/report` | Weekly pipeline report: new leads, conversions, revenue forecast | `jq`, `awk`, Read, Write |

### Scraping Patterns (Simple, Legal, Public Data Only)

**scrape-website-contacts.sh:**
```bash
#!/bin/bash
# Extract emails and names from a public website's team/about page
URL="$1"
curl -sL "$URL" | \
  grep -oiE '[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}' | \
  sort -u
```

**scrape-github-org.sh:**
```bash
#!/bin/bash
# Extract public contributor info from a GitHub org
ORG="$1"
gh api "orgs/${ORG}/members" --paginate --jq '.[].login' | while read login; do
  gh api "users/${login}" --jq '{login, name, email, company, bio, blog}' 2>/dev/null
done
```

**enrich-lead.sh:**
```bash
#!/bin/bash
# Enrich with public GitHub/website data
DOMAIN="$1"
# Check GitHub org
gh api "orgs/${DOMAIN}" --jq '{company: .name, repos: .public_repos, blog: .blog}' 2>/dev/null
# Check public website for tech stack hints
curl -sL "https://${DOMAIN}" | grep -oiE '(react|next|vue|angular|rails|django|laravel)' | sort -u
```

### Hooks Detail

**outreach-tone-check.sh** (PostToolUse: Edit|Write)
```bash
# Scans outreach for spam triggers:
# - ALL CAPS words (>2)
# - Exclamation marks (>1)
# - Spam phrases: "act now", "limited time", "don't miss", "guaranteed"
# - Fake urgency: "only X spots left"
# - Over-personalization: using first name >2 times
# Warns but doesn't block
```

### Token Budget
- 3 skills × ~50 tokens = ~150 tokens
- 1 agent × ~150 tokens = ~150 tokens
- **Total: ~300 tokens**

---

## WORKSTREAM 4: Updated Marketplace & Taxonomy

### marketplace.json additions

```json
{
  "name": "fabricbloc-marketing",
  "source": "./plugins/fabricbloc-marketing",
  "description": "Startup marketing — brand voice, copy, homepage, pitch, launch. Files as memory, no external APIs."
},
{
  "name": "fabricbloc-sales",
  "source": "./plugins/fabricbloc-sales",
  "description": "Sales pipeline — lead scraping, enrichment, scoring, outreach, pipeline tracking. JSONL + grep + curl. No CRM needed."
}
```

### Updated Taxonomy Matrix

| Plugin | Engineers | Designers | Blockchain | Ops | Marketing | Sales |
|--------|:---------:|:---------:|:----------:|:---:|:---------:|:-----:|
| **fabricbloc-core** | REQ | REQ | REQ | REQ | REQ | REQ |
| **fabricbloc-eng** | YES | - | - | opt | - | - |
| **fabricbloc-design** | opt | YES | - | - | opt | - |
| **fabricbloc-blockchain** | opt | - | YES | - | - | - |
| **fabricbloc-marketing** | - | opt | - | - | YES | opt |
| **fabricbloc-sales** | - | - | - | - | opt | YES |

---

## Implementation Plan

### Phase 1: Core Upgrades (Day 1)
- [ ] Add 4 new hooks to `fabricbloc-core`
- [ ] Add `context-doctor` and `read-map` skills to `fabricbloc-eng`
- [ ] Upgrade `plan` skill with context budget section
- [ ] Add 3 new guide topics (context, speed, accuracy)
- [ ] Update hooks.json files
- **Estimated:** 2-3 hours via coding agent

### Phase 2: Marketing Plugin (Day 2)
- [ ] Create plugin structure + plugin.json
- [ ] Write all 8 commands
- [ ] Write 3 skills + reference docs
- [ ] Write 2 hooks + scripts
- [ ] Write brand-strategist agent
- [ ] Create `brand/` directory template
- **Estimated:** 3-4 hours via coding agent

### Phase 3: Sales Plugin (Day 3)
- [ ] Create plugin structure + plugin.json
- [ ] Write all 8 commands
- [ ] Write 3 skills + reference docs
- [ ] Write 4 shell scripts (scraping + enrichment)
- [ ] Write outreach-tone-check hook
- [ ] Write sales-strategist agent
- [ ] Create `sales/` directory template + lead schema
- **Estimated:** 3-4 hours via coding agent

### Phase 4: Integration & Testing (Day 4)
- [ ] Update marketplace.json
- [ ] Update TAXONOMY.md
- [ ] Update README.md
- [ ] Add test prompts for new skills
- [ ] Smoke test all hooks
- [ ] Version bump all plugins to 1.2.0
- **Estimated:** 1-2 hours

### Phase 5: PR & Ship
- [ ] Single PR with all changes
- [ ] Assign cristian-bloclabs as reviewer
- [ ] Description includes before/after plugin count table

---

## Success Metrics

| Metric | Before | After |
|--------|--------|-------|
| Plugins | 4 | 6 |
| Total skills | 22 | 30 |
| Total commands | 33 | 49 |
| Total hooks | 13 | 19 |
| Roles served | 4 (eng, design, blockchain, ops) | 6 (+marketing, +sales) |
| Context-awareness | None | Session health monitoring + read-before-write |
| Anti-hallucination | verify only | verify-v2 + file-size-guard + read-before-write |

---

## Design Principles (Applied Throughout)

1. **Files as database** — markdown, JSONL, CSV. Git-trackable, grep-searchable, human-editable.
2. **Native tools only** — `grep`, `curl`, `jq`, `sed`, `awk`, `gh`. No npm packages, no Python deps, no SaaS APIs.
3. **Warn don't block** — hooks use exit 0 (warn) not exit 2 (block). Humans decide.
4. **Start simple** — v1 is deliberately minimal. Each command does one thing. Humans improve over time.
5. **Leak-informed** — every upgrade addresses a real limitation exposed by the Claude Code source leak.
6. **Token-budget conscious** — new plugins stay under 300 tokens each in system prompt. Total marketplace cost stays under 2500 tokens.
