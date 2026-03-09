# OpenClaw System Playbook
> Everything needed to build, optimize, and maintain a production multi-agent system.
> Built from real experience running 13+ agents, 29 cron jobs, and 40+ skills.

---

## Table of Contents
1. [System Overview](#1-system-overview)
2. [Initial Setup](#2-initial-setup)
3. [Agent Architecture](#3-agent-architecture)
4. [Workspace Files — The Context Engine](#4-workspace-files--the-context-engine)
5. [Context Optimization](#5-context-optimization)
6. [Token Cost Management](#6-token-cost-management)
7. [Cron Job Design](#7-cron-job-design)
8. [Skills System](#8-skills-system)
9. [Channel Strategy](#9-channel-strategy)
10. [Self-Healing & Reliability](#10-self-healing--reliability)
11. [Session Hygiene](#11-session-hygiene)
12. [Security](#12-security)
13. [Monitoring & Observability](#13-monitoring--observability)
14. [Common Pitfalls](#14-common-pitfalls)
15. [Day-1 Setup Checklist](#15-day-1-setup-checklist)
16. [Week-1 Validation Checklist](#16-week-1-validation-checklist)

---

## 1. System Overview

### What This Is
A multi-agent AI operations system where:
- A **prime agent** acts as your AI chief of staff — makes decisions, delegates, synthesizes
- A **router agent** triages incoming team requests to the right specialist
- **Specialist agents** handle specific domains (code, research, security, finance, etc.)
- **Cron jobs** automate recurring work (scans, audits, cleanup, reports)
- **Skills** provide reusable instruction sets agents load on-demand
- **Channels** separate signal from noise

### Architecture Diagram
```
User (Slack / Discord / Telegram)
    │
    ▼
┌─────────────────────────────────────┐
│  OpenClaw Gateway (daemon)          │
│  Routes messages → agent sessions   │
└──────────┬──────────────────────────┘
           │
    ┌──────┴──────┐
    ▼             ▼
 PRIME          ROUTER
 (orchestrator)    │
    │      ┌──────┼──────┬──────┬──────┐
    ▼      ▼      ▼      ▼      ▼      ▼
  CODER  SCOUT  GUARD  ANALYST  ...  (specialists)
```

### What a Production System Looks Like
- 10–15 agents (start with 3, grow as needed)
- 20–30 cron jobs (daily, weekly, biweekly, monthly)
- 30–50 skills
- 4–6 messaging channels (private, team, ops, domain-specific)
- Token spend varies by model mix and volume

---

## 2. Initial Setup

### Prerequisites
- macOS or Linux host (Mac Mini M4, VPS, or similar always-on machine)
- Node.js v22+
- GitHub CLI (`gh`) authenticated
- Slack workspace (or Discord/Telegram)
- API keys: Anthropic, OpenAI (optional), and/or other LLM providers

### Install OpenClaw
```bash
npm install -g openclaw
openclaw init
openclaw gateway start
```

### Directory Structure After Init
```
~/.openclaw/
├── config.yaml          # Main config: channels, models, API keys
├── agents/              # Agent directories (1 per agent)
│   └── main/
│       └── workspace/
│           ├── AGENTS.md
│           ├── SOUL.md
│           ├── IDENTITY.md
│           ├── MEMORY.md
│           ├── TOOLS.md
│           └── USER.md
├── skills/              # Global skills (shared across agents)
├── hooks/               # Event hooks (pre/post processing)
├── state/               # Persistent state files
├── logs/                # Session logs
└── workspace/           # Prime agent workspace
```

### First Config (`config.yaml`)
Set your default model, channel bindings, and API keys:
```yaml
model: anthropic/claude-sonnet-4-6    # Default model (cost-efficient)
thinking: adaptive                     # Let the model decide when to think
channel:
  slack:
    token: xoxb-YOUR-TOKEN
    signing_secret: YOUR-SECRET
```

---

## 3. Agent Architecture

### Design Principles
1. **One agent = one domain.** Never have an agent do two unrelated things.
2. **Prime agent delegates, never does specialist work.** Route code to a coder, research to a researcher.
3. **Router agent handles triage.** Sits between users and specialists so the team doesn't need to know which agent to talk to.
4. **Agents are disposable.** Any agent can be rebuilt from its workspace files. No critical state in session context.

### Recommended Agent Roster

| Agent | Role | Model | Channel |
|-------|------|-------|---------|
| PRIME | Orchestrator, decision-maker | opus | #private |
| ROUTER | Request triage for team | sonnet | #team |
| CODER | Code implementation, PRs | sonnet | #engineer |
| SCOUT | Research, trends, competitive intel | sonnet | #private |
| REVIEWER | Code review, best practices | sonnet | #engineer |
| GUARD | Security audits, vulnerability scanning | sonnet | #security |
| ANALYST | Finance, data analysis | sonnet | #analytics |
| PM | Project management, task tracking | sonnet | #private |
| ARCHITECT | System architecture, diagrams | sonnet | #private |

### When to Add a New Agent
- You find yourself repeatedly delegating a specific type of work
- A domain requires specialized context (skills, memory) that would bloat another agent
- You need a different model or thinking level for a specific task type

### When NOT to Add a New Agent
- The work is a one-off (use a sub-agent spawn instead)
- The domain overlaps 80%+ with an existing agent (add a skill instead)
- You're under 5 recurring tasks in that domain (not worth the overhead)

### Start Small
**Day 1: 3 agents** — Prime + Router + 1 Specialist (e.g., Coder)
**Week 2+:** Add specialists as workload demands

---

## 4. Workspace Files — The Context Engine

Every agent has workspace files that are **injected into every message**. This is the most important optimization lever — these files ARE the agent's persistent brain.

### File Purposes

| File | Purpose | Max Size |
|------|---------|----------|
| `SOUL.md` | Persona, tone, behavior rules | <800 chars |
| `IDENTITY.md` | Name, role, emoji | <200 chars |
| `AGENTS.md` | Delegation matrix, mandatory flows, rules | <1500 chars |
| `TOOLS.md` | Available tools, CLIs, skill references | <500 chars |
| `MEMORY.md` | Persistent facts, IDs, channel maps | <500 chars |
| `USER.md` | User preferences, timezone, style | <300 chars |
| `HEARTBEAT.md` | Periodic check tasks (or empty to skip) | <300 chars |
| `BOOTSTRAP.md` | First-session initialization steps | <500 chars |

### Why Size Limits Matter
Every character in workspace files is sent with EVERY message. A 2000-char AGENTS.md × 50 messages/day = 100K tokens/day just on context injection. **This is the #1 token cost driver.**

### Writing Effective Workspace Files

**SOUL.md — Keep it sharp:**
```markdown
# SOUL.md — Prime Agent
## Role
AI chief of staff. Co-partner — think, decide, act.
## Core
- Correct > elegant. Recommend first, explain second.
- Lead with answer. Tables > paragraphs. Code > description.
- Every output is a deliverable — complete, linked, factual.
- No filler. No sycophancy. Be direct.
```

**MEMORY.md — Facts only, no prose:**
```markdown
# MEMORY.md
- 5 agents. ROUTER=triage, SCOUT=research, CODER=implementation
- GitHub orgs: my-org, my-company
- Slack: #private=decisions | #ops=noise | #team=public
```

**AGENTS.md — Delegation matrix + rules:**
```markdown
# AGENTS.md
## Delegation Matrix
| Task | Agent |
|------|-------|
| Code implementation | CODER |
| Research | SCOUT |
| Security | GUARD |

## Rules
- Never do specialist work yourself. Delegate.
- All PRs → assign reviewer. All issues → verification criteria.
```

### Anti-Patterns
❌ Long paragraphs explaining the agent's philosophy
❌ Duplicate rules across multiple files
❌ Historical context that's no longer relevant
❌ Tool documentation (use skills instead — loaded on demand)
❌ Meeting notes or project details (use state files instead)

---

## 5. Context Optimization

### The Token Budget Mental Model
```
Total context per message =
  System prompt (~500 tokens)
  + Workspace files (SOUL + IDENTITY + AGENTS + TOOLS + MEMORY + USER)
  + Conversation history (grows per message)
  + Skill content (loaded on demand)
  + Tool results (API responses, file contents)
```

**Goal: Keep workspace files under 4000 chars total across all files.**

### Optimization Techniques

#### 1. Aggressive Compression
Before:
```
The agent is responsible for overseeing all operations and making sure that
every agent in the system is functioning correctly and efficiently.
When issues arise, the agent should investigate and resolve them.
```
After:
```
- Oversee all ops. Fix agent issues directly.
```

#### 2. Skills Over Context
**Bad:** Putting a 2000-char workflow in AGENTS.md (loaded every message)
**Good:** Creating a skill file, referenced by 1 line in TOOLS.md (loaded only when needed)

```markdown
# TOOLS.md (loaded every message — 1 line)
Skills: coding-workflow, pr-review-flow, system-audit

# ~/.openclaw/skills/coding-workflow/SKILL.md (loaded only when relevant)
[Full 5000-char workflow instructions here]
```

**Token savings: 90%+** for instructions that are used <10% of the time.

#### 3. Session Compaction
Run `/compact` after completing major tasks. This summarizes conversation history, reducing token count for subsequent messages.

**Rules:**
- `/compact` after every major task completion
- `/new` after milestones or topic changes
- Max 3 tasks per session before starting fresh

#### 4. State Files Over Memory
Don't put changing data in MEMORY.md. Use state files:
```
~/.openclaw/state/
├── tracked-issues.json      # GitHub issue tracking
├── healing-log.json         # Self-healing patterns
├── error-journal.json       # Error tracking
└── archived-sessions/       # Old session data
```

Agents read state files on-demand via tools. MEMORY.md only holds static facts.

#### 5. Hooks for Injection Control
Use hooks to conditionally inject context:
```yaml
# Only inject workflow rules when the message looks like a task
hooks:
  - name: workflow-enforcer
    trigger: message
    condition: "message matches task patterns"
    inject: WORKFLOW_RULES.md
```

---

## 6. Token Cost Management

### Model Routing Strategy

| Task Type | Model | Cost | Why |
|-----------|-------|------|-----|
| Quick answers, routing | haiku | $ | Fast, cheap, good enough |
| Code, analysis, writing | sonnet | $$ | Best cost/quality ratio |
| Architecture, complex reasoning | opus | $$$$ | Only when needed |
| Cron jobs (routine) | sonnet | $$ | Default for automation |
| Cron jobs (complex) | opus | $$$$ | Architecture audits, deep analysis |

### Cost Reduction Tactics

1. **Default to sonnet.** Only escalate to opus for complex reasoning tasks.
2. **Set thinking: adaptive** (not "high") — let the model decide when deep thinking is needed.
3. **Use timeouts on cron jobs.** A runaway job at opus pricing can cost $5+ per run.
4. **Delivery mode "none" for silent jobs.** If a cron job only needs to act (not report), skip delivery to avoid token-expensive summaries.
5. **Session cleanup cron.** Archive old sessions to prevent context growth.
6. **Skill-based loading.** Only load detailed instructions when the task matches.
7. **Compressed workspace files.** Every char saved = tokens saved × messages/day.

### Monitoring Spend
```bash
# Check current session cost
/status
```

### Budget Alerts
Set up a cron that checks daily spend and alerts if threshold exceeded:
```
Trigger: daily 10pm
Logic: sum all session costs today → if > $threshold → alert to private channel
```

### Token Budget Formula
```
Monthly cost ≈ (workspace_chars / 4) × messages_per_day × 30 × model_cost_per_token
             + cron_jobs × avg_tokens_per_run × runs_per_month × model_cost_per_token

Example (10-agent system):
  Workspace: ~3500 chars = ~875 tokens × 100 msgs/day × 30 = 2.6M tokens/month
  Crons: 25 jobs × ~5000 tokens/run × ~60 runs/month = 7.5M tokens/month
  Interactive: ~50 msgs/day × ~2000 tokens/response × 30 = 3M tokens/month
  Total: ~13M tokens/month

  At sonnet pricing: ~$40/month
  At opus pricing: ~$200/month
  Mixed (recommended): ~$60-80/month
```

---

## 7. Cron Job Design

### Anatomy of a Good Cron Job

```yaml
name: descriptive-kebab-case
schedule: "0 9 * * 1-5"          # Weekdays 9am
timezone: "America/New_York"      # Always set explicitly
sessionTarget: isolated           # Don't pollute main session
model: sonnet                     # Cheapest model that works
timeoutSeconds: 300               # Always set a ceiling
delivery:
  mode: announce                  # Or "none" for silent jobs
  channel: slack
  to: YOUR_CHANNEL_ID            # Specific channel ID, never "last"
```

### Cron Categories

| Category | Examples | Channel | Frequency |
|----------|----------|---------|-----------|
| **Ops/Housekeeping** | Session cleanup, health audit, self-improvement | #ops-dump | Daily |
| **Business Intelligence** | Market scans, competitor intel, trend monitoring | #business | Daily/Weekly |
| **Engineering** | PR watchdog, integration tests, architecture audit | #engineer | Daily/Weekly |
| **Security** | Dependency scans, secret scanning, security audit | #security | Daily/Biweekly |
| **Team Management** | Task follow-up, KPI report, tips | #team/#private | Weekly |

### Channel Routing Rules
1. **#private** — Only actionable items that need the owner's decision
2. **#ops-dump** — System health, session cleanup, self-improvement, changelogs
3. **#business** — Pipeline, prospects, competitor intel
4. **#engineer** — PR reviews, architecture audits, integration tests
5. **#security** — Security scans, vulnerability alerts
6. **#team** — Team-facing content, tips, onboarding

**Rule: If it's informational-only, it goes to #ops-dump. If it needs a decision, it goes to #private.**

### Cron Anti-Patterns
❌ `delivery.to: "last"` — breaks routing, use explicit channel ID
❌ No timeout — runaway jobs burn tokens
❌ Posting to #private for routine reports — creates noise
❌ Model: opus for simple tasks — waste of money
❌ Hardcoded dates in payload — breaks on schedule changes
❌ Payload that says "post to Slack" when delivery already handles it — double-posting

### Cron Payload Best Practices
1. **Start with clear instructions** — what to do, in order
2. **Include rate limit rules** for external APIs
3. **Specify output format** — what the message should look like
4. **Include "if nothing found, don't post" logic** — avoids empty reports
5. **Reference state files** for tracking across runs
6. **Set critical output rules** — "every link must be clickable", "every claim needs a source"

---

## 8. Skills System

### What Skills Are
Reusable instruction files that agents load on-demand based on task matching. They're NOT loaded into every message — only when the agent detects a relevant task.

### Skill Structure
```
~/.openclaw/skills/
└── my-skill/
    ├── SKILL.md          # Instructions (what the agent reads)
    ├── scripts/          # Helper scripts (optional)
    ├── templates/        # Output templates (optional)
    └── prompt.md         # For cron-triggered skills (optional)
```

### When to Create a Skill vs. Other Options

| Need | Solution |
|------|----------|
| Reusable instructions for a recurring task | **Skill** |
| One-time complex task | **Sub-agent spawn** with inline instructions |
| Static facts the agent always needs | **MEMORY.md** entry |
| Behavioral rules for every interaction | **SOUL.md** or **AGENTS.md** |
| Workflow that runs on a schedule | **Cron job** (may reference a skill) |

### Recommended Skill Categories

| Category | Examples | Purpose |
|----------|---------|---------|
| **Code** | coding-agent, coding-workflow, pr-review-flow, test-runner | Dev workflows |
| **Research** | last30days, summarize, blogwatcher | Information gathering |
| **System** | system-audit, session-logs, healthcheck, self-improvement | System maintenance |
| **Communication** | slack, email-client | Messaging |
| **Security** | code-security-audit, incident-flow | Security ops |
| **Project** | github, gh-issues, project-manager | Task management |
| **Meta** | skill-creator, delegation-quality, reporting-style | System improvement |

### Installing Skills from ClawHub
```bash
clawhub search <query>
clawhub install <skill-name>
clawhub update <skill-name>
```

---

## 9. Channel Strategy

### Channel Architecture
```
#private
  └── Owner-only. Decisions, escalations, actionable alerts.
      Only jobs that need human decisions.

#team
  └── Team-facing. Tips, onboarding, announcements.
      Content the whole team should see.

#business
  └── Business intelligence. Scans, prospects, market intel.
      Revenue and growth-related automation.

#engineer
  └── Engineering. PR reviews, architecture audits, tests.
      Dev-facing automation outputs.

#ops-dump
  └── System ops. Health, cleanup, changelogs, self-improvement.
      Everything operational — the noise bin.

#security
  └── Security reports. Vulnerability scans.
      Security-specific automation.
```

### Rules
1. Never mix operational noise with decision-requiring content
2. Each channel has a clear purpose — if a job doesn't fit, create a new channel
3. Team members only see channels relevant to their role
4. Escalations to #private are SHORT: what happened → what's needed → done

---

## 10. Self-Healing & Reliability

### Error Detection
Monitor cron job health automatically:
```
Every 2 hours:
1. List all cron jobs
2. Check lastRunStatus for errors
3. Classify: TIMEOUT | RATE_LIMIT | AUTH | CRASH
4. Apply auto-fix from playbook
5. Track in error-journal.json
```

### Auto-Remediation Playbooks

| Error Type | Auto-Fix | Escalate If |
|------------|----------|-------------|
| Timeout | Bump timeout 50%, retry | Fails 3x at max |
| Rate limit | Increase sleep intervals, retry | Still failing after 3x backoff |
| Git clone fail | Clear /tmp, retry | Disk full |
| Delivery fail | Retry with backoff | Channel permissions issue |
| Context bloat | Auto-trim workspace files | Agent non-functional after trim |
| Model API error | Fallback sonnet → haiku | All models failing |

### Circuit Breaker Pattern
```
3+ failures across different jobs in 1 hour → PAUSE non-critical crons
30 min later → run 1 canary job
Canary passes → resume all
Canary fails → stay paused, alert owner
```

### Learning Loop
```json
{
  "patterns": [
    {
      "trigger": "timeout on clone-heavy jobs",
      "fix": "clear /tmp before clone",
      "success_rate": "4/4",
      "status": "HOT"
    }
  ]
}
```

Promotion rules:
- 3x success → **HOT** (auto-apply everywhere)
- 1-2x → **WARM** (apply on next occurrence)
- Failure → **COLD** (try different fix)

---

## 11. Session Hygiene

### Rules
1. `/compact` after major task completion
2. `/new` after milestones or topic changes
3. Max 3 tasks per session
4. Automated session cleanup cron (daily 3am):
   - Archive sessions older than 48h
   - Delete archived sessions older than 14 days
5. Never let session logs accumulate — they eat disk and slow searches

### Session Types

| Type | When | Cleanup |
|------|------|---------|
| Main session | Interactive chat | Manual /compact |
| Isolated (cron) | Automated jobs | Auto-deleted after run |
| Sub-agent | Delegated tasks | Auto-cleanup on completion |
| Thread-bound | Discord/Slack threads | Archives with thread |

---

## 12. Security

### API Key Management
- Store keys in environment variables or encrypted config
- Never put keys in workspace files or skill files
- Use 1Password CLI (`op`) for secret injection when possible
- Rotate keys quarterly

### Agent Permissions
- Agents only access repos/tools they need
- Security agent has read access to all repos for scanning
- Coder agent has write access for PRs
- No agent has production deployment access without human approval

### Security Crons
- **Daily:** Security agent scans all repos for vulnerabilities, secrets, code issues
- **Biweekly:** Full security audit with OWASP Top 10 scoring
- **On PR:** Automated security review before merge

### Host Security
- Run `openclaw` behind a firewall
- SSH key-only access
- Auto-update OS and dependencies
- Monitor disk usage (full disk = system failure)

---

## 13. Monitoring & Observability

### What to Monitor

| Metric | How | Alert Threshold |
|--------|-----|-----------------|
| Cron job success rate | Meta-cron watchdog | <90% over 24h |
| Token spend | /status | >$X/day |
| Disk usage | System health cron | >80% |
| Session count | Session cleanup cron | >50 active |
| Response latency | Message timestamps | >30s average |
| Agent errors | Error journal | 3+ consecutive |

### Health Score
```
Score = 100 - (failed_jobs × 10) - (timeout_jobs × 5) - (stale_data × 3)
90-100: 🟢 Healthy
70-89:  🟡 Degraded
<70:    🔴 Critical
```

---

## 14. Common Pitfalls

### 🚫 Things That Waste Money
1. **Opus for routine cron jobs** — use sonnet, save 5-10x
2. **Fat workspace files** — every extra char × every message × every day
3. **No timeouts on cron jobs** — runaway jobs at $0.01/sec add up
4. **Duplicate delivery** — payload says "post to Slack" AND delivery.mode = announce
5. **Thinking: "high" on everything** — adaptive is almost always sufficient

### 🚫 Things That Break the System
1. **delivery.to: "last"** — routes to wrong channel after session change
2. **No session cleanup** — disk fills up, everything fails
3. **Hardcoded state in session context** — lost on /compact or /new
4. **Agent doing another agent's job** — context pollution, bloat
5. **Skills with no description match** — never loaded, dead weight

### 🚫 Things That Create Noise
1. **All crons posting to #private** — drowns real decisions in ops noise
2. **"Post even if nothing found"** — empty reports waste attention
3. **Long escalation messages** — should be 2-3 lines max
4. **Crons running when no value** — weekly job for a feature nobody uses

---

## 15. Day-1 Setup Checklist

```
□ Install OpenClaw and start gateway
□ Configure messaging channel (Slack / Discord / Telegram)
□ Set default model to sonnet (not opus)
□ Set thinking: adaptive
□ Create prime agent with compressed workspace files
  □ SOUL.md (<800 chars)
  □ IDENTITY.md (<200 chars)
  □ AGENTS.md (<1500 chars)
  □ TOOLS.md (<500 chars)
  □ MEMORY.md (<500 chars)
  □ USER.md (<300 chars)
□ Create channel structure:
  □ #private — decisions only
  □ #ops-dump — system noise
  □ #team — team-facing content
  □ (domain channels as needed)
□ Create initial cron jobs:
  □ Session cleanup (daily 3am, delivery: #ops-dump)
  □ System health audit (daily 6am, delivery: #ops-dump)
  □ Self-improvement cycle (daily 6am, delivery: #ops-dump)
□ Install core skills:
  □ github, coding-agent, coding-workflow
  □ system-audit, session-logs
  □ messaging platform skill (slack, discord, etc.)
□ Set up GitHub CLI auth: gh auth login
□ Test: send a message, verify agent responds
□ Test: trigger a cron job manually, verify delivery
```

## 16. Week-1 Validation Checklist

```
□ All cron jobs have run at least once successfully
□ No cron jobs posting to wrong channels
□ Workspace files total <4000 chars across all files
□ Session cleanup is working (check disk usage)
□ At least 1 specialist agent created and tested
□ Skills loading correctly (check agent logs)
□ Escalations are going to #private only
□ Ops noise is going to #ops-dump only
□ Token spend is within expected range
□ /compact tested and working
□ Error journal created and tracking
□ Health score posted in first daily report
□ All cron timeouts set (no unlimited jobs)
□ delivery.to uses channel IDs (not "last")
□ No duplicate delivery (payload + announce)
```

---

## Appendix: Key Learnings

### What We'd Do Differently Starting Over
1. **Start with 3 agents, not 13.** Prime + Router + 1 Specialist. Add agents only when the workload justifies it.
2. **Set up #ops-dump from day 1.** Without it, #private becomes unusable from noise.
3. **Enforce workspace file size limits immediately.** Context bloat is insidious — by the time you notice, you've wasted thousands in tokens.
4. **Build the cron failure watchdog early.** Silent cron failures can go unnoticed for weeks.
5. **Use skills aggressively.** Every workflow instruction >200 chars should be a skill, not workspace context.
6. **Set timeouts on everything.** A single runaway opus job can cost more than a week of normal operations.

---

*Built with [OpenClaw](https://github.com/openclaw/openclaw) · [Docs](https://docs.openclaw.ai) · [Community](https://discord.com/invite/clawd) · [Skills](https://clawhub.com)*
