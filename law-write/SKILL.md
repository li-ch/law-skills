---
name: law-write
description: Write or edit academic paper sections in LaTeX following Li's writing rules for computer networking papers. Use when the user asks to write a section, edit text, improve the introduction, or draft content for their paper. After writing, invoke the humanizer skill to remove AI-generated writing artifacts.
---

# LAW Write

Write or edit LaTeX paper sections following Li's Academic Writing conventions. Every output must conform to the writing rules defined in `references/writing-rules.md`.

For the owner's inline `%` comments in tex sources, run the `law-issues`
cycle (capture verbatim into the paper's `ISSUES.md`, fix, describe,
generalize, verify, commit); do not process them inline here.

## Pre-Write Gate (mandatory check before saving EVERY `.tex` edit)

Before calling any file-edit tool, audit every added or modified sentence against these five hard gates:

1. **Subject audit (Rules 1, 22, 25)**: Check the grammatical subject of every new or edited sentence. If it describes what *we* built, measured, proved, or recommend, the subject MUST be `we`/`our` — never a gerund/participle opener (`"Confirming ..., dropping ..."`, `"Evaluating ... shows"`) or a bystander artifact (`"Table X shows"`, `"Figure Y confirms"`, `"Theorem Z yields"`).
2. **No long dashes (`---` or `--`)** in prose (compound-word hyphens are fine).
3. **No `\textbf{}` mid-paragraph** (only `\noindent\textbf{Label.}` run-in heads).
4. **No `"X, not Y"` / `"not X but Y"` / rhetorical `"rather than"`** contrastive appositions.
5. **Zero undefined symbols or jargon** in Abstract and Introduction.

## Before writing

Read these files to understand the paper's context:

1. `CLAUDE.md` — the paper's narrative (challenges, design decisions, key results) at the bottom
2. `AGENTS.md` — paper macros (`\sys`), venue, page limit, section structure
3. `main.tex` preamble — document class, loaded packages, defined macros
4. Existing sections in `sections/` — labels already used, cross-references to maintain

If `CLAUDE.md` has an unfilled "Paper Narrative" section, warn the user: "The paper narrative in CLAUDE.md is not filled in. I can write without it, but the content may not align with the paper's story. Fill it in for best results."

## Writing rules (summary)

Core rules (see `references/writing-rules.md` for full details with examples):

1. Active voice, present tense, first person ("We find that..."); our own work takes we/our/ours as the sentence subject wherever grammatical (rule 25), and attack-enabling conditions get negative verbs, never "cheap" framing
2. Lead every paragraph with its main claim
3. Quantify every claim with specific numbers in normal weight
4. Name your discoveries with `\emph{}`
5. Never hedge — "This exposes a gap" not "This may suggest a gap"
6. Ground mechanisms in expert behavior: "Operators do X. Our system does Y."
7. One idea per sentence; no stacked subordinate clauses
8. No long dashes (`---` or `--`); hyphens in compound words are fine; never begin a sentence with a number (rule 24), and no number or A/An opens any title, paragraph, or sentence (rule 26)
9. No `\textbf{}` mid-paragraph (bold numbers are OK); `\noindent\textbf{Label.}` for run-in heads
10. Code names in `\texttt{}`, system name as `\sys`
11. `\resizebox` for all tables; `algorithm`/`algpseudocode` only for algorithms
12. Leave `\textcolor{red}{##?}` for missing numbers, `\textcolor{red}{TODO:}` for unfinished work
22. Macro entities act through the authors: "We build a prototype that..." never "A prototype ...s" — only functions/processes/classes/contracts may be active subjects of their own mechanics
23. Never use "X, not Y" contrastive apposition (nor "not X but Y" / rhetorical "rather than") — state the positive claim; give the contrast its own sentence
27. Sentence-level coherence: every pair of adjacent sentences must connect — transition, elaboration, contrast, or consequence. Never change subject abruptly between neighboring sentences; rebuild the paragraph's spine so one idea develops in sequence
28. No one-sentence paragraphs, ever — expand with reasoning, merge with a neighbor, or cut entirely
29. Scope extraordinary claims: sweeping universals ("nothing reproduces", "no tool survives X") require inline evidence or an explicit scope ("in the systems we examined"); rule 5 forbids weak hedging verbs, never evidence-scoping of strong claims
30. No inline lists of heavy concepts: never pack a list of three or more multi-word technical phrases into a single sentence. Use a Frame -> Motivate -> Unpack structure: introduce the organizing principle in one sentence, then give each item its own dedicated sentence ("First, ... Second, ... Finally, ...").
31. Justify every choice before unpacking it: whenever you introduce a set of axes, a taxonomy, or a design decision, explicitly state *why* those specific dimensions matter and *why* they are sufficient (anticipating a skeptical reviewer reading word by word). Never assert a list without motivation.
32. Do not mix abstraction levels: keep high-level overview and thesis sentences strictly conceptual. Do not bolt experimental or implementation details (such as model sizes, layer counts, hardware names, or exact parameters) onto framing sentences; defer those specs to the methodology or evaluation section.
33. Prevent noun stacking and long sentences: limit nouns to at most two adjectival modifiers. Split any sentence that exceeds ~30 words or chains more than two clauses. Prefer active verbs over nominalized noun phrases.
34. Avoid mechanical triads and filler: do not default to groups of three unless three is genuinely the right number. Cut any detail or qualifier that does not directly advance the main claim of the current paragraph.

Section discipline:

13. Know your section's scope — never preview results from later sections
14. Design sections reference problems established earlier; never re-litigate them
15. Introductions follow SCQA structure (see `references/scqa-guide.md`)

## After writing

### Step 1: Run the humanizer skill

Invoke the `humanizer` skill (blader-humanizer) to remove AI-generated writing signs from the output. This is especially important for the abstract and introduction. If the humanizer is not installed, tell the user:

```
The humanizer skill is not installed. Install it with:
  curl -sL "https://www.skillhub.club/api/v1/skills/blader-humanizer/install?agents=opencode&format=sh" | bash
```

### Step 2: Verify the abstract against the six-point checklist

Before considering a section complete, verify the abstract (in `main.tex`) against the checklist in `references/scqa-guide.md`:
1. No unexplained symbols
2. Numbers are tunable, not magic
3. Theoretical foundation is named
4. Scope is shown, not limitation
5. Zero unexplained jargon
6. No promotional language

End every response with two sections:

**Summary of changes:**
- [Bullet list of what was changed, added, or removed]

**Texts suitable for other sections:**
- [Content removed from this section that belongs elsewhere, with target section suggestions]

## When the user refers to an equation by number

When the user says "equation 1" or "equation 3", determine which equation they mean by counting sequentially from the beginning of the compiled paper:

1. Read `main.tex` to find the order of `\input{}` files
2. Search each file in order for `\begin{equation}`, `\begin{align}`, and `\[...\]` environments
3. Count equations in order of appearance
4. Tell the user which file and line the equation is in before making changes

Never assume which file an equation is in based on its label name or content. Always trace from the beginning.

- Use `\sys` (not `\sys{}`) for the system name macro
- Use `\cref{}` for all cross-references — never bare `\ref{}` unless the template requires it
- Citation style: `~\cite{key}` (tilde before cite, no space)
- `\noindent\textbf{Label.}` for run-in paragraph heads — never `\paragraph{}`
- Never modify existing LaTeX macros, document class, or class/style files
- **Never invent or fabricate citation keys.** Always verify the citation exists in `refs.bib` before using it. If you need a citation that is not in `refs.bib`, first check `nref.bib`. If the key exists there, use it (the user may have filled it in since the last build). If the key is in neither file, add a placeholder entry to `nref.bib`:
  ```
  @misc{key,
    title = {TODO: Paper Title — Venue Year},
  }
  ```
  Then use `~\cite{key}` in the text. Do not guess citation keys. Do not create entries in `refs.bib` without verifying the paper exists. The build process will detect when the user fills in `nref.bib` entries and move them to `refs.bib`.

## When editing existing text

1. Do not change the structure unless the user asks
2. Respect LaTeX syntax — never break existing macros
3. Do not change or add citations unless asked
4. Apply the 21 writing rules to improve the prose
5. Preserve all existing `\label{}` values
6. Use present tense unless discussing prior work

## Flagging missing experiments

After writing, scan the output for placeholders the agent cannot fill:

- `\textcolor{red}{##?}` — missing data
- `\textcolor{red}{TODO:}` — unfinished work
- `\includegraphics{figs/placeholder.png}` — figures that don't exist
- Any reference to measurements or experiments the agent cannot run

If found, tell the user: "This section references N items that need data or experiments. Use `law-call4expr` to create an experiment guide."
