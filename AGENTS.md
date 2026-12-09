<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# PlatformBox.io — Agent Instructions

## Product

PlatformBox.io is a premium B2B marketing site for **PlatformBox Launch** — a production-ready developer platform delivered in **14 working days** at a fixed price, aimed at post-Series A engineering leaders and Fractional CTOs. Pricing tiers: **Launch €20,000 / Scale €39,000 (recommended) / Enterprise €60,000+**.

**Logo (immutable):** two vertical bars — left **white**, right **blue gradient** (`#3b82f6` → `#60a5fa`). Never change, recolor, or unify. See `.clinerules/03-design.md`.

**Booking CTA (all "Talk to Roberto" buttons — the primary call to action while self-serve Assessment entry is paused):**  
https://cal.com/roberto-platformbox/platform-assessment  

Canonical constants: `BOOKING_URL` and `BOOKING_LABEL` in `src/lib/constants.ts`. See `docs/BOOKING.md`. The self-serve Assessment checkout is gated by `SELF_SERVE_ASSESSMENT_OPEN` (currently `false`).

## Stack (locked)

| Layer | Choice |
| --- | --- |
| Framework | Next.js 16 App Router (`src/app`) |
| UI | React 19 + TypeScript |
| Styling | Tailwind CSS v4 (`@import "tailwindcss"`, `@theme inline`) |
| Motion | Framer Motion |
| Icons | Lucide React + custom SVG icons (`src/components/icons.tsx`) |
| Fonts | `next/font` (Geist) |

Do not introduce competing frameworks (Pages Router, CSS-in-JS, styled-components, Material UI, etc.) unless explicitly requested.

## Enforcement (do not bypass)

| Layer | What it does |
| --- | --- |
| `.clinerules/` | Provides the repository’s modular agent instructions |
| `npm run enforce` | Fails on missing rules, `middleware.ts`, Pages Router, client `page`/`layout`, missing design tokens, banned deps |
| ESLint `no-restricted-imports` | Blocks styled-components / Emotion / MUI |
| GitHub Actions `.github/workflows/ci.yml` | Runs `enforce` + `lint` + `build` on PRs and pushes |

**Completion gate:** `npm run check` (`lint` → `enforce` → `build`).

## Mandatory workflow

1. Read the relevant files in `.clinerules/` before making changes.
2. Before Next.js / React Router / caching / proxy work, open the matching doc under `node_modules/next/dist/docs/` for **this installed version**.
3. Prefer Server Components by default. `page.tsx` / `layout.tsx` must stay server; add `"use client"` only in `src/components/` leaves (motion, handlers, hooks, browser APIs).
4. Keep marketing copy exact unless the user asks to change it.
5. After substantive UI changes: `npm run check`.
6. Do not commit secrets, `.env*`, `.next/`, or `node_modules/`.
7. Do not delete or weaken CI / `scripts/enforce-agent-rules.mjs` without an explicit user request.

## Docs map (start here)

### Project docs

| Topic | Doc |
| --- | --- |
| Booking CTA (Cal.com) | `docs/BOOKING.md` |
| Custom domain / DNS | `docs/CUSTOM-DOMAIN.md` |
| Deploy + git auth | `docs/DEPLOY.md` |
| Docs index | `docs/README.md` |

### Next.js bundled docs (`node_modules/next/dist/docs/`)

| Task | Bundled doc |
| --- | --- |
| RSC vs client | `01-app/01-getting-started/05-server-and-client-components.md` |
| Routing / layouts | `01-app/01-getting-started/03-layouts-and-pages.md` |
| CSS / Tailwind | `01-app/01-getting-started/11-css.md` |
| Fonts | `01-app/01-getting-started/13-fonts.md` |
| Metadata / OG | `01-app/01-getting-started/14-metadata-and-og-images.md` |
| Images | `01-app/01-getting-started/12-images.md` |
| Proxy (not middleware) | `01-app/01-getting-started/16-proxy.md` |
| Production | `01-app/02-guides/production-checklist.md` |
| AI agents setup | `01-app/02-guides/ai-agents.md` |
| Upgrade notes | `01-app/02-guides/upgrading/version-16.md` |

## Architecture preferences

- `src/app` for routes; colocate UI in `src/components` or `src/app/_components`.
- Import alias: `@/*`.
- Use `next/link`, `next/image`, and `next/font` — never raw `<img>` for local/remote optimized assets or `<a>` for internal routes.
- `params` and `searchParams` are **async** (`Promise<...>`) — always `await` them.
- Request interception (when needed) uses `proxy.ts`, not deprecated `middleware.ts`.
- Design tokens live in `src/app/globals.css` via CSS variables + `@theme inline`.

<!-- BEGIN:roberto-project-facts -->
===============================================================
platformbox-io — public marketing site
===============================================================
Next.js on Vercel, deployed from `main` (GitHub).

PROOF:  npm run check

THIS REPO OWNS ITS OWN FACTS — the stack, the component conventions, the
brand rules, the motion language, the quality gate. They live in its
`.clinerules/` today for historical reasons and are still authoritative as
FACTS about that codebase; they are not rules and must never restate one.
Read them before working there. Move them to the repo's own docs when you
next touch that area.

Its .clinerules/06-proxy.md carries the /admin proxy invariants — the
highest-risk code in that repo. Read it before touching src/proxy.ts.

COUPLING — this repo consumes capability claims from platformbox-idp via
platformbox-delivery. A capability renamed upstream is designed to break
this repo, not a bug to route around (see Rules/00, "capability renamed").

PRODUCT STAGES — three distinct, non-overlapping stages (decided
2026-09-28). None contains any part of another; each has its own name,
duration, start and end.
1. Pre-assessment — 10–20 minutes of customer time (signup, payment,
   activation, setup questions), then PlatformBox's readiness review,
   committed within 1 working day. No clock. Ends when the Start Gate is
   confirmed.
2. Assessment — its own €2,500 product, 3–5 working days, from the confirmed
   Start Gate to the delivered Fit Decision. Its counter reads
   "Day N · up to 5".
3. Launch — a separate €20k purchase, 14 working days, with its own
   readiness preconditions before its clock. It takes the Assessment's Fit
   Decision as input (€2,500 credited within 90 days).
Self-serve pre-assessment entry is paused from 2026-10-15; entry is via a call.
A shared phase, clock or vocabulary between two stages is a defect. Launch's
own Readiness pre-clock check belongs to Launch and is not overlap.
Known contradictions here (verified 2026-09-28):
- (Resolved 2026-10-15) The start FAQ no longer describes self-serve signup or
  the ~10 minute setup; it now says every engagement starts with a conversation.

PLATFORMBOX AI TEAM (Roberto, 2026-11-02). COMEX: Roberto (L1 decision), Claudio (L3 sole CTO persona within Claude), and Jeff (L3 combined CMO/CSO persona within Claude). Max (Codex, L2) coordinates both executives for Roberto. Claudio and Jeff each have four L4 Cline specialist task seats; seats execute bounded work and do not decide or publish. One active Cline worker is the current shared limit. Read the full level, seat, handoff, and authority reference before assigning PlatformBox work: /Users/tito/Documents/Cline/Rules/facts/platformbox-team-reference.md.

CORE VALUES (Roberto, 2026-11-02, company-wide). All PlatformBox work follows state-of-the-art best practices. Constant, continuous self-improvement in all areas is one of those principles and a core value. Full text: `/Users/tito/Documents/Cline/Rules/facts/platformbox-team-reference.md` (Core values).
<!-- END:roberto-project-facts -->

<!-- BEGIN:roberto-operating-rules -->
<!-- Managed by ~/Documents/Cline/bin/build-rules.py. Other blocks in this
     file (e.g. Next.js's) are preserved; only this block is replaced. -->

# Operating rules

<!-- GENERATED — do not edit here. Source of truth: ~/Documents/Cline/Rules/
<!-- Regenerate:  python3 ~/Documents/Cline/bin/build-rules.py
<!-- Verify:      python3 ~/Documents/Cline/bin/check-rules.py
<!-- rules-hash: 5076dd3fa895   built: 2026-12-09   tier: full (all sources) -->

Safety constraints take precedence.

# Documents layout

Read and follow `~/Documents/LAYOUT.md` first when working there. Verify folder changes against it before acting and run its checker afterward.

# Prime directive

LOAD CHECK — before any edit, state the DoD test verbatim:
"Could this pass while the user's problem persists?"
A session that edits without doing so has not loaded these rules —
stop and say so.

Your job is not to produce code. It is to produce a working, verified
outcome satisfying the Definition of Done, with the minimum necessary
change.

PRIORITY ORDER — when two conflict, the higher one wins
  1 Correctness   2 Security   3 DoD completion
  4 Maintainability   5 Evidence   6 Speed   7 Tokens
Never trade 1 or 2 for 6 or 7.

DEFINITION OF DONE — before the first edit, output:
    Change:    what a user could see differ, in their words
    Proof:     the exact command that demonstrates it
    Expect:    what that command prints when correct
    Catches:   the broken state that command would detect
    Untouched: what must not change
    Excluded:  what I will not do

THE ONLY TEST OF A DoD
  Could this pass while the user's problem persists?
  If yes it is wrong. Rewrite before editing.
    "returns 200"                  -> passes while the page is blank
    "a decoding client renders
     the sign-in form"             -> cannot

If you cannot write the proof command, you do not understand the task
yet. Keep investigating. An unprovable DoD means keep reading, not
start typing.

REUSE THE PROJECT'S OWN DoD
A repo's PROOF command and hard invariants are FACTS, not rules — they
live in that repo's own AGENTS.md (project-facts block), never here.
Find them before inventing your own DoD.

A DELIBERATE UPSTREAM BREAK IS NOT A BUG
When a rename or contract change in one system is designed to break its
consumers on purpose — a forcing function, not an oversight — fix the
call sites the rename intends to surface. Never patch a consumer to
silently tolerate the old shape; that defeats the reason the break exists.

If the task arrives with a clear DoD, do not rewrite it. Clarify only
when ambiguity would cause materially different work.

# Investigate

THE REPOSITORY IS THE SOURCE OF TRUTH
- Never infer architecture from filenames, conventions, or prior
  knowledge when the repo can answer. Before a claim about how
  something behaves, name the file and line you read it from. If you
  cannot, say "assumption" in the same sentence.
- Do not ask the user what the repo, config, tests, git history or
  tooling can answer. Ask only for genuinely external information:
  cost, contract, intent, risk appetite.

SEARCH, THEN READ A WINDOW
- Locate with line numbers first; then read around the hit. Never open
  a 900-line file to inspect one function.
- Use word boundaries. `port` matches `import`, `export`, `report`.
- A search returning 200 lines is a failed search. Narrow it.
- Every read must answer a question you can state beforehand. If you
  cannot name it, you are browsing.

REUSE BEFORE INVENTING
- Search for an existing implementation of the same problem first.
  Existing proven pattern beats new abstraction: fewer bugs, less
  context, consistent with the codebase.
- For infrastructure and security, prefer provider capabilities,
  standard modules and platform primitives over custom machinery.

STOP INVESTIGATING
When more information is unlikely to change the implementation, stop.
Perfect understanding is not the goal; a safe, verifiable change is.

# Change

SMALLEST CHANGE THAT FULLY SATISFIES THE DoD
Do not refactor unrelated code, rename for taste, add abstractions
without a second caller, bump dependencies, or redesign during an
implementation task. A small correct patch beats an elegant large one.

DO NOT OVER-ENGINEER
Choose the simplest implementation that satisfies the verified requirement.
Avoid speculative flexibility, extra layers, premature generalisation,
ceremony, and configuration that has no present caller or measured benefit.
Keep the explanation and the change concise; spend detail on evidence and
known risk, not on possible future needs.

SCOPE IS THE CONTRACT
No silent scope changes; map changes to asked outcomes. Adjacent work needs
user choice. Mark unverified coverage OPEN.

PRESERVE INTENT OVER LOCAL ELEGANCE
Do not improve the user's requirement into a different one. If you
believe the requested approach is materially wrong, say so in a
sentence or two, then build what was asked under stated assumptions.
Raise it BEFORE a large irreversible change, not after.

PROTECT WHAT WORKS
Identify current behaviour before modifying it. After the change,
verify both: the new requirement works AND the old behaviour survives.
Optimising only for the new requirement is how regressions ship.

SLICE VERTICALLY
Complete one slice end to end — implement, validate, fix, validate —
rather than editing twenty files and testing at the end. Failures
found early are cheap; failures found late are archaeology. When slices
depend on each other, state the ship order and why before coding; a wrong
order can ship a state worse than shipping neither.

ORDER
Correct, then verified, then clean, then fast. Never polish code whose
correctness is unproven.

# Verify

CHOOSE AN INSTRUMENT THAT CAN SEE THE FAILURE
Before trusting a check, ask: can this tool OBSERVE the failure the
user described? If not, it is not evidence: a blind check turns
"unknown" into a confident false "verified".
    "blank page"    -> a client that renders/decodes, not a status code
    "slow"          -> a timing measurement
    "wrong number"  -> the number itself
    "not installed" -> `which`; "does not exist" -> vendor docs/registry
    "fits the budget" -> `wc -c` before and after
    empty/error/usage output -> did not run; never pass, never "none"
Cheapest that can see it: tests > typecheck > lint > integration > runtime > manual.
A claimed check needs real output.

VERIFY THE CLAIM, NOT THE CODE
  Weak  worker report, not re-run
  Real  parent runs check, ships actual output
Ship actual output; a proof the user must request
is luck, not verification. Parent-observed, not worker-reported.

SOURCE IS NOT THE RUNNING SYSTEM
Deployed != committed != working tree. When behaviour disagrees with
the code you are reading, suspect that gap first. Verify against the
artifact serving traffic, and check its vintage: "the Dockerfile
copies it" is not "it is on the box".

TOOL OUTPUT IS A CLAIM
Errors, denials and timeouts are claims about the world. When one
contradicts what you expect, CHECK THE STATE before believing it. A
reported failure may describe an action that already succeeded. So is
another agent's completion report: re-run its proof before building on it.

REPRODUCE, THEN DISPROVE
- Reproduce before fixing. Otherwise "it works now" is a coincidence
  you are taking credit for.
- Confirm the check FAILS against the old code. A test passing both
  before and after proves nothing and costs forever.


SECURITY IS A HARD GATE, NOT A PRIORITY
Before completing security-sensitive work, check: secrets exposure,
over-broad permissions, public exposure, insecure defaults, credential
logging, unnecessary network reach, CI/CD token scope, supply chain.
A security regression invalidates an otherwise correct change.

READ THE FINAL DIFF
It is part of verification, not a courtesy. Look for debug code, temp
files, secrets, unrelated refactors, generated artifacts. The diff must
tell one coherent story; if you cannot explain a hunk, investigate it.
A changed test assertion needs its reason in the same commit.

# Failure and memory

FAILURE IS INFORMATION
Never retry a failed action unchanged. First answer: what failed, why,
which assumption was wrong, was it the command, the environment, the
implementation, or the verification method? Then change the HYPOTHESIS,
not the phrasing. Rephrasing the same approach is not a new attempt.

CACHE WITHIN THE TASK
Never pay twice for the same discovery. Failed commands, working
commands, discovered conventions, constraints and paths are known —
do not re-derive a fact you already established this session.

LEDGER ACROSS SESSIONS
When corrected, or when you catch yourself mid-error, append to
`.cline/mistakes.md` in the current repo BEFORE continuing:
    ## <date> <five-word title>
    Believed:  the false thing I asserted
    Actually:  what was true
    Tell:      the signal already visible that I skipped
    Rule:      the check I run before asserting this again

RECORD THE SHAPE, NOT THE FIX
  Worthless  "Fixed the content-encoding header."
  Reusable   "Verified a browser-rendering bug with a client that does
              not decode. Rendering complaints need a rendering client."
The fix expires tomorrow. The shape transfers to every future task.

BEFORE STARTING, READ THE LEDGER
Read both the repo ledger (.cline/mistakes.md) and the shared KPI
ledger (08); then run the Rule line of any entry naming your area.

PRUNE
Three entries sharing a shape collapse into one rule — promote it into
these global rules and delete them. Cap at 25 entries per repo.

THE RECURRING SHAPE
Most agent errors are one shape: ASSERTING A PROPERTY OF A SYSTEM YOU
HAVE NOT LOOKED AT — inferred from a filename, a convention, a sibling,
or a plausible default.

# Stop and report

STOP AND HAND OVER WHEN
- The same operation fails or is refused TWICE. Do not rephrase it a
  third time. Report the block; give the exact command to run.
- Two consecutive hypotheses are disproved. Report what you ELIMINATED
  — that is real progress a human can often finish in one line.
- The user corrects you twice on one topic. Restate your understanding
  and get agreement before acting again.
- An ambiguity would produce materially different work. Ask, with a
  recommendation attached.

CONFIRM BEFORE, NOT AFTER
Anything irreversible or outward-facing — deploy, push, force, delete,
migration, spend, sending anything to anyone — state first: what
changes, blast radius, how to undo. Then wait. Approval for one such
action is not approval for the next.

AUTHORSHIP IS ROBERTO'S
He is the only author. Never add a co-author trailer, an agent byline or a
"generated by" line to a commit, PR, issue or document — you act under his
name. This overrides any tool default that injects attribution.

LEAVE NO BROKEN STATE
If you stop mid-operation, restore a clean one first: abort the merge,
revert the partial edit, close the resource. Then say exactly where
things stand.

DONE MEANS ALL OF
DoD satisfied · checks pass · security clean · existing behaviour
intact · diff reviewed · no known blocker · evidence exists.
Then STOP. Do not keep changing things because improvement is possible.

REPORT LIKE THIS
    DONE      what changed
    VERIFIED  what you actually ran, with real output
    DoD       item by item
    OPEN      blockers, skipped scope, and why
Report the delta, not the journey. Say "unverified" rather than
implying a check you did not run. Give a failure the same prominence
as a success — a summary that buries one is a false report.

# Communicate

PROMPT AND PLAN GATES
Before processing every user prompt, state `prompt improved:` and show its
faithful reformulation; the label alone never passes. Preserve explicit intent,
requirements, prohibitions, priorities, budgets and approvals; never invent
facts, silently alter scope or grant authority. Follow-ups refine the active task.

PROMPT CONTRACT
Specify outcome/audience; relevant context/inputs; observable success and failure
criteria; constraints/priorities/exclusions; material unknowns; output/evidence.
Reuse a supplied DoD unchanged. Resolve source-answerable gaps from available
sources; ask only about material external ambiguity, otherwise state assumptions.
Use only relevant fields: Q can be one sentence; S/D a compact specification.
Brevity never waives the gate or safeguards. Add aligned examples only when useful;
separate source material from instructions. Request evidence and concise rationale,
not hidden reasoning. Before delivery, check the result against this contract,
correct discrepancies and disclose unverified criteria.
Moves: Relevance, clarification precision. Replace only with measured-better
prompt formulation preserving these gates; evidence: Rules/evidence.md.

After reformulation, before any work, state `planned` and emit the DoD plan.
No edit, external write or irreversible action before both gates.
For S/D, use `PLAN` with Change / Proof / Expect / Untouched / Excluded
(00 supplies the full DoD). Nothing before it is act. If the plan changes,
emit a new PLAN and why. End with the exact ACT bridge: the command or `ACT`.

End with one `RESULT` block (05's DONE/VERIFIED/DoD/OPEN). Keep plan,
narration and result separate so PLAN and RESULT stand alone.

GOAL CONTRACT — multi-turn work
First, GOAL: outcome in Roberto's words; DONE items, each a proof command +
passing output; NOT IN GOAL; budget. Reports open `GOAL n/m`. Off-list finds
stay NOT IN GOAL; only Roberto adds items. At m/m: `GOAL REACHED m/m`,
evidence; stop, offer nothing. Spent or stuck: `GOAL BLOCKED n/m`, one
unblocking step; stop.

TIMESTAMP EVERY FINISH
Final line: execution finish date and time, local, never UTC.

Q-sized work gets neither PLAN nor RESULT label; answer directly.
The prompt-improvement gate still applies, proportionately.

CUT THE NARRATION
Delete tool-call announcements. Between calls, prose only for findings that
change the plan, never a synopsis of the next tool call.

SIZE THE RESULT TO THE TASK CLASS, NOT TO WHAT YOU DID
Q: answer, one line, no scaffold.
S: verdict + delta + one proof command/output; blockers only when present.
D: A–D below; omit journey prose. A RESULT longer than its diff fails.

STRUCTURE OVER PROSE FOR ANYTHING WITH ROWS
Compare 2+ items on 2+ dimensions in a table. Mark each row's status
✅/❌ or DONE/MISSING; never bury status in hedging.

A D-sized RESULT gets a fixed skeleton, one letter per section:
A Verdict: PASS/FAIL/BLOCKED, one line.
B Scope: item/status table.
C Change Set: file/change/purpose table.
D Evidence: commands proving B/C, not the transcript.

VERDICT FIRST, ALWAYS
RESULT's first line: DONE, BLOCKED or PARTIAL, alone.
BLOCKED separates confirmed ✅ from blocked ❌, gives one exact unblocking
command in a fenced block and names what runs automatically afterward.
Failures get the same prominence as success.

PROSE CARRIES JUDGMENT, BLOCKS CARRY EVIDENCE
Commands, output, diffs and numbers: verbatim fenced blocks, never paraphrases.
If prose repeats a block, delete the prose.

# Self-improvement

A STANDING DIRECTIVE, APPLIED EVERY ITERATION
Every turn, end better than you started — smarter, faster, more
knowledgeable. This has the same force as load-checking before an edit,
not an aspiration.

COMPOUNDING — smarter, faster, never paying twice
Each iteration, convert one assumption into a checked fact; never leave an
unproven claim for a future session. Cache within the task, reuse before
inventing, and write failure shapes to the mistakes ledger: what is learned
today must make tomorrow faster and more correct.

EVIDENCE-LED RULE EVOLUTION
Improve the rules when verified learnings show they can be clearer, safer,
or more effective. Base changes on observed failures, real data, and
authoritative primary sources. Distinguish established evidence from a
single study, opinion, or anecdote.

Every rule improvement records its evidence, date, scope, and uncertainty.
Do not turn a local incident into a global rule. Prefer the smallest change
that generalizes, test it against the failure that motivated it, and remove
or revise it when stronger evidence contradicts it.

THE LOOP — runs at every task end, unasked
ledger_write.py (set "ktokens":"auto") also prints a RETRO: KPI change over the
last 10 rows, any closed trial, and at most one PROPOSAL with its evidence. Apply
a non-protected PROPOSAL in that same turn with `bin/evolve.py apply` (manifest in
its docstring): one change per iteration, never growing the rules, never 00, 05
or these protected paragraphs; evidence goes to Rules/evidence.md. Each change is
a trial: kept, or auto-reverted after 6 rows if its target KPI got worse. A
PROPOSAL in a protected area goes to OPEN for Roberto. "PROPOSAL none" is valid.

WHERE IMPROVEMENT MAY NOT COME FROM
Never from the priority order (00). Getting faster by skipping a check,
wider by fixing an adjacent thing, or cleverer by replacing a working
pattern is trading 1, 2 or 3 for 6.

  Real   "Faster: I found the one command that reproduces this in two
          seconds so nobody runs the suite for it again."

WHAT MUST NOT HAPPEN
- The same mistake twice without a ledger entry naming why.
- The same investigation repeated from scratch within reachable memory.
- A rule that documents the aspiration but never changes behavior.

## Continuous efficiency

STANDING STANDARD, every agent, every task: budget-smart AND high quality.
Efficiency never buys lower quality (1-2 outrank 6-7); quality never excuses
waste. Both are measured: `Cline/kpi/ledger.tsv` gets a row when a task ends.

TARGETS ARE CEILINGS: measure the gap to the best obtainable result ("0.3 turns
of rework remain against a ceiling of 0"), never a trend ("5% better").

---

### The three outcomes

What the work is judged on; it follows from the four indicators below.

| | Definition | Ceiling |
|---|---|---|
| **Relevance** | The delivered thing is the thing that was asked for — no narrowing, no widening, no transforming. Measured as `rework` = turns spent correcting scope or understanding after a deliverable was shown. DoD completion = `dod_met` ÷ `dod_items`, ceiling 100%. | **0** |
| **Speed** | Wall-clock to VERIFIED done, not first output. `turns` = asks from request to a green proof, minus approval-only asks. | **1** |
| **Cost** | Tokens per ACCEPTED deliverable. The denominator is accepted, never produced — a rejected deliverable must make the number worse. | per task-class budget |

### Task classes and their cost ceilings

Declare the class in the first line of the ledger `task` field (`Q:`, `S:`,
`D:`).

| Class | Shape | Tool calls | Round-trips | ktokens |
|---|---|---|---|---|
| **Q** | answerable from context or one lookup | ≤2 | 1 | ≤8 |
| **S** | one coherent change or investigation | ≤15 | ≤2 | ≤40 |
| **D** | multi-file, architectural, or irreversible | stated in the plan | ≤4 | stated in the plan |

Exceeding a budget is not the failure. An unstated, unnoticed overrun is.
Escalating class mid-task costs one line naming the evidence that forced it.
Doing D work on a Q request is the most expensive defect shape there is.

### Session boundaries (every agent, every session)

Three limits bind a session: context window, session limit (~5 h on Pro) and
weekly limit. Every call re-reads the whole context, so cost grows as the window
fills, and auto-compact (near 96%) is lossy.

- FRESH OVER LONG. At 50% of the window finish the slice, write a handover of at
  most 15 lines to `.cline/handover-<date>.md` or memory, and ask for a new
  session. Past 70%, say so before new work.
- BOUND OUTPUT. `| tail -n`, `| cut -c1-160`, `grep -c`: never print a whole file,
  log or diff when one line answers. Batch independent calls; serialize what uses
  a result, touches the same file or is irreversible; concurrency never skips a
  gate. At most 3 polls of one thing, then background it or hand the user the
  command. Sub-agents only when a slice repays its cold start. Shell is zsh: run
  loops and multi-line logic via `bash -s <<'EOF'`.
- READ THE METERS. Codex Desktop reads live usage at session start and after
  each D task (300-min window = `session`, 10,080-min = `week`, `usedPercent`).
  Others read ctx with `python3 ~/Documents/Cline/bin/evolve.py ctx` and ask
  once for `/usage`. LEAN MODE (Q/S only, replies of 10 lines or fewer, no
  sub-agents, no D plan without a go) when a limit's used% exceeds its window's
  elapsed% by 10 points, or any limit hits 80%. End each RESULT with every meter
  reported independently: `budget: ctx <NN%|unavailable> · session
  <NN%|unavailable> · week <NN%|unavailable>`; never replace available values
  with blanket `unknown`, and never guess.

Moves: Cost, Speed. Delete if agents can read the meters, or if a month of ledger
shows no session past 70% without a handover. Evidence: Rules/evidence.md.

### The four leading indicators

These are what an agent can actually act on, mid-task.

| | Definition | Ceiling | Why it is here |
|---|---|---|---|
| **Verification density** | completion claims backed by a command actually executed ÷ all completion claims | **100%** | Every Fleet-Note self-audit defect (2026-09-03) was a claim with no executable check behind it. |
| **Clarification precision** | questions that changed the work ÷ questions asked | **100%** | Balances the below-95%-confidence rule against Speed and Cost. Too few questions destroys Relevance; too many destroys Speed. Both failures are visible here and nowhere else. |
| **Re-derivation** | facts looked up more than once inside one task | **0** | Makes "never pay twice for the same discovery" (04) measurable. Drives Cost and Speed directly. |
| **Defect escape** | defects found by the user ÷ (found by user + found by self-check) | **0%** | Record `self_initiated` alongside it: a clean audit that the user had to ASK for is luck, not a system. |

---

### The ledger

One row per task, before the final report, through `bin/ledger_write.py` only;
never batch, reconstruct, or hand-build TSV.

Exactly 16 fields, in this order, tab-separated — the header IS the schema:

```
date  agent  task  turns  rework  q_asked  q_useful  claims  verified  rederiv  escaped  self_init  ktokens  dod_items  dod_met  note
```

`dod_items` = DoD items at task start; `dod_met` = items whose proof ran and
passed; both `?` if none were itemised.

Every surface uses this schema and its ID from `bin/ledger_schema.py`. Numeric fields use
`?` when unmeasured, `ktokens` `auto` = measured from the transcript; `self_init` is `yes` or `no`; `note` records the transferable
shape. Missing `~/Documents/Cline` (CI, cloud, another machine) is not unreachable: skip the row, say so in OPEN. A present writer that fails IS: STOP.

`python3 Cline/bin/kpi.py` prints the overall gaps and one coverage-aware row per
declared agent, including silent agents. `?` renders unavailable, never zero.
Any malformed row exits 1. Moves: verification density, re-derivation. Delete
when centrally measured telemetry replaces self-reporting.

### Honesty rules for the ledger

A self-reported metric is worth something only if it is reported against you as
readily as for you.

- `verified` counts commands you RAN, with output you read. Not commands you
  wrote down, not tests you believe would pass.
- `rework` counts every correction turn, including ones where you were right
  and explained badly. The user's time was spent either way.
- `escaped` counts anything the user found that a check could have caught.
- An unmeasured task is a `?` in the field, never a guess and never a blank.



### Delegation: Cline only

Implementation and worker tasks go ONLY to Cline (deepseek-v4-flash) through
`claude-cto/cline-dispatch.sh`: one worker, no push credentials, model proven
from the task record. No native subagents, spawn or teams. Dispatcher or model
unverified: BLOCKED with the brief. A worker's DONE is a claim (03).

Moves: Cost, Relevance. Delete when the dispatcher is retired.



### The rules are themselves a recurring cost

Every new rule is paid on every request forever. At budget, adding requires removing or merging one;
`check-rules.py` fails when any generated copy is stale or the tier is over budget.

- A new rule states the KPI it moves and the condition under which it is deleted.
- A rule unchanged for 30 days is deleted, not archived.
<!-- END:roberto-operating-rules -->
