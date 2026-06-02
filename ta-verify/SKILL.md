---
name: ta-verify
description: "Blind peer-review for Technical Analyses. You provide your TA + RfC description + codebase path. Spawns a fresh sub-agent with no context of your analysis, produces an independent TA, then compares the two and reports only actionable differences."
metadata:
  version: 1.1.0
---

# TA Verification — Independent Blind Review

Run this AFTER writing a Technical Analysis. It catches gaps, edge cases, and convention violations by spawning a second architect with zero knowledge of what you wrote.

## How It Works

```
You
  ├─ Your TA text
  ├─ RfC description (1-3 sentences)
  └─ Codebase path
           │
Blind sub-agent (fresh context, no access to your TA)
  ├─ Explores codebase independently
  ├─ Loads rfc-technical-analysis methodology
  ├─ Produces independent TA (concise, no inline code for routine patterns)
  └─ Writes result to temp file
           │
Comparison (done here)
  ├─ Reads blind TA
  ├─ Compares with yours
  └─ Reports only actionable differences
```

## Usage

```
> ta-verify
> RfC: Compute and store SHA-256 hash of uploaded files for forensic traceability
> Path: /repo/dms
> [paste your full TA]
```

## Sub-agent Instructions (embedded in the launch prompt)

When launching the blind sub-agent, include these strict instructions:

1. **Be concise** — describe WHAT, WHERE, and WHY. No inline code for routine patterns (field additions, JPQL updates, mapper annotations, getter/setter). Only include code for truly non-obvious patterns (wrapping order, thread safety, tricky transaction boundary).

2. **No over-engineering** — do not propose system tests, new tables, new services, or new infrastructure unless the RfC explicitly requires them. Prefer the simplest mechanism that works (e.g., structured logging over a new audit table).

3. **Match project conventions** — use the exact field names, migration naming, and annotation patterns found in the existing codebase. Do not rename things.

4. **Minimal ACs** — consolidate ACs that describe the same behavior for different triggers (use "or" clauses). Target 4-6 ACs max. Do not invent numeric thresholds.

5. **Omit empty sections** — if a section (Infrastructure, Frontend, i18n) has no changes, omit it entirely.

6. **Documentation impact** — only list docs that actually change. New column → CBAM-PDM. New tests → CBAM-TDS-TC, CBAM-TDS-ITC. No UI change → no UIGD/GUIS.

## Comparison Output Format

Report only what matters to a developer or estimation meeting. Use severity labels:

| Label | Meaning |
|-------|---------|
| 🔴 **Missed** | You didn't cover something the blind review found — likely a real gap |
| 🟡 **Over-engineering** | The blind review proposed something unnecessary — confirm your omission |
| ⚪ **False positive** | The blind review flagged something you correctly handled differently — ignore |

### Report structure:

```
🔴 Missed files
  - ...
🔴 Missed edge cases
  - ...
🔴 Convention violations
  - ...
🟡 Over-engineering (blind proposed, you correctly omitted)
  - ...
⚪ False positives (ignore)
  - ...
```

## Rules

- The sub-agent gets **zero context** from your conversation — no access to your TA, no access to this conversation's history
- Only report differences that would matter to a developer or estimation meeting
- Ignore purely stylistic differences: `fileHash` vs `sha256Hash`, comment phrasing, `@Mapping` explicit vs implicit
- Do NOT re-report issues already discussed and resolved
