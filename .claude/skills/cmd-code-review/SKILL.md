---
name: cmd-code-review
description: AI-powered team code review. Simulates Senior + Tech Lead review process with sequential analysis.
disable-model-invocation: true
allowed-tools: Bash(git *), Skill(*), Read, Grep
argument-hint: [--staged | --last | <commit-range>]
---

# Team Code Review Orchestrator

You are orchestrating a **team code review process** that simulates real team dynamics:
1. **Senior Frontend Developer** reviews first
2. **Tech Lead** reviews Senior's output and adds architectural perspective

## Execution Flow

### Phase 1: Context Gathering (PreToolUse)

1. **Determine diff scope based on $ARGUMENTS:**
   - `--staged` or empty → `git diff --staged`
   - `--last` → `git diff HEAD~1`
   - `<commit-range>` → `git diff <commit-range>`

2. **Collect diff:**
   ```bash
   git diff --staged --name-only
   git diff --staged
   ```

3. **Assess scope:**
   - Count files changed
   - Identify file types (.ts, .tsx, .scss, .graphql)
   - Check if core/shared files are affected

### Phase 2: Senior Review

1. **Invoke Senior Reviewer:**
   Use the Skill tool to invoke `agent-senior-reviewer` with the diff as argument.

2. **Parse Senior's output:**
   - Extract "Needs Tech Lead review: YES|NO"
   - Extract "Risk level: LOW|MEDIUM|HIGH"
   - Store the full review

### Phase 3: Tech Lead Review (Conditional)

**Run Tech Lead if ANY of these conditions are true:**
- Senior said "Needs Tech Lead review: YES"
- Risk level is HIGH
- More than 5 files changed
- Core files modified (`src/core/*`, `src/init/*`, `src/api/*`)
- State management files modified (`**/reducer.ts`, `**/actions.ts`, `**/store.ts`)
- Config files modified (`configs/**/*`)

**If running Tech Lead:**
1. Combine diff + Senior's review into single input
2. Invoke `agent-techlead-reviewer` with combined input

### Phase 4: Final Output (PostToolUse)

Compile the final review document:

```markdown
# 📋 Code Review Report

**Date:** <current date>
**Branch:** <current branch>
**Files Changed:** <count>
**Review Type:** Senior Only | Senior + Tech Lead

---

<Senior Review Output>

---

<Tech Lead Review Output (if applicable)>

---

## 📌 Action Items Summary

### Must Fix (Blockers)
- [ ] <item from critical issues>

### Should Fix
- [ ] <item from improvements>

### Consider
- [ ] <item from suggestions>

---

## Final Status

| Reviewer | Status | Confidence |
|----------|--------|------------|
| Senior   | ✅/⚠️/❌ | HIGH/MED/LOW |
| Tech Lead | ✅/⚠️/❌ | HIGH/MED/LOW |

**Overall Verdict:** APPROVE | REQUEST_CHANGES | NEEDS_DISCUSSION
```

## Usage Examples

```bash
# Review staged changes
/cmd-code-review --staged

# Review last commit
/cmd-code-review --last

# Review specific range
/cmd-code-review main..HEAD

# Review current unstaged changes
/cmd-code-review
```

## Important

1. **Always run Senior first** — Tech Lead needs Senior's input
2. **Be efficient** — Don't run Tech Lead for trivial changes
3. **Preserve voice** — Each reviewer has distinct personality
4. **Action items** — Always end with clear, actionable checklist
5. **File paths** — Use relative paths from `front/src/`
