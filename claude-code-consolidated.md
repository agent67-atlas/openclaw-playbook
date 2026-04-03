# Claude Code — Consolidated Knowledge & Work Product
## Everything We've Learned and Built

*Compiled 2026-04-02 by Atlas*

---

## 1. What We Know (Source Leak Analysis)

In early April 2026, the Claude Code v2.1.88 source (512K LOC TypeScript) leaked. We analyzed it and documented the findings in `docs/claude-code-mastery.md`. Key takeaways:

### Hidden Limits (Verified)

| Limit | Value | Impact |
|-------|-------|--------|
| Context window | ~200K tokens (1M on Opus/Sonnet 4.6 w/ Pro/Max) | Auto-compaction fires at ~167K (~95%) |
| File read ceiling | 2,000 lines per read | Beyond this → hallucination |
| MEMORY.md cap | 200 lines | Silently truncated |
| Tool call failure rate | ~16.3% (internal metric) | Silent retries/failures |
| Silent model downgrade | Opus → Sonnet after server errors | Quality drops without notification |

### CLAUDE.md Loading Hierarchy

```
1. /etc/claude-code/CLAUDE.md        (global/system)
2. ~/.claude/CLAUDE.md               (user-level)
3. <project>/CLAUDE.md               (project root — most important)
4. <project>/.claude/rules/*.md      (modular rules)
5. <project>/CLAUDE.local.md         (personal, .gitignore'd)
6. <subdirectory>/CLAUDE.md          (loaded when working in that dir)
```

CLAUDE.md is treated as high-priority instructions (similar weight to system prompt). This is **the single biggest lever** for controlling Claude Code behavior.

### Internal Tool Set

| Tool | What It Does |
|------|-------------|
| BashTool | Shell commands |
| FileReadTool | Read files (≤2000 lines) |
| FileEditTool | Surgical edits to existing files |
| FileWriteTool | Create new files |
| GrepTool | Regex search across files |
| GlobTool | File pattern matching |
| AgentTool | Spawn sub-agents (KV cache fork-join — parallelism is free) |
| WebFetchTool | URL fetching |
| WebSearchTool | Web search |
| TodoWriteTool | Task tracking |

### Upcoming Features (from Feature Flags)

| Flag | What | Status |
|------|------|--------|
| KAIROS | 24/7 daemon, proactive tasks | Coming |
| ULTRAPLAN | Offload planning to Opus 4.6 for 30 min | Coming |
| COORDINATOR_MODE | Multi-agent swarm | Coming |
| DREAM | Nightly memory consolidation | Coming |
| Extended Thinking | Deep reasoning mode | Already available |

---

## 2. The 10 Rules (Our Operating Playbook)

1. **CLAUDE.md is king** — invest 30 min writing a great one
2. **New session per task** — don't let context rot
3. **Read before write** — always
4. **Never read >2,000 lines** — use grep + targeted reads
5. **MEMORY.md under 200 lines** — or it gets cut
6. **Force verification** — build/test after every change
7. **Be specific** — file:line, exact behavior, concrete criteria
8. **Use sub-agents** — parallelism is free (KV cache fork-join)
9. **`/compact` manually** — before auto-compaction destroys your context
10. **If quality drops** — start fresh (you may have been silently downgraded)

---

## 3. What We Built — BlocLabs Claude Plugins

**Repo:** [BloclabsHQ/claude-plugins](https://github.com/BloclabsHQ/claude-plugins)

### Plugin Marketplace (6 Plugins)

| Plugin | For | Skills | Commands | Hooks | ~Tokens |
|--------|-----|--------|----------|-------|---------|
| **fabricbloc-core** | Everyone (required) | 3 | 8 | 5 | ~400 |
| **fabricbloc-eng** | Backend/Go engineers | 15 | 10 | 8 | ~1650 |
| **fabricbloc-design** | Frontend/SwiftUI/React | 2 | 15 | 0 | ~400 |
| **fabricbloc-blockchain** | Solidity/EVM | 2 | 0 | 0 | ~550 |
| **fabricbloc-marketing** | Copy, brand, launch | 3 | 8 | 2 | ~550 |
| **fabricbloc-sales** | Leads, outreach, pipeline | 3 | 8 | 1 | ~500 |

### Core Hooks (Guardrails)

| Hook | Event | What It Does |
|------|-------|-------------|
| secret-scanner | Before writing files | Blocks API keys, tokens, passwords |
| terminology-guard | After writing files | Warns on "user" (use "Creator/Consumer") |
| plan-gate | Before editing code | Warns if no plan exists |
| architecture-guard | After editing code | Checks DDD boundaries |
| context-size-warning | Before bash | Estimates tokens, recommends /compact at 80% |
| file-size-guard | Before read | Warns if file >1500 lines |
| read-before-write | Before edit/write | Warns if file wasn't read first |
| jargon-guard | After writing files | Flags startup buzzwords |
| voice-consistency | After writing files | Checks copy against brand/voice.md |
| outreach-tone-check | After writing files | Catches spam triggers |

### Design Principles

1. **Files as database** — markdown, JSONL, CSV. Git-trackable, grep-searchable, human-editable
2. **Native tools only** — `grep`, `curl`, `jq`, `sed`, `awk`, `gh`. No npm, no Python deps, no SaaS APIs
3. **Warn don't block** — hooks use exit 0 (warn) not exit 2 (block). Humans decide
4. **Start simple** — v1 minimal. Each command does one thing. Humans improve
5. **Token-budget conscious** — new plugins stay under 300 tokens each in system prompt

### Marketing Plugin — `brand/` Convention

```
brand/
├── voice.md          # Brand voice (generated by /voice)
├── keywords.md       # SEO + messaging keywords
├── competitors.md    # Competitive landscape
├── audience.md       # Target personas
└── assets.md         # Taglines, boilerplate
```

### Sales Plugin — `sales/` Convention (JSONL as Database)

```
sales/
├── icp.md              # Ideal Customer Profile
├── leads/leads.jsonl   # One JSON lead per line (greppable!)
├── outreach/drafts/    # Review before sending
├── pipeline/deals.jsonl
└── reports/weekly/
```

---

## 4. What We Built — Atlas Command Dashboard

**Repo:** [agent67-atlas/openclaw-dashboard](https://github.com/agent67-atlas/openclaw-dashboard)
**Stack:** Swift/SwiftUI, macOS native

### Shipped Tabs

| Tab | What | Team Value |
|-----|------|------------|
| Dashboard | Live metrics: 13 agents, 30 cron jobs, 4 clients, uptime | At-a-glance health |
| Sessions | 100 sessions, kind filter, click → full chat thread | Debug "why didn't agent do X?" |
| Cron Jobs | 30 jobs, run history, Run Now, enable/disable | Control automation without CLI |
| Agent Files | Visual editor for SOUL.md, MEMORY.md, AGENTS.md per agent, ⌘S save | Anyone can tune agents |
| Logs | Real-time with level filter + auto-refresh | Live debugging |
| Settings | Gateway URL + token config | Onboarding |

### PRs Merged
- PR #41: Full-screen OfflineView (hide sidebar when disconnected)
- PR #42: Rebrand to "Atlas Command by BlocLabs"
- Terminal tab (feat/terminal-tab) — SwiftTerm dependency, in progress

### Known Issues
- Gateway handshake continuation leak (`SWIFT TASK CONTINUATION MISUSE`) — fix applied, pending test
- KeychainHelper needed UserDefaults fallback for ad-hoc signed dev builds

---

## 5. CLAUDE.md Auto-Audit Pipeline

### Existing Infrastructure
- `atlas-architecture-conformance-auditor` cron — runs Wed 6am MST
- Audits CLAUDE.md files across 3 repos
- Existing audit PRs: [fabric-service-go#28](https://github.com/BloclabsHQ/fabric-service-go/pull/28), [fabric-service-ts#13](https://github.com/BloclabsHQ/fabric-service-ts/pull/13)

### Agreed Direction (Mar 7)
Two-phase pipeline:
1. **Audit** — Score CLAUDE.md against Anthropic spec / our template
2. **Fix** — Spawn Claude Code agent per-repo (`sessions_spawn`, `runtime: "acp"`) to rewrite + open PR

### Pending
- Quality template / golden standard from Cris
- Repo scope decision — current 3 or expand

---

## 6. Context Mode MCP Server

Installed [mksglu/claude-context-mode](https://github.com/mksglu/claude-context-mode) — compresses tool outputs before they hit the context window.

- **98% reduction**: 315 KB → 5.4 KB typical session
- Tools: `batch_execute`, `execute` (sandboxed), `index/search` (FTS5), `fetch_and_index`
- Commands: `/context-mode:stats`, `/context-mode:doctor`, `/context-mode:upgrade`
- Addresses the session token exhaustion problem we hit with SWIFT/EXEC agents

---

## 7. Token Audit Results (Mar 11)

- Workspace injection: **15,163 → 1,206 tokens (92% reduction)**
- 6 files moved to `~/.openclaw/workspace/reference/` (not auto-injected)
- Model recommendations: SCOUT→sonnet, FORGE/SCRIBE→haiku (pending application)

---

## 8. Key Learnings (Operational)

| Learning | Date | Detail |
|----------|------|--------|
| Provider diversity | Feb 27 | Never stack primary + fallback + coding CLI on same provider |
| FORGE has no exec | Feb 28 | Never delegate shell tasks to FORGE |
| Read before write | Apr 1 | Anthropic's internal verify had 29-30% false-claims. We enforce proof. |
| Sub-agents are free | Apr 1 | KV cache fork-join = zero overhead parallelism |
| Silent downgrades | Apr 1 | If quality drops mid-session, model may have switched Opus→Sonnet |
| Context burn | Mar 11 | Long sessions + diffs tool context injection = massive bloat |
| Never guess URLs | Mar 7 | Only share verified facts. "Checking..." if unverified. |
| Fewer plugins = better | Apr 1 | Less system prompt bloat = better Claude performance |

---

## 9. Documents Produced

| Document | Location | Purpose |
|----------|----------|---------|
| Claude Code Mastery Guide | `docs/claude-code-mastery.md` | Full analysis of leaked source |
| Plugins Upgrade Plan | `docs/plans/2026-04-01-claude-plugins-upgrade-plan.md` | v1.2 roadmap: upgrades + marketing + sales |
| Release Notes v1.2 | `docs/drafts/claude-plugins-release-v1.2.md` | Team-facing release announcement |
| Team Guide | `docs/drafts/claude-plugins-team-guide.md` | Onboarding doc for plugin marketplace |
| **This Consolidated Doc** | `docs/claude-code-consolidated.md` | Everything in one place |

---

## 10. What's Next

| Item | Priority | Status |
|------|----------|--------|
| Implement v1.2 plugin upgrades (4 new hooks, 3 new skills) | High | Plan ready, not started |
| Build fabricbloc-marketing plugin | High | Plan ready |
| Build fabricbloc-sales plugin | High | Plan ready |
| Apply token audit model changes | Medium | Recommendations ready |
| CLAUDE.md auto-fix pipeline (2-phase) | Medium | Architecture agreed, awaiting scope |
| Dashboard terminal tab | Medium | Branch exists, blocked by handshake fix |
| Dashboard cron delivery editor | Low | Backlog |
| Dashboard usage/cost charts | Low | Backlog |
| Local MLX inference on Metal (M4 Mac Mini) | Exploratory | Discussed, not started |

---

*Sources: leaked v2.1.88 source analysis, Linas Substack, Latent Space, workspace memory files, session logs*
