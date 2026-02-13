---
name: cmd-check-broken
description: Checks if recent changes broke anything by running TypeScript, linting, and validation. Use after making code changes to verify nothing is broken.
disable-model-invocation: true
allowed-tools: Bash(yarn *, npm *, npx *, nvm *, cd *, source *, . *)
---

## Instructions

Verify that recent code changes didn't break anything by running all validation checks.

### Steps:

1. Switch to Node 14.17.0 and navigate to front directory:
   ```bash
   source ~/.nvm/nvm.sh && nvm use 14.17.0
   cd front
   ```

2. Run full validation (configs + TypeScript + linting):
   ```bash
   yarn validate
   ```

   This command runs:
   - `yarn validate:configs` — config validation for all themes
   - `yarn typescript` — TypeScript type checking
   - `yarn lint` — ESLint (TS) + Stylelint (SCSS) + GraphQL linting

3. Carefully analyze the terminal output:
   - Capture ALL errors and warnings from the output
   - Note exit codes (non-zero = failure)
   - Parse error messages for file paths and line numbers

### Output Format:

After running checks, provide a clear summary:

**✅ All checks passed** — if `yarn validate` exits with code 0 and no errors in output

OR

**❌ Issues found:**

**TypeScript Errors:**
- `src/path/file.ts:42` — error message
- ...

**ESLint Errors:**
- `src/path/file.tsx:15` — rule-name: error message
- ...

**Stylelint Errors:**
- `src/path/file.scss:8` — rule-name: error message
- ...

**Config Validation Errors:**
- Theme: error message
- ...

### Important:
- **MUST use Node 14.17.0** — the project requires this version
- Run checks from the `front/` directory
- Parse the ENTIRE terminal output — don't miss any errors
- If TypeScript fails, show the specific type errors with file locations
- If linting fails, show which rules were violated
- Prioritize errors over warnings
- After listing issues, offer to fix them automatically if they are straightforward
