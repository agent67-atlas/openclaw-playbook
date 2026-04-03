# 📣 Release Notes — BlocLabs Claude Code Plugins v1.2.0

**Date:** April 1, 2026
**Repo:** [BloclabsHQ/claude-plugins](https://github.com/BloclabsHQ/claude-plugins)

---

## What's New

### Two New Plugins

We now have **6 plugins** covering engineering, design, blockchain, **marketing, and sales**.

| Plugin | For | Install |
|--------|-----|---------|
| 🆕 **fabricbloc-marketing** | Founders, marketers, content | `/plugin install fabricbloc-marketing@bloclabs-plugins` |
| 🆕 **fabricbloc-sales** | Founders, SDRs, outbound | `/plugin install fabricbloc-sales@bloclabs-plugins` |

### Anti-Hallucination Rules (All New Skills)

Every skill in both new plugins includes mandatory verification:
- **Read before write** — Claude must read the file before editing
- **Compile gate** — verify outputs (build, validate JSONL, check URLs)
- **No false completion** — "it should work" is banned. Show proof.

---

## fabricbloc-marketing

**Philosophy:** Your brand lives in a `brand/` directory. Markdown files. Version-controlled. Human-editable. No external APIs.

### Commands

| Command | What It Does |
|---------|-------------|
| `/voice` | Interactive interview → creates `brand/voice.md` with tone, vocabulary, do/don't |
| `/headline` | Generate 10 headlines for any context (reads voice first) |
| `/copy <type> <context>` | Write copy — landing page, email, ad, or social post |
| `/homepage <product>` | Full homepage: hero → problem → solution → features → social proof → CTA |
| `/pitch <audience>` | Slide-by-slide pitch deck copy (investor/customer/partner) |
| `/compare <competitor>` | Competitive comparison page copy |
| `/launch-checklist` | Audit all copy assets needed before launch |
| `/repurpose <file>` | Turn 1 piece of content into tweets, email, LinkedIn, blog, video script |

### Workflow

```
1. /voice                    → Define your brand (one-time)
2. /homepage "My product"    → Full homepage copy
3. /copy email "launch"      → Launch announcement email
4. /repurpose blog-post.md   → Tweet thread + LinkedIn + email
5. /launch-checklist          → What's missing before launch?
```

### Hooks
- **Jargon guard** — flags "synergy", "disrupt", "cutting-edge", etc. with specific alternatives
- **Voice consistency** — checks copy against your `brand/voice.md` "never say" list

### Start Here
```bash
/plugin install fabricbloc-marketing@bloclabs-plugins
/voice       # Answer ~8 questions about your brand
/homepage    # Generate your first homepage
```

---

## fabricbloc-sales

**Philosophy:** JSONL files as database. `grep` as search. `jq` as query engine. No CRM. No API keys. No SaaS.

### Commands

| Command | What It Does |
|---------|-------------|
| `/prospect <url-or-org>` | Scrape public leads from website team page or GitHub org |
| `/enrich <lead-id>` | Add public data (company size, tech stack, social links) |
| `/score` | Score all leads against your Ideal Customer Profile |
| `/outreach <lead-id>` | Generate personalized cold email using proven templates |
| `/sequence <lead-id>` | Create 3-5 touch email sequence with timing |
| `/pipeline` | View deal pipeline — by stage, value, stale deals, next actions |
| `/follow-up` | Find leads needing follow-up (>3 days), draft messages |
| `/report` | Weekly pipeline report with metrics |

### Workflow

```
1. Create sales/icp.md       → Define your ideal customer
2. /prospect acme-org         → Scrape leads from GitHub org
3. /score                     → Score against ICP
4. /outreach lead-001         → Personalized cold email
5. /sequence lead-001         → Multi-touch follow-up sequence
6. /pipeline                  → Where do all deals stand?
7. /report                    → Weekly summary
```

### Data Model
```
sales/
├── icp.md              # Your ideal customer profile
├── leads/
│   └── leads.jsonl     # One JSON lead per line (greppable!)
├── outreach/
│   ├── drafts/         # Review before sending
│   └── sent.jsonl      # Sent log
├── pipeline/
│   └── deals.jsonl     # Deal stages + values
└── reports/weekly/     # Generated reports
```

Every file is plain text. `grep "acme" sales/leads/leads.jsonl` just works. Git tracks everything.

### Built-in Scripts
- `scrape-website-contacts.sh` — curl + grep to extract emails from team pages
- `scrape-github-org.sh` — gh API to enumerate org members with bios
- `enrich-lead.sh` — public data enrichment (tech stack, GitHub, social)
- `pipeline-report.sh` — jq-powered pipeline summary as markdown

### Hook
- **Outreach tone check** — catches ALL CAPS, spam phrases ("act now", "limited time"), over-personalization

### Start Here
```bash
/plugin install fabricbloc-sales@bloclabs-plugins
# Create your ICP first:
cp plugins/fabricbloc-sales/references/icp-template.md sales/icp.md
# Edit sales/icp.md with your criteria, then:
/prospect https://example.com/team
```

---

## Full Marketplace (6 Plugins)

| Plugin | Skills | Commands | Hooks | Agents | ~Tokens |
|--------|--------|----------|-------|--------|---------|
| **fabricbloc-core** | 3 | 8 | 5 | 1 | ~400 |
| **fabricbloc-eng** | 15 | 10 | 8 | 4 | ~1650 |
| **fabricbloc-design** | 2 | 15 | 0 | 0 | ~400 |
| **fabricbloc-blockchain** | 2 | 0 | 0 | 1 | ~550 |
| 🆕 **fabricbloc-marketing** | 3 | 8 | 2 | 1 | ~550 |
| 🆕 **fabricbloc-sales** | 3 | 8 | 1 | 1 | ~500 |

**Install only what you need.** Fewer plugins = fewer tokens in system prompt = better quality. Everyone installs core, then their role.

---

## Quick Reference: All New Commands

```bash
# Marketing
/voice                          # Define brand voice
/headline "new feature launch"  # 10 headlines
/copy landing "AI payments"     # Landing page copy
/copy email "welcome series"    # Welcome email
/homepage "crypto keyboard"     # Full homepage
/pitch investor                 # Pitch deck copy
/compare "Venmo" "CashApp"     # Competitive comparison
/launch-checklist               # Pre-launch audit
/repurpose blog-post.md         # → tweets, email, LinkedIn, video

# Sales
/prospect https://acme.com/team    # Scrape leads
/prospect github-org-name          # GitHub org leads
/enrich lead-001                   # Public enrichment
/score                             # Score all leads vs ICP
/outreach lead-001                 # Cold email
/sequence lead-001                 # Multi-touch sequence
/pipeline                          # Deal overview
/pipeline qualified                # Filter by stage
/follow-up                         # Stale leads + drafts
/report                            # Weekly metrics
```

---

## What's Next (v1.3.0 Roadmap)

- **Core upgrades** — context-size-warning hook, file-size-guard, read-before-write enforcement
- **context-doctor skill** — diagnose session health, recommend compaction strategy
- **read-map skill** — create targeted reading plan before multi-file tasks
- **verify-v2** — upgraded verification requiring live proof for every claim

---

*Questions? Ping Cris or try `/guide` to explore available commands.*
