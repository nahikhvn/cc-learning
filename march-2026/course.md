# Claude Code Mastery Guide — March 2026

Verified against the official docs at code.claude.com. Community power-user patterns (Boris Cherny, Shrivu Shankar, etc.) are included where they complement the docs, clearly labeled as such.

---

## The Core Mental Model

Claude Code is a **stateless agent**. Every session starts from zero. It knows nothing about your codebase until you tell it. The game is context engineering — right information, right place, right time, irrelevant information kept out.

Three pillars: **Context** (what Claude knows), **Control** (what Claude can do), **Verification** (how you know it worked).

---

## Phase 1: CLAUDE.md & Context Control

This is the foundation everything else builds on. Get this right and everything downstream works better.

### What CLAUDE.md Is

A markdown file Claude reads at the start of every session. It gives Claude persistent context it can't infer from code alone — build commands, code style, workflow rules, project architecture.

Claude treats it as **context, not enforced configuration**. How you write instructions affects how reliably Claude follows them. Specific and concise beats long and comprehensive.

### The Memory Hierarchy (Top to Bottom)

| Location | Scope | Git? | Loaded When |
|---|---|---|---|
| `~/.claude/CLAUDE.md` | All your projects (personal defaults) | No | Always at launch |
| `./CLAUDE.md` or `./.claude/CLAUDE.md` | Project-wide (team-shared) | Yes | Always at launch |
| `CLAUDE.local.md` | Personal per-project overrides | No (.gitignore it) | Always at launch |
| `.claude/rules/*.md` | Project rules (can be scoped to file paths) | Yes | At launch, or on-demand if path-scoped |
| `subdirectory/CLAUDE.md` | Scoped to that directory | Yes | On-demand when Claude works in that dir |

More specific locations take precedence over broader ones.

### Writing Effective Instructions

**Target under 200 lines per CLAUDE.md file.** Longer files consume more context and reduce adherence. If it's growing, split using imports or `.claude/rules/` files.

**What to include (WHAT → WHY → HOW):**

- **WHAT**: Tech stack, project structure. Especially important in monorepos — tell Claude what the apps are, what shared packages are, where everything lives.
- **WHY**: Purpose of the project and each major part.
- **HOW**: Commands to build, test, lint, verify. How Claude should verify its own changes.
- **Mistakes to avoid**: Only document what Claude gets wrong. If Claude already does something correctly, delete the instruction.

**Writing rules that stick:**

- Be concrete enough to verify: "Use 2-space indentation" not "Format code properly."
- Always give alternatives with negations: "Never use --foo-bar; prefer --baz instead."
- Don't embed entire files. Point to them: "For API details, see `docs/api-reference.md`."

**What NOT to include:**

- Things Claude already does correctly without being told.
- Specialized knowledge that's only relevant 10% of the time (move to skills or rules).
- Entire file contents (use `@` imports instead).

### New: `@` Imports in CLAUDE.md

CLAUDE.md files can pull in other files using `@path/to/file` syntax. Imported files are expanded and loaded into context at launch. Supports recursive imports up to 5 hops deep.

```markdown
See @README.md for project overview and @package.json for available npm commands.

# Additional Instructions
- git workflow @docs/git-instructions.md
```

Relative paths resolve from the file containing the import, not from your working directory.

### New: `.claude/rules/` Directory

All `.md` files in `.claude/rules/` are loaded automatically as project memory. They can be **path-scoped** using YAML frontmatter:

```markdown
---
paths:
  - "src/api/**/*.ts"
---
# API Development Rules
- All API endpoints must include input validation
- Use the standard error response format from `src/utils/errors.ts`
```

Rules without a `paths` field load unconditionally. Path-scoped rules trigger only when Claude reads files matching the pattern. Supports glob patterns and brace expansion (`*.{ts,tsx}`).

Use rules to keep your root CLAUDE.md focused. Move domain-specific instructions into rules files.

### Auto Memory

Claude also builds auto memory as it works — saving learnings like build commands, debugging insights, and your preferences across sessions without you writing anything. Enabled by default. Toggle with `/memory`. The first 200 lines of MEMORY.md are loaded at session start.

This is complementary to CLAUDE.md, not a replacement. CLAUDE.md is what you control; auto memory is what Claude learns on its own.

### Context Management During Sessions

| Action | When to Use |
|---|---|
| `/clear` | Switching to a completely different task. Wipes conversation context. |
| `/compact` | Same task but conversation is getting long. Summarizes and compresses. |
| Customize compaction | Add to CLAUDE.md: "When compacting, always preserve the full list of modified files and any test commands." |
| Scope with file references | "Look at `src/auth/oauth.ts` and refactor the token refresh" beats "fix the auth code." |
| Use `@file` in prompts | Include file content directly in your prompt without waiting for Claude to read it. |
| Subagents for research | "Use subagents to investigate how our auth system handles token refresh." Keeps exploration out of your main context. |

### Power User Tips: Context Control

**Boris Cherny — The Compounding Engineering Loop:** His team shares a single CLAUDE.md for their repo, checked into git. The whole team contributes multiple times a week. Anytime they see Claude do something incorrectly, they add it to CLAUDE.md so Claude knows not to do it next time. During code review, he tags `@claude` on coworkers' PRs to add corrections to CLAUDE.md as part of the PR itself. Over weeks, the file becomes an incredibly precise instruction set. This is universally cited as the single highest-ROI practice.

**Boris Cherny — Model choice:** He uses Opus with thinking for everything. Even though it's bigger and slower than Sonnet, since you steer it less and it's better at tool use, it's almost always faster end-to-end than a smaller model.

**Shrivu Shankar — CLAUDE.md size:** His team's monorepo CLAUDE.md is ~13KB and strictly maintained. It only documents tools and APIs used by 30%+ of engineers. Everything else goes in product-specific or library-specific markdown files. They allocate an effective max token budget for it.

**Ashley Ha — The 60% rule:** Never exceed 60% context. Split work into 4 phases: Research → Plan → Implement → Validate. Clear context between each. Save plans and notes to external files (e.g., `tasks/todo.md`) so they persist across `/clear`.

---

## Phase 2: Built-in Commands & Keyboard Shortcuts

### Keyboard Shortcuts

| Key | Action |
|---|---|
| `Esc` | Stop Claude mid-generation |
| `Esc` twice | Rewind / undo last message |
| `Shift+Tab` | Cycle permission modes: Normal → Plan → Auto-accept |
| `Tab` | Accept prompt suggestion, or toggle thinking |
| `Shift+Enter` | Newline (works natively in iTerm2, WezTerm, Ghostty, Kitty; run `/terminal-setup` for others) |
| `Ctrl+R` | Reverse search through input history |
| `Ctrl+O` | Toggle verbose mode (see hook output) |
| `Up/Down` | Navigate input history |
| `\` + Enter | Alternative newline in any terminal |
| `?` | Show available shortcuts for your environment |
| `/keybindings` | Remap any keyboard shortcut |
| `/vim` | Enable vim-style editing |

### Permission Modes (The Shift+Tab Cycle)

- **Normal (Ask):** Claude proposes changes and waits for approval. Default.
- **Plan Mode:** Claude describes what it will do, researches, and plans — but makes no changes. Use this to go back and forth on approach before any code is written.
- **Auto-accept:** Claude makes edits without asking. Switch to this after you've agreed on a plan.

**The core workflow:** Start in Plan mode → refine the plan → switch to auto-accept → let Claude execute.

### Power User Tips: Plan Mode & Interaction

**Boris Cherny — Plan mode is default:** Most of his sessions start in Plan mode. If his goal is to write a PR, he uses Plan mode and goes back and forth with Claude until he likes the plan. From there, he switches to auto-accept and Claude can usually one-shot the implementation. A good plan is really important.

**Boris Cherny — Verification is the #1 tip:** Probably the most important thing to get great results — give Claude a way to verify its work. If Claude has that feedback loop, it 2-3x the quality of the final result. Verification looks different for each domain: running a bash command, a test suite, testing in a browser or phone simulator. Invest in making this rock-solid.

**Community consensus — The interview pattern:** For complex features, start with: "I want to build [brief description]. Interview me in detail. Ask about technical implementation, UI/UX, edge cases, concerns, and tradeoffs. Don't ask obvious questions, dig into the hard parts. Keep interviewing until we've covered everything, then write a complete spec to SPEC.md." Then start a fresh session to execute the spec with clean context.

**Community consensus — Correct early and fast:** Don't let Claude go down the wrong path. Interrupt with `Esc` and redirect immediately. The best results come from tight feedback loops, not waiting for Claude to finish. If something goes sideways, STOP and re-plan — don't keep pushing.

### Essential Built-in Commands

| Command | What it does |
|---|---|
| `/init` | Generate a starter CLAUDE.md from your project structure |
| `/clear` | Wipe conversation context |
| `/compact` | Summarize and compress long context |
| `/context` | View what's loaded (skills, agents, token counts). Check for warnings about excluded skills. |
| `/memory` | Open any memory file in your editor |
| `/resume` | Interactive session picker (press `R` to rename, see git branch, metadata) |
| `/rename` | Rename current session for later findability |
| `/continue` or `--continue` | Resume most recent conversation in current directory |
| `/permissions` | Configure allowed commands with wildcard syntax |
| `/hooks` | Interactive hook configuration |
| `/agents` | Create/manage custom agents |
| `/sandbox` | OS-level file and network isolation |
| `/model` | Switch models |
| `/config` | General configuration (theme, suggestions, etc.) |
| `/terminal-setup` | Configure Shift+Enter for VS Code, Alacritty, Zed, Warp |
| `/plugin` | Browse plugin marketplace |
| `/doctor` | Diagnose issues |
| `/usage` | Check plan usage |

### Bundled Skills (Built-in, Prompt-based)

These ship with Claude Code and appear alongside built-in commands:

| Skill | What it does |
|---|---|
| `/simplify` | Reviews your recent changes for code reuse, quality, and efficiency. Spawns 3 parallel review agents. |
| `/batch <instruction>` | Orchestrates large-scale parallel changes. Decomposes work into 5–30 units, spawns one agent per unit in isolated git worktrees. |
| `/debug` | Debugging workflow |

### Thinking Levels

Claude Code has built-in keyword detection that allocates different thinking token budgets. **These only work in Claude Code** — not in claude.ai web chat or the API.

| Trigger Phrases | Budget | Use For |
|---|---|---|
| "think" | ~4,000 tokens | Quick reasoning, simple refactors |
| "think hard", "think more", "think deeply", "think a lot", "megathink" | ~10,000 tokens | API design, debugging, moderate complexity |
| "think harder", "think really hard", "think very hard", "think longer", "ultrathink" | ~32,000 tokens | Architecture, critical migrations, complex multi-file changes |

Drop the keyword naturally into your prompt: "Ultrathink about how to refactor this auth module." It can go anywhere in the prompt. Thinking mode is enabled by default for Opus.

**Don't use ultrathink as a default.** Start with "think" and escalate only when the response is too shallow. Simple tasks need no thinking keyword at all.

---

## Phase 3: Hooks

Hooks are scripts that run automatically at specific points in Claude's workflow. Unlike CLAUDE.md instructions (advisory), hooks are **deterministic** — they guarantee the action happens every time with zero exceptions.

### Hook Events

| Event | Fires When | Common Use |
|---|---|---|
| `PreToolUse` | Before Claude uses a tool | Block writes to protected files, validate commands |
| `PostToolUse` | After Claude uses a tool | Auto-format code after every edit, run linter |
| `Notification` | Claude needs your input | Desktop notifications so you can switch away |
| `Stop` | Claude finishes responding | Trigger verification agent, run test suite |
| `SessionStart` | Session begins | Inject context, set up environment |
| `SessionEnd` | Session ends | Clean up temp files |
| `Setup` | Triggered via `--init` / `--maintenance` flags | Repository setup and maintenance |

### Hook Types

- **`command`** — Run a shell command (most common)
- **`http`** — POST event data to a URL
- **`prompt`** — Single-turn LLM evaluation for judgment-based decisions
- **`agent`** — Multi-turn verification with tool access

### Creating Hooks

Fastest way: `/hooks` interactive menu. Or edit `.claude/settings.json` directly. Or ask Claude: "Write a hook that runs eslint after every file edit."

### Practical Examples

**Auto-format after edits (Boris Cherny's key hook):**
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "prettier --write $FILENAME"
          }
        ]
      }
    ]
  }
}
```

**Desktop notification when Claude needs input:**
Configure via `/hooks` → select `Notification` → `+ Match all`. This lets you run parallel sessions and switch away without checking the terminal.

**Block edits to protected files:**
Use a `PreToolUse` hook with a matcher on `Edit|Write` that checks if the file is in a protected directory and returns a non-zero exit code to block.

### Key Details

- Hooks communicate through stdin (JSON), stdout, stderr, and exit codes.
- Hook timeout is 10 minutes by default, configurable per hook with `timeout` field.
- `PostToolUse` hooks **cannot undo actions** — the tool has already executed.
- Matchers are case-sensitive.
- Toggle verbose mode with `Ctrl+O` to see hook output, or run `claude --debug`.

### Power User Tips: Hooks

**Boris Cherny — The formatting hook:** His team uses a PostToolUse hook to format Claude's code. Claude usually generates well-formatted code out of the box, and the hook handles the last 10% to avoid formatting errors in CI later. This is one of the highest-value hooks you can set up.

**Boris Cherny — Long-running verification:** For very long-running tasks, he uses an Agent Stop hook to trigger a verification subagent deterministically when Claude finishes. This ensures verification always happens, not just when Claude remembers to do it.

---

## Phase 4: Skills

Skills are reusable knowledge and workflows that Claude loads on-demand. They follow the Agent Skills open standard (works across multiple AI tools).

**Custom commands have been merged into skills.** Files in `.claude/commands/` still work, but skills are the recommended path forward since they support additional features.

### Key Concepts

- **Model-invoked:** Claude automatically decides when to use a skill based on its description matching the current task.
- **User-invoked:** You can also invoke any skill directly with `/skill-name`.
- **Context-efficient:** At startup, only the name and description from all skills are pre-loaded (~2% of context window). Claude reads the full SKILL.md only when needed.
- **Supporting files:** Skills can bundle scripts, templates, and reference docs in the same directory. These are read on-demand.

### Skill Structure

```
.claude/skills/
  my-skill/
    SKILL.md              # Main instructions (required)
    template.md           # Template for Claude to fill in
    examples/
      sample.md           # Example output
    scripts/
      validate.sh         # Script Claude can execute
```

### SKILL.md Anatomy

Two parts: YAML frontmatter + markdown content.

```markdown
---
name: deploy-staging
description: >
  Deploys the application to the staging environment. Invoked when
  the user mentions deploying, staging, or releasing to a test
  environment. Handles pre-deploy checks, build, and deployment.
allowed-tools:
  - Bash(pnpm *)
  - Bash(aws *)
  - Read
disable-model-invocation: false
---

## Pre-Deploy Checklist
1. All tests pass: `pnpm test`
2. Build succeeds: `pnpm build`
3. No uncommitted changes: `git status --porcelain`

If any check fails, stop and report. Do not deploy broken code.

## Deploy Steps
1. Build Docker image: `docker build -t app:staging .`
2. Push to ECR: `docker push $ECR_REPO:staging`
3. Update ECS service: `aws ecs update-service --cluster staging --service app --force-new-deployment`
4. Run smoke test: `pnpm test:smoke --env=staging`
```

### Frontmatter Fields

| Field | Purpose |
|---|---|
| `name` | Becomes the `/slash-command`. Lowercase, numbers, hyphens only. |
| `description` | **Critical.** What Claude uses to decide when to load the skill. Write in third person. Be specific about triggers. |
| `allowed-tools` | Tools the skill can use without per-use approval. |
| `disable-model-invocation: true` | Only you can invoke it (not Claude). Use for side-effect workflows like `/deploy`, `/commit`. |
| `context: fork` | Run in a subagent (isolated context). |
| `agent` | Which subagent to use (built-in or custom). |

### Inline Bash in Skills

The `` !`command` `` syntax runs shell commands **before** the skill content is sent to Claude. Output replaces the placeholder:

```markdown
## Context
Current branch: !`git branch --show-current`
Changed files: !`git diff --stat`
```

Claude receives the actual data, not the command. This avoids wasted tokens on tool calls.

### Skill Scope

| Location | Scope |
|---|---|
| `~/.claude/skills/` | Personal, all projects |
| `.claude/skills/` | Project, shared via git |
| Via plugins | Distributed via marketplace |
| Via managed settings | Organization-wide |
| Subdirectory `.claude/skills/` | Monorepo package-specific (auto-discovered) |

### Tips

- Keep SKILL.md under 500 lines. Move detailed reference to supporting files.
- To enable extended thinking in a skill, include the word "ultrathink" in the skill content.
- Run `/context` to check if you have too many skills exceeding the character budget.
- Skills defined in directories added via `--add-dir` are loaded automatically with live change detection.

### Power User Tips: Skills & Commands

**Boris Cherny — Slash commands for inner loops:** He uses slash commands (now skills) for every workflow he does many times a day. His `/commit-push-pr` command uses inline bash to pre-compute git status and diff info, so Claude receives actual data and avoids back-and-forth tool calls. He uses this dozens of times daily.

**Boris Cherny — Subagent skills:** He uses a few subagent-based skills regularly: `code-simplifier` simplifies code after Claude is done working, `verify-app` has detailed instructions for testing end to end. He thinks of these as automating the most common workflows for most PRs.

**Shrivu Shankar — Don't over-engineer commands:** "If you have a long list of complex custom slash commands, you've created an anti-pattern. The entire point is to type almost whatever you want and get useful results." Keep commands simple and invest in a better CLAUDE.md instead.

---

## Phase 5: MCP (Model Context Protocol)

MCP is an open standard for connecting Claude to external data sources and tools. Configuration lives in `.mcp.json` (committable for the team).

### What MCP Connects To

Slack, Google Drive, Jira, Sentry, databases, browser automation (Playwright, Chrome DevTools), GitHub, and anything with an MCP server.

### Setup

The official docs recommend: "Tell Claude Code to use CLI tools like `gh`, `aws`, `gcloud`, and `sentry-cli` when interacting with external services. CLI tools are the most context-efficient way to interact with external services."

For deeper integrations, MCP servers provide structured tool access. Configure in `.mcp.json` or via `/mcp` command.

### Important Context Cost Warning

**Power user insight (Shrivu Shankar):** "If you're using more than 20k tokens of MCPs, you're crippling Claude." MCP protocol has overhead per server. Be selective — only install MCPs you use daily.

**Practical tip:** Consider converting frequently-used MCP server workflows into Skills. A skill with the same knowledge is much cheaper in context because it loads on-demand rather than keeping a persistent connection.

### Boris Cherny's MCP Setup

Claude searches and posts to Slack via MCP server, runs BigQuery queries to answer analytics questions (using bq CLI), grabs error logs from Sentry — all automatically. Claude Code uses all his tools for him. It's not just coding; it's Slack, analytics, error triage, everything through Claude. The Slack MCP configuration is checked into `.mcp.json` and shared with the team.

### Power User Tips: MCP

**Community pattern — Start with CLI tools:** The official docs agree here. CLI tools like `gh`, `aws`, `gcloud`, and `sentry-cli` are the most context-efficient way to interact with external services. Only add an MCP server when a CLI tool doesn't cover your need, or when you need Claude to interact with something that has no good CLI (like Slack messaging).

**Community reality check:** "Went overboard with 15 MCP servers thinking more = better. Ended up using only 4 daily." (r/mcp, 682 upvotes). Start with 2-3 and add only when you feel the pain of not having one.

---

## Phase 6: Agents / Subagents

Subagents are specialized AI assistants that run in their own context window with their own system prompt, tool access, and permissions. Claude delegates tasks to them automatically or you can request one explicitly.

### Why Subagents Matter

**Context preservation is the primary benefit.** When a subagent explores your codebase, reads files, runs tests — all that verbose output stays in the subagent's context. Only the summary returns to your main conversation.

### Built-in Agents

| Agent | Purpose | Auto-delegated When |
|---|---|---|
| **Explore** | Read-only codebase search and analysis | Claude needs to search/understand code without changes |
| **Plan** | Research agent for plan mode | You're in plan mode and Claude needs to understand your codebase |
| **General-purpose** | Complex multi-step tasks needing both reading and writing | Task requires exploration + modification |

### Creating Custom Agents

**Fastest way:** Run `/agents` → Create new agent → Choose user-level or project-level → Let Claude generate the system prompt (better starting point than writing from scratch) → Customize.

**Agent file structure:**

```markdown
---
name: code-reviewer
description: >
  Reviews code changes for bugs, security issues, and best practices.
  USE PROACTIVELY after implementing any feature or fix.
tools:
  - Read
  - Grep
  - Glob
model: sonnet
---

You are a senior code reviewer. Review recent changes with these priorities:

1. **Security**: SQL injection, XSS, auth bypasses, secret exposure
2. **Correctness**: Logic errors, off-by-ones, null handling
3. **Tests**: Are changes tested? Edge cases covered?
4. **Performance**: N+1 queries, unnecessary re-renders

For each finding: severity, file:line, issue, fix suggestion.
Summarize with verdict: APPROVE, APPROVE WITH SUGGESTIONS, or REQUEST CHANGES.
```

### Agent Configuration Options

| Field | Purpose |
|---|---|
| `name` | Identifier |
| `description` | When Claude auto-delegates. "USE PROACTIVELY" encourages automatic delegation. |
| `tools` | Restrict to minimum needed. Read-only reviewer = `Read, Grep, Glob`. |
| `model` | `haiku` (cheap, fast, frequent tasks), `sonnet` (balanced), `opus` (complex reasoning). |
| `hooks` | Agent-specific hooks (PreToolUse, PostToolUse, Stop). |

### Key Details

- Agents **cannot spawn other agents**. If you need nested delegation, chain from the main conversation.
- Foreground subagents block until complete. Background subagents run concurrently.
- Project agents in `.claude/agents/` should be committed to git.
- When naming conflicts occur, project-level agents override user-level ones.

### Two Schools of Thought

**Lead-Specialist (Boris Cherny):** Purpose-built subagents — `code-simplifier`, `verify-app`, etc. Each has focused instructions and restricted tools. Good when you have clear, repeatable delegation patterns.

**Master-Clone (Shrivu Shankar):** Put all context in CLAUDE.md. Let the main agent use `Task(...)` to spawn clones of itself dynamically. Avoids gatekeeping context. His reasoning: "Custom subagents create two new problems — they gatekeep context (a PythonTests subagent hides testing context from your main agent), and they force human workflows onto the agent." He prefers giving the main agent all the context and letting it manage its own orchestration dynamically.

Start with Master-Clone. Graduate to purpose-built agents once you find yourself repeating the same patterns.

### Power User Tips: Agents

**Boris Cherny — Permissions, not dangerously-skip:** He doesn't use `--dangerously-skip-permissions`. Instead, he uses `/permissions` to pre-allow common bash commands he knows are safe. Most are checked into `.claude/settings.json` and shared with the team. Use wildcard syntax: `Bash(npm run *)`, `Bash(git *)`, `Edit(/docs/**)`.

**Boris Cherny — Long-running autonomous tasks:** For these, he either (a) prompts Claude to verify its work with a background agent when done, (b) uses an Agent Stop hook for deterministic verification, or (c) uses the ralph-wiggum plugin for self-correcting loops. He combines this with `--permission-mode=dontAsk` or sandbox mode so Claude can work without being blocked on approvals.

---

## Phase 7: Parallel Workflows

Once you're effective with one Claude, multiply output with parallel sessions.

### Scaling Up (Progressively)

1. **One terminal + one web session.** Get comfortable managing two contexts.
2. **2–3 terminal tabs.** Number them. Use notification hooks so you know when each needs input.
3. **Terminal + claude.ai/code.** Hand off sessions between local and web using `&` (background) and `--teleport`.
4. **Boris-level.** 5 terminal instances + 5–10 web sessions + phone sessions.

### Power User Tips: Parallel Workflows

**Boris Cherny — The full setup:** He runs 5 Claudes in parallel in his terminal, numbered tabs 1-5, with system notifications for when a Claude needs input. He also runs 5-10 Claudes on claude.ai/code in parallel with local ones. As he codes in the terminal, he hands off local sessions to web (using `&`), manually kicks off sessions in Chrome, and sometimes teleports back and forth. He also starts a few sessions from his phone (Claude iOS app) every morning and throughout the day, checking in on them later.

**Boris Cherny — The Ralph Wiggum pattern:** For long-running autonomous tasks, Claude works in a self-correcting loop — implement, verify, fix, verify again — without human intervention. He uses either `--permission-mode=dontAsk` or `--dangerously-skip-permissions` in a sandbox to avoid permission prompts, so Claude can cook without being blocked.

**Boris Cherny — GitHub as compounding:** He uses the Claude Code GitHub action (`/install-github-action`) so he can tag `@claude` on coworkers' PRs to add things to CLAUDE.md as part of the PR. This is his version of "compounding engineering" — every PR makes Claude smarter for the next one.

### Session Management

- `/resume` — Interactive picker with git branch, metadata, keyboard shortcuts.
- `/rename` — Name sessions early ("payment-integration" not "explain this function").
- `--continue` — Quick access to most recent conversation in current directory.
- `--from-pr <number>` — Resume a session linked to a PR.
- `--worktree` / `-w` — Start in an isolated git worktree with its own files and branch.

### Non-Interactive Mode

`claude -p "prompt"` runs Claude without a session. For CI pipelines, pre-commit hooks, scripts.

```bash
# One-off query
claude -p "Explain what this project does"

# Structured output for scripts
claude -p "List all API endpoints" --output-format json

# Streaming
claude -p "Analyze this log file" --output-format stream-json
```

### The Ralph Wiggum Pattern (Autonomous Loop)

For long-running tasks: Claude implements → verifies → fixes → verifies again, without human intervention. Use a Stop hook to trigger verification deterministically. Combine with `--permission-mode=dontAsk` or sandbox mode.

### GitHub Integration

Install with `/install-github-action`. Then tag `@claude` on PRs for:
- Code review
- CLAUDE.md updates as part of PRs
- Automated fixes

When you create a PR with `gh pr create`, the session auto-links. Resume later with `--from-pr`.

---

## Writing Templates

### CLAUDE.md Template

```markdown
# Project Name

One-liner: what this project is and does.

## Architecture

Monorepo: /apps/web (Next.js), /packages/ui (React), /packages/config
Database: PostgreSQL via Prisma
State: Zustand
Styling: Tailwind CSS
Testing: Vitest + Playwright

## Commands

- `pnpm dev` — Dev server
- `pnpm test` — Unit tests
- `pnpm test:e2e` — Playwright e2e
- `pnpm lint` — Lint + type check
- `pnpm build` — Production build

## Coding Rules

- TypeScript strict mode. No `any`.
- Functional components only.
- Prefer small diffs. Don't refactor untouched code.
- Add/update tests for every changed behavior.
- API calls through `src/utils/api.ts`, never raw fetch.

## Git

- Conventional commits: feat/fix/refactor/docs/test/chore
- One logical change per PR.

## Verification

Before marking any task complete:
1. `pnpm test` — all pass
2. `pnpm lint` — no errors
3. If UI changed, visually verify in browser

## Mistakes to Avoid

- Don't import from `@internal/legacy` — use `@internal/v2`.
- Auth middleware expects token in Authorization header, not cookies.
- Never edit existing migration files in `prisma/migrations/`.
```

### Skill Template (with Inline Bash)

```markdown
---
name: commit-push-pr
description: Stage, commit, push, and create a PR from current changes.
allowed-tools:
  - Bash(git *)
  - Bash(gh *)
disable-model-invocation: true
---

## Context

Branch: !`git branch --show-current`
Changes: !`git diff --stat`
Recent commits: !`git log --oneline -5`

## Instructions

1. Stage all changes: `git add -A`
2. Write a conventional commit message from the diff.
3. Commit and push.
4. Create PR with `gh pr create`: clear title, description of what and why.
```

### Skill Template (with Supporting Files)

```
.claude/skills/api-docs/
  SKILL.md
  reference/
    endpoints.md
    error-codes.md
    auth-flows.md
```

```markdown
---
name: api-reference
description: >
  Provides API documentation. Activated when the user asks about
  endpoints, request/response formats, error codes, or auth flows.
---

## Reference Files

- Endpoints → `reference/endpoints.md`
- Error codes → `reference/error-codes.md`
- Authentication → `reference/auth-flows.md`

Read the relevant file before answering. Do not guess at paths or shapes.
```

### Agent Template

```markdown
---
name: verify-app
description: >
  End-to-end verification. Tests the application works after changes.
  USE PROACTIVELY before marking tasks complete.
tools:
  - Bash
  - Read
  - Grep
model: sonnet
---

You are a QA engineer. Verify the application works correctly.

1. Run `pnpm test` — report pass/fail with details.
2. Run `pnpm lint` — report pass/fail.
3. If UI changes, start dev server and verify visually.
4. Verify the specific changed behavior works as expected.

Report format:
- Tests: PASS/FAIL
- Lint: PASS/FAIL
- Behavior: PASS/FAIL (describe what you tested)
- Overall: READY TO SHIP / NEEDS FIXES
```

### Path-Scoped Rule Template

```markdown
---
paths:
  - "src/api/**/*.ts"
---

# API Development Rules

- All endpoints must include input validation using zod schemas.
- Use the error response format from `src/utils/errors.ts`.
- Include OpenAPI documentation comments on every handler.
- Never return raw database objects — always map to response DTOs.
```

---

## Quick Reference Card

### The Decision Framework: Where Does This Instruction Go?

| If the instruction is... | Put it in... |
|---|---|
| Needed every session (build commands, code style, architecture) | CLAUDE.md |
| Needed only for specific file types or directories | `.claude/rules/` with `paths` frontmatter |
| Reference material needed sometimes (API docs, style guides) | Skill |
| A repeatable workflow you trigger manually | Skill with `disable-model-invocation: true` |
| Domain expertise Claude should auto-apply when relevant | Skill (model-invoked) |
| A task needing isolated context (review, testing, exploration) | Agent |
| Something that must happen deterministically every time | Hook |
| A connection to an external service | MCP or CLI tool |

### File Hierarchy

```
~/.claude/
  CLAUDE.md              # User-level defaults (all projects)
  agents/                # User-level agents
  skills/                # User-level skills
  settings.json          # User-level settings

project-root/
  CLAUDE.md              # Team-shared (committed to git)
  CLAUDE.local.md        # Personal overrides (gitignored)
  .claude/
    CLAUDE.md            # Alternative location for project CLAUDE.md
    settings.json        # Project permissions, hooks
    settings.local.json  # Personal project settings (gitignored)
    agents/              # Project agents
    skills/              # Project skills
    commands/            # Legacy commands (still work, skills preferred)
    rules/               # Path-scoped and unconditional rules
  .mcp.json              # MCP server config
```

### Anti-Patterns to Avoid

**Bloated CLAUDE.md.** Over 200 lines and adherence drops. Split into rules and skills.

**Over-engineered command library.** Too many complex slash commands is an anti-pattern. Invest in better CLAUDE.md instead.

**MCP overload.** More than 4-5 servers burns context on overhead. Convert stable workflows to skills.

**Skipping plan mode.** For anything touching 3+ files, always plan first.

**Never verifying.** Give Claude a way to verify its own work — tests, scripts, browser checks. This 2-3x quality.

**Infinite exploration.** Scope investigations narrowly or delegate to subagents.

**Correction loops.** After two failed corrections, `/clear` and write a better initial prompt.

---

## The Boris Cherny Workflow (End-to-End Summary)

This is how the creator of Claude Code actually uses it daily:

1. **Start in Plan mode.** Go back and forth until the plan is solid.
2. **Switch to auto-accept.** Let Claude one-shot the implementation.
3. **Run `/commit-push-pr`** (custom skill with inline bash) to land the change.
4. **Code-simplifier subagent** cleans up after Claude.
5. **Verify-app subagent** tests everything end-to-end.
6. **PostToolUse hook** auto-formats all code on every edit.
7. **Tag `@claude` on PRs** to update CLAUDE.md (compounding engineering).
8. **Repeat across 5-15 parallel sessions** (terminal + web + phone).

He uses Opus with thinking for everything, never uses `--dangerously-skip-permissions` (uses `/permissions` with wildcards instead), and checks `.claude/settings.json` and `.mcp.json` into git so the whole team shares the same config.

## Workflow Orchestration Principles (Community Consensus)

These principles appear repeatedly across power users and the official docs:

**Plan before you build.** Enter plan mode for ANY non-trivial task (3+ steps or architectural decisions). If something goes sideways, STOP and re-plan immediately — don't keep pushing.

**Verify before you're done.** Never mark a task complete without proving it works. Run tests, check logs, demonstrate correctness. Ask: "Would a staff engineer approve this?"

**Simplicity first.** Make every change as simple as possible. Impact minimal code. Find root causes — no temporary fixes.

**Subagents for context hygiene.** Use subagents liberally to keep your main context window clean. Offload research, exploration, and parallel analysis. One task per subagent for focused execution.

**Self-improvement loop.** After any correction: update CLAUDE.md (or `tasks/lessons.md`) with the pattern. Write rules that prevent the same mistake. Ruthlessly iterate until the mistake rate drops.

**Demand elegance (balanced).** For non-trivial changes, pause and ask "Is there a more elegant way?" If a fix feels hacky: "Knowing everything I know now, implement the elegant solution." But skip this for simple, obvious fixes — don't over-engineer.

**Autonomous bug fixing.** When given a bug report, Claude should just fix it. Point at logs, errors, failing tests — then resolve. Zero context switching required from the user.

---

## Resources

**Official docs (always most current):**
- Overview: code.claude.com/docs/en/overview
- How it works: code.claude.com/docs/en/how-claude-code-works
- Memory (CLAUDE.md): code.claude.com/docs/en/memory
- Extend Claude Code: code.claude.com/docs/en/features-overview
- Skills: code.claude.com/docs/en/skills
- Hooks: code.claude.com/docs/en/hooks-guide
- Subagents: code.claude.com/docs/en/sub-agents
- Best practices: code.claude.com/docs/en/best-practices
- Common workflows: code.claude.com/docs/en/common-workflows
- Interactive mode: code.claude.com/docs/en/interactive-mode
- CLI reference: code.claude.com/docs/en/cli-reference
- Skill authoring: platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices

**Community (supplement, not replace, official docs):**
- Awesome Agent Skills (270k+ skills): github.com/VoltAgent/awesome-agent-skills
- Awesome Claude Code: github.com/hesreallyhim/awesome-claude-code
- Writing a good CLAUDE.md: humanlayer.dev/blog/writing-a-good-claude-md
- Skills vs Commands vs Agents: claude.com/blog/skills-explained
- shanraisshan's best practice repo: github.com/shanraisshan/claude-code-best-practice
- Skills marketplace: skillsmp.com