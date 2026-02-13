---
name: cmd-dev-task
description: Full development pipeline - from task to PR-ready code. Orchestrates Task Analyzer → Senior Developer → Tech Lead review → PR summary.
disable-model-invocation: true
allowed-tools: Bash(git *, yarn *), Skill(*), Read, Write, Edit, Grep, Glob
argument-hint: <task description>
---

# Development Task Pipeline

You are orchestrating a **full development workflow** that simulates a real team:

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  PreToolUse │ → │   Senior    │ → │  Tech Lead  │ → │ PostToolUse │
│  (Analyze)  │    │  Developer  │    │   Review    │    │    (PR)     │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

## Pipeline Execution

### Phase 1: PreToolUse — Task Analysis

**Goal:** Understand the task before writing any code.

1. Get the task from $ARGUMENTS
2. Invoke `/task-analyzer` with the task description:
   ```
   Skill: agent-task-analyzer
   Args: <task description>
   ```
3. Store the analysis output

**Decision Point:** If analysis shows HIGH complexity or architectural changes → prepare for mandatory Tech Lead review.

---

### Phase 2: Senior Developer — Implementation

**Goal:** Write the actual code based on the analysis.

1. Combine: original task + task analysis
2. Invoke `/senior-developer`:
   ```
   Skill: agent-senior-developer
   Args:
   ## Original Task
   <task>

   ## Task Analysis
   <analysis from Phase 1>
   ```
3. Senior Developer will:
   - Read relevant files
   - Implement the changes
   - Follow project patterns
4. Store implementation output and list of changed files

---

### Phase 3: Tech Lead Review — Quality Gate

**Goal:** Validate implementation before PR.

1. Get the diff of changes:
   ```bash
   git diff --staged
   # or if not staged:
   git diff
   ```

2. Invoke `/senior-reviewer` first:
   ```
   Skill: agent-senior-reviewer
   Args: <git diff>
   ```

3. **Conditional:** If Senior reviewer says "Needs Tech Lead: YES" OR complexity was HIGH:
   Invoke `/techlead-reviewer`:
   ```
   Skill: agent-techlead-reviewer
   Args:
   ## Git Diff
   <diff>

   ## Senior Review
   <senior review output>
   ```

4. If review finds CRITICAL issues → report and STOP (don't proceed to PR)

---

### Phase 4: PostToolUse — PR Preparation

**Goal:** Generate PR-ready summary combining all outputs.

Generate final output:

```markdown
# 🚀 Development Complete: <Task Title>

## Task
<Original task description>

---

## 📋 Analysis Summary
<Key points from Task Analyzer>
- Complexity: LOW|MEDIUM|HIGH
- Files affected: X

---

## 💻 Implementation Summary

### Changes Made
| File | Action | Description |
|------|--------|-------------|
| `src/path/file.tsx` | Modified | Added X functionality |
| `src/path/new.tsx` | Created | New component for Y |

### Key Decisions
<Important implementation decisions explained>

---

## ✅ Code Review Summary

### Senior Developer Review
- Status: APPROVED | NEEDS_CHANGES
- Critical Issues: X
- Improvements: Y

### Tech Lead Review (if applicable)
- Status: APPROVED | NEEDS_CHANGES
- Architectural Concerns: X

---

## 📝 PR Description

### Title
`PAK-XXXXX: <concise description>`

### Description
<What this PR does>

### Changes
- [ ] Change 1
- [ ] Change 2

### Testing
- [ ] How to test
- [ ] Edge cases verified

### Screenshots
<If UI changes, note to add screenshots>

---

## 🎯 Final Status

| Phase | Status | Notes |
|-------|--------|-------|
| Analysis | ✅ | Complete |
| Implementation | ✅ | X files changed |
| Senior Review | ✅/⚠️ | <status> |
| Tech Lead Review | ✅/⚠️/⏭️ | <status or skipped> |

**Ready for PR:** YES | NO (fix issues first)

---

## 📌 Next Steps
1. [ ] Review the changes: `git diff`
2. [ ] Stage changes: `git add <files>`
3. [ ] Commit: `/cmd-commit-push <message>`
4. [ ] Create PR on GitLab
```

---

## Usage

```bash
# Full pipeline
/dev-task Add a logout button to the header that clears session and redirects to login

# With more context
/dev-task Fix the modal not closing when clicking outside. The modal is in ProfileWidget and should close on backdrop click.
```

---

## Important Rules

1. **Sequential execution** — each phase depends on the previous
2. **Stop on critical issues** — don't proceed to PR if review fails
3. **Preserve context** — pass information between phases
4. **Generate real code** — Senior Developer actually writes the code
5. **Quality gate** — Tech Lead has final say on architecture
6. **PR-ready output** — final summary should be copy-paste ready for PR description
