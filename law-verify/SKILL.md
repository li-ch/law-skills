---
name: law-verify
description: Run post-build verification checks on a compiled LaTeX paper. Checks for long dashes, undefined references and citations, mid-paragraph bold text, hyphens in prose, missing appendix cross-references, X-not-Y appositions, number/A-An openers, and proactive first-person engineering voice. Use after law-build succeeds.
---

# LAW Verify

Run post-build checks on a compiled LaTeX paper. This is invoked automatically after `law-build` succeeds.

## Checks performed

1. **No long dashes** — `---` (em dash) and `--` (en dash) are not allowed in body text
2. **All `\ref{}` resolve** — no "Reference undefined" warnings in log
3. **All `\cite{}` resolve** — no "Citation undefined" warnings in log
4. **No `\textbf{}` mid-paragraph** — only `\noindent\textbf{Label.}` (or `\item \noindent\textbf{Label.}`) at paragraph start is allowed
5. **No hyphens used as dashes in prose** — space-hyphen-space is not allowed; hyphens in compound words are fine
6. **Appendix breadcrumbs** — WARNING only if an appendix label has no `\cref` in main body
7. **No "X, not Y" contrastive apposition** — enforces writing rule 23
8. **No numbers or A/An opening titles or sentences** — enforces writing rules 24 and 26
9. **Proactive voice & subject lint** — flags gerund-fronted openers (`Confirming...`, `Evaluating...`, `Measuring...`, etc.) and bystander artifact subjects (`\cref{tab:...} shows`, `\cref{fig:...} confirms`) so prose uses proactive first-person `We ...` (rules 1, 22, 25)

## How to run

```bash
bash scripts/verify.sh [paper_root_directory]
```

If no directory is given, runs in the current directory.

## When to prompt user

After running, if humanizer skill (`blader-humanizer`) is not installed, tell the user:

```
The humanizer skill is not installed. Install it with:
  curl -sL "https://www.skillhub.club/api/v1/skills/blader-humanizer/install?agents=opencode&format=sh" | bash
```

## What to do with results

- If all checks pass: report success
- If any check FAILs: list each failure with file and line number
- If any check WARNs: list warnings but do not block
- Do not attempt to fix issues — the user will fix them
