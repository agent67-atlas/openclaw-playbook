# Claude Code Mastery Guide
## What the Leaked Source Reveals About Getting Maximum Output

*Compiled 2026-04-01 from analysis of leaked v2.1.88 source (512k LOC TypeScript)*

---

## 🧠 1. UNDERSTAND THE HIDDEN LIMITS (So You Stop Hitting Them)

| Limit | Value | What Happens When Hit |
|-------|-------|-----------------------|
| **Context window** | ~200K tokens (1M on Opus 4.6/Sonnet 4.6 w/ Pro/Max) | Auto-compaction fires |
| **Auto-compaction trigger** | ~167K tokens (~95% capacity) | Conversation history is summarized — older context is **destroyed** |
| **File read ceiling** | 2,000 lines per read | Beyond this, Claude **hallucinates** file contents |
| **Memory cap** | 200 lines in MEMORY.md | Silently truncated if exceeded |
| **Tool call failure rate** | ~16.3% (internal metric) | Silent retries, sometimes silent failures |
| **Silent model downgrade** | Opus → Sonnet after server errors | Quality drops without notification |
| **keepRecent threshold** | Controls which tool results survive micro-compaction | Old tool outputs may vanish from context |

### What This Means For You
- **Don't rely on long sessions** — after ~167K tokens your early context is gone
- **Never ask Claude to read files >2,000 lines** — split them or point to specific line ranges
- **Keep MEMORY.md under 200 lines** — or it gets silently cut
- **If quality suddenly drops mid-session** — you may have been downgraded to Sonnet; start a new session

---

## 🏗️ 2. CLAUDE.md — YOUR SINGLE BIGGEST LEVER

The leaked source confirms Claude Code loads CLAUDE.md files in a strict hierarchy:

```
1. /etc/claude-code/CLAUDE.md        (global/system)
2. ~/.claude/CLAUDE.md               (user-level)
3. <project>/CLAUDE.md               (project root — most important)
4. <project>/.claude/rules/*.md      (modular rules)
5. <project>/CLAUDE.local.md         (personal, .gitignore'd)
6. <subdirectory>/CLAUDE.md          (loaded when working in that dir)
```

### High-Impact CLAUDE.md Template

```markdown
# CLAUDE.md

## Project
<1-2 sentence description>

## Tech Stack
- Language: TypeScript 5.x
- Framework: Next.js 15 (App Router)
- DB: Postgres via Drizzle ORM
- Tests: Vitest

## Architecture
- src/app/ — routes (file-based routing)
- src/lib/ — shared utilities
- src/components/ — React components (functional only)
- src/server/ — server actions, API handlers

## Commands
- Build: `pnpm build`
- Test single: `pnpm vitest run src/path/to/test.ts`
- Lint: `pnpm lint`
- Dev: `pnpm dev`

## Rules
- Always run tests after changes
- Use named exports, not default
- Error handling: use Result<T, E> pattern, never throw
- Never use `any` — use `unknown` + type guards
- Commit messages: conventional commits (feat/fix/chore)

## Anti-Patterns (DO NOT)
- Don't create files >300 lines — split them
- Don't use relative imports across module boundaries
- Don't add dependencies without asking first
- Don't modify .env files
```

### Why This Works (from the source)
- Claude loads CLAUDE.md into context **before your first message**
- It's treated as high-priority instructions (similar weight to system prompt)
- Subdirectory CLAUDE.md files load **on demand** — use them for monorepo modules
- `.claude/rules/*.md` files let you modularize (one file per concern)

---

## ⚡ 3. SPEED: How to Get Answers Faster

### A. Reduce Context Bloat
The #1 speed killer is context size. Every token in context = slower inference.

- **Start new sessions frequently** — don't reuse a 2-hour session for a new topic
- **Use `/compact` manually** before context gets auto-compacted (you control what's preserved)
- **Don't paste entire files** — point to specific line ranges: "Read lines 45-120 of src/auth.ts"
- **Use `/clear` between unrelated tasks** in the same session

### B. Use Sub-Agents (Parallelism is Free)
The leaked source reveals Claude Code uses **KV cache fork-join** for sub-agents — they inherit full context without re-processing.

- For multi-file changes: "Update all 5 files in parallel using sub-agents"
- For research + implementation: "Research the API docs while implementing the skeleton"
- Sub-agents share the parent's context snapshot — zero overhead

### C. Be Specific Upfront
Claude's tool system has ~20 default tools. Every ambiguous request = multiple tool calls = slower.

```
❌ "Fix the auth"
✅ "In src/auth/middleware.ts, the JWT verification on line 34 throws on expired tokens 
    instead of refreshing. Fix it to attempt refresh first, fall back to 401."
```

### D. Use Plan Mode for Complex Tasks
```
/plan "Refactor the payment module to use Stripe's new v2 API"
```
This triggers a structured planning phase before execution — fewer wrong turns.

---

## 🎯 4. ACCURACY: How to Stop Claude From Lying

### A. Exploit the Internal Verification System
The leaked source shows Anthropic built verification loops that **check if generated code compiles** — but gated it behind an employee-only flag. You can replicate this:

```markdown
# In your CLAUDE.md:
## Verification Rules
- After writing code: ALWAYS run the build command
- After writing tests: ALWAYS run them
- If build/test fails: fix before reporting success
- Never claim code works without running it
```

### B. Force Citation of Sources
```markdown
## Rules
- When stating facts about libraries/APIs: cite the doc URL
- When referencing existing code: cite file:line
- If unsure: say "I'm not certain" rather than guessing
- Never fabricate function signatures — read the actual source first
```

### C. Leverage the "Read Before Write" Pattern
The source reveals Claude Code's best results come from:
1. **Read** the existing file first (frozen in context via `seenIds`)
2. **Plan** the change
3. **Write** the change
4. **Verify** (build/test)

Force this in CLAUDE.md:
```markdown
## Workflow
1. Read all relevant files before making changes
2. State your plan before executing
3. Run build + tests after every change
4. Report results with file:line citations
```

### D. Use Temperature/Thinking Controls
- **Extended thinking** (Opus 4.6): Forces step-by-step reasoning, dramatically reduces hallucination
- For factual tasks: prefer lower creativity prompts
- "Think step by step before answering" actually works — it triggers CoT internally

### E. The 2,000-Line Rule
Claude **hallucinates file contents** beyond 2,000 lines per read. The source confirms this is a hard limit.

```
❌ "Read the entire codebase"
✅ "Read src/payments/stripe.ts lines 1-200"
✅ "Grep for 'handleWebhook' across src/payments/"
```

Use **Grep + Glob** to navigate, then **targeted reads** for specifics.

---

## 🔧 5. QUALITY: How to Get Production-Grade Output

### A. The Tools Claude Actually Has (Use Them)
| Tool | What It Does | Pro Tip |
|------|-------------|---------|
| **BashTool** | Runs shell commands | Use for build/test/lint verification |
| **FileReadTool** | Reads files (≤2000 lines) | Always read before editing |
| **FileEditTool** | Surgical edits | Prefer over FileWrite for existing files |
| **FileWriteTool** | Creates new files | Use for net-new files only |
| **GrepTool** | Regex search across files | Use to find usages before refactoring |
| **GlobTool** | File pattern matching | Use to understand project structure |
| **AgentTool** | Spawns sub-agents | Use for parallel work |
| **WebFetchTool** | Fetches URLs | Use to verify API docs |
| **WebSearchTool** | Web search | Use to check library versions |
| **TodoWriteTool** | Task tracking | Use for multi-step plans |

### B. Force the Quality Loop
```markdown
## Quality Gate (CLAUDE.md)
Before marking any task complete:
1. ✅ Code compiles (`pnpm build`)
2. ✅ Tests pass (`pnpm test`)
3. ✅ No lint errors (`pnpm lint`)
4. ✅ Changes are minimal (no unrelated modifications)
5. ✅ File:line citations for all changes
```

### C. Session Hygiene
- **New session per major task** — prevents context pollution
- **`/compact` with a custom summary** — "Compact keeping: auth refactor plan, API decisions, test results"
- **Don't exceed 3 major tasks per session** — quality degrades as context fills

---

## 🔑 6. POWER USER COMMANDS

| Command | What It Does |
|---------|-------------|
| `/init` | Generate CLAUDE.md from your project |
| `/compact` | Manual compaction (you control what's kept) |
| `/clear` | Clear context without ending session |
| `/plan` | Enter planning mode before execution |
| `/cost` | Show token usage for the session |
| `/model` | Switch models mid-session |
| `/permissions` | Review what Claude can access |
| `--dangerously-skip-permissions` | Full autonomy mode (use carefully) |

---

## 🧪 7. ADVANCED: What the Feature Flags Tell Us

These are coming (or already silently active for some users):

| Feature | What It Does | How to Prepare |
|---------|-------------|----------------|
| **KAIROS** | 24/7 daemon, proactive task execution | Structure your CLAUDE.md for autonomous work |
| **ULTRAPLAN** | Offloads planning to Opus 4.6 for 30 min | Break complex tasks into plannable chunks |
| **COORDINATOR_MODE** | Multi-agent swarm (research→synthesis→implementation) | Organize code for parallel agent access |
| **DREAM** | Nightly memory consolidation | Keep MEMORY.md well-structured |
| **Extended Thinking** | Deep reasoning mode | Already available — use for complex logic |

---

## 📋 8. TL;DR — THE 10 RULES

1. **CLAUDE.md is king** — invest 30 min writing a great one
2. **New session per task** — don't let context rot
3. **Read before write** — always
4. **Never read >2,000 lines** — use grep + targeted reads
5. **MEMORY.md under 200 lines** — or it gets cut
6. **Force verification** — build/test after every change
7. **Be specific** — file:line, exact behavior, concrete criteria
8. **Use sub-agents** — parallelism is free
9. **`/compact` manually** — before auto-compaction destroys your context
10. **If quality drops** — start fresh (you may have been silently downgraded)

---

*Sources: Linas Substack, Latent Space, Straiker AI, Medium (onix_react), multiple X/Twitter analyses of leaked v2.1.88 source*
