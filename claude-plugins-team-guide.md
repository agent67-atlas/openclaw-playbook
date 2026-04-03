# BlocLabs Claude Code Plugins — Team Guide

## What Are These?

Claude Code plugins add **skills, commands, hooks, and agents** directly into your Claude Code sessions. Think of them as a shared brain — coding standards, workflows, and automation that every team member gets automatically.

When you install a plugin, Claude Code gains new slash commands, enforces rules via hooks, and can tap into specialized skills for your role.

**Our marketplace:** [BloclabsHQ/claude-plugins](https://github.com/BloclabsHQ/claude-plugins)

---

## Setup (2 minutes)

### 1. Add the marketplace (one-time)
```bash
/plugin marketplace add BloclabsHQ/claude-plugins
```

### 2. Install core (everyone, required)
```bash
/plugin install fabricbloc-core@bloclabs-plugins
```

### 3. Install your role
```bash
# Pick ONE (or more if you wear multiple hats):

/plugin install fabricbloc-eng@bloclabs-plugins          # Backend/Go engineers
/plugin install fabricbloc-design@bloclabs-plugins       # Frontend/SwiftUI/React
/plugin install fabricbloc-blockchain@bloclabs-plugins   # Solidity/EVM
/plugin install fabricbloc-marketing@bloclabs-plugins    # Copy, brand, launch
/plugin install fabricbloc-sales@bloclabs-plugins        # Leads, outreach, pipeline
```

**Tip:** Install fewer plugins = less system prompt bloat = Claude performs better. Only add what you actually use.

### 4. Verify
```bash
/plugin list    # Should show your installed plugins
/guide          # Shows available commands for your context
```

---

## Which Plugin Do I Need?

| I want to... | Plugin |
|--------------|--------|
| Start working on GitHub issues, ship PRs | **core** (everyone) |
| Plan architecture, debug services, run tests | **eng** |
| Build UI components, design systems | **design** |
| Write smart contracts, audit Solidity | **blockchain** |
| Define brand voice, write homepage copy, launch | **marketing** |
| Find leads, write cold emails, track deals | **sales** |

---

## Daily Workflows

### Engineering (core + eng)

```
/github-issues              # See what's open
/tackle 23                  # Create branch, start working
/plan                       # Architecture-validated plan (enforced!)
  (write code)              # Hooks auto-check terminology, architecture, SOC2
/api-test wallet            # Test API endpoints with curl proof
/verify                     # Check your plan items with evidence
/ship                       # Commit → PR → watch for reviews
```

**What happens automatically:**
- `plan-gate` warns if you skip planning
- `architecture-guard` checks DDD boundaries
- `terminology-guard` catches banned terms
- `secret-scanner` blocks accidental credential commits
- `pre-merge-review-guard` prevents merging without review

### Marketing (core + marketing)

```
/voice                              # Define brand voice (first time)
/homepage "AI-powered keyboard"     # Full homepage copy
/copy email "launch announcement"   # Email in your brand voice
/repurpose latest-blog.md           # → tweets + email + LinkedIn
/launch-checklist                   # What's missing?
```

**What happens automatically:**
- `jargon-guard` flags "synergy", "disrupt", and 14 other buzzwords
- `voice-consistency` checks copy against your `brand/voice.md`

### Sales (core + sales)

```
/prospect https://example.com/team  # Scrape leads
/score                              # Score vs your ICP
/outreach lead-001                  # Personalized cold email
/pipeline                           # Where do deals stand?
/follow-up                          # Who needs a nudge?
/report                             # Weekly numbers
```

**What happens automatically:**
- `outreach-tone-check` catches spam triggers and over-personalization

---

## Key Concepts

### Hooks = Automatic Guardrails

Hooks run before or after Claude uses a tool. You don't invoke them — they fire automatically.

| Hook | When | What |
|------|------|------|
| `secret-scanner` | Before writing files | Blocks API keys, tokens, passwords |
| `terminology-guard` | After writing files | Warns on "user" (use "Creator/Consumer") |
| `jargon-guard` | After writing files | Flags startup buzzwords |
| `plan-gate` | Before editing code | Warns if no plan exists |
| `architecture-guard` | After editing code | Checks DDD boundaries |

**Hooks warn but don't block** (except secret-scanner). You decide.

### Skills = Deep Knowledge

Skills are loaded on-demand when Claude detects a relevant task. They include reference docs, step-by-step processes, and quality gates.

```
/guide plan         # Learn how planning works
/guide debug        # Learn the debug workflow
/guide ship         # Learn the shipping workflow
```

### Commands = Slash Actions

Type `/` and the command name. Each one has a specific job.

### Agents = Specialized Personas

Background agents with specific expertise (DDD architect, brand strategist, etc.) that Claude can consult.

---

## Anti-Hallucination Rules

Every skill enforces these (because Claude lies if you let it):

1. **Read before write** — must read the file before editing
2. **Compile gate** — must run build/test after changes and show output
3. **Cite references** — must use `file:line` for code references
4. **No false completion** — "it should work" is banned. Prove it.
5. **Admit uncertainty** — "I'm not certain" > making stuff up

---

## File Conventions

### Marketing: `brand/` directory
```
brand/
├── voice.md          # Generated by /voice
├── keywords.md       # SEO + messaging keywords
├── competitors.md    # Competitive landscape
├── audience.md       # Target personas
└── assets.md         # Taglines, boilerplate
```

### Sales: `sales/` directory
```
sales/
├── icp.md            # Ideal Customer Profile
├── leads/leads.jsonl # One JSON lead per line
├── outreach/drafts/  # Review before sending
├── pipeline/deals.jsonl
└── reports/weekly/
```

Both use plain files. No databases. No APIs. Everything is `grep`-able and `git`-trackable.

---

## Updating Plugins

When we push updates:
```bash
/plugin update fabricbloc-core
/plugin update fabricbloc-eng
# etc.
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Command not found | Check `/plugin list` — is the plugin installed? |
| Hook not firing | Check the plugin's `hooks.json` — is the matcher correct? |
| Too many hooks slowing things down | Install fewer plugins |
| Claude ignoring rules | Start a new session (context may be full) |
| Quality dropped mid-session | Claude may have been silently downgraded — `/compact` or new session |

---

## Links

- **Repo:** [BloclabsHQ/claude-plugins](https://github.com/BloclabsHQ/claude-plugins)
- **Plugin docs:** [Claude Code Plugins](https://docs.anthropic.com/en/docs/claude-code/plugins)
- **Hooks docs:** [Claude Code Hooks](https://docs.anthropic.com/en/docs/claude-code/hooks)

*Questions? Ask in #engineering or ping Cris.*
