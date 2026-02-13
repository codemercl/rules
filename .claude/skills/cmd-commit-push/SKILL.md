---
name: cmd-commit-push
description: Commit and push changes with task prefix from branch name (e.g. PAK-24189)
disable-model-invocation: true
allowed-tools: Bash(git *, yarn *, cd *)
argument-hint: <commit message>
---

## Instructions

Create a commit and push changes to the current branch with the task number prefix.

### Steps:

1. Get the current branch name:
   ```bash
   git branch --show-current
   ```

2. Extract the task number from the branch name (pattern PAK-XXXXX, e.g. from `PAK-24189.vip_contact_data_popup` extract `PAK-24189`)

3. Show the current state:
   ```bash
   git status
   git diff --staged
   ```

4. If there are unstaged changes, ask the user which files to add to the commit

5. **Run validation checks before committing:**
   ```bash
   cd front && yarn typescript && yarn lint
   ```
   - If checks **pass** — proceed to commit
   - If checks **fail** — show errors and ask the user:
     - "Fix issues first" — stop and let user fix
     - "Commit anyway" — proceed despite errors

6. Create a commit with the message format: `<TASK-ID>: $ARGUMENTS`
   - Format: `PAK-24189: fix modal offset`
   - Add Co-Authored-By at the end of the message

   ```bash
   git commit -m "$(cat <<'EOF'
   PAK-XXXXX: description

   Co-Authored-By: Claude Opus 4.5 <noreply@anthropic.com>
   EOF
   )"
   ```

7. Push to the current branch:
   ```bash
   git push origin <branch-name>
   ```

### Important:
- If `$ARGUMENTS` is empty — ask the user for the commit description
- If unable to extract the task number from the branch name — ask the user for the task number
- Always show what will be committed before creating the commit
