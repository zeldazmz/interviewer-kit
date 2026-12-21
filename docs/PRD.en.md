# Interviewer Kit · v4.6 Product Requirements Document (PRD)

> Interviewer-side person-role fit question guide generator
> GitHub: zeldazmz/interviewer-kit · Release: v4.6 · Dec 2026
> Chinese edition: [PRD.md](PRD.md) · v4.6 formatted document: [Interviewer Kit · v4.6 PRD (docx)](<Interviewer Kit · v4.6 产品需求文档（PRD）.docx>)

---

## 1. Product Positioning and Target Users

Interviewer Kit is an Agent Skill. In a single conversation it takes a resume file and role requirements (JD text, or a role profile collected through guided selection) and automatically produces a **structured, editable, exportable** interview question guide in HTML. Its core goal is to let business interviewers who have never received structured-interview training walk into the room with question cards that are grounded in a clear methodology and anchored to the candidate's real experience, turning "gut feel" into "evidence."

**Target users:**

| Role | Usage scenario |
|---|---|
| HRBP / recruiting manager | Use it as a tool yourself, and distribute its standardized output to business interviewers |
| Business interviewer (hiring manager) | No need to design questions; open the HTML and ask |
| Headhunter / external assessor | Structure candidate assessments and accumulate them as role assets |

**What it is not:**

- Not an AI interview robot (no automatic voice / video / scoring)
- Not a question-bank product (no "50 generic interview questions")
- Not a replacement for an ATS / HRIS

---

## 2. Problem Space: Why Interviewers Need "Someone Else to Design Their Questions"

The most common interview-preparation behavior among business interviewers:

> Glance at the resume → think of two questions on the spot (e.g., "tell me about your biggest challenge," "why are you leaving") → walk into the room

This behavior has three systemic flaws:

1. **Questions are not anchored to the resume**: generic questions never intersect with the candidate's specific experience. Any candidate can fit a STAR story to them and pass; the interviewer cannot measure real capability.
2. **Capability judgment skips a step**: the interviewer skips "establish the candidate's real facts first" and jumps straight to capability inference. As a result, "he says he led a team of 20" and "he actually had a span of control of 20" get conflated.
3. **Pacing spins out of control**: 30 minutes cover only two projects and the remaining 25 minutes drift; or 30 minutes cover 10 topics and none is explored deeply.

The HRBP's problem as the coach: a new outline must be written from scratch for every interview, and the business interviewer may not even follow it. Cost is repeated, and quality is uncontrollable.

---

## 3. Methodology Design

### 3.1 Core Thesis: Interviewing Is Prediction, Not Audit

People who have actually done the work naturally reveal granularity when narrating their experience. An audit stance yields no new facts; it only pushes the candidate into a defensive mode.

This methodology does not aim to "catch the candidate lying." It aims to "help the interviewer surface the candidate's real experience and, on that basis, judge what this person can deliver in this role and how long they are likely to stay."

Structured verification (education, pay statements, employment history segment by segment) belongs to the HR interview and the background check. The business interview keeps only capability-relevant fact checks, in the stance of a curious information gatherer, not a judge.

### 3.2 Candidate Profile Guide (Before Fit, Laid Out Neutrally)

Before making any fit judgment, lay the candidate out first. The profile guide has four parts:

| Part | Rule | Purpose |
|---|---|---|
| **One-line positioning (four segments)** | Current positioning / career foundation / strongest playbook / objective shortfalls, stated neutrally in 60–90 characters; shortfalls use a "but" turn and state facts without a verdict | Written into the HTML header; HR can forward it to the business side directly |
| **Career path (conditional expansion)** | Render a timeline table only when any of these holds: ① 3+ roles ② a gap of 3+ months ③ a jump up or a step back ④ repeated lateral moves at the same level; otherwise one sentence | Show path complexity at a glance; gap rows get their own row and are flagged red |
| **Capability three-column inventory** | Validated capabilities / self-claimed capabilities pending validation / clearly missing capabilities, kept symmetric; an empty column is written as "None" | Avoids the "selling the candidate" feel of highlighting only strengths, and surfaces gaps directly |
| **Key number anchors** | Extract every number from the resume, positives and negatives side by side, unfiltered; rendered as cards, with conflicting or baseline-free numbers marked warn and red-line items marked red | See at a glance which numbers are solid and which are doubtful; also the raw material for the F1 fact ledger |

### 3.3 Fit Diagnosis (Downgrade Rules Are Mandatory)

The overall rating has only three levels: **High / Medium / Low**. The downgrade rules cannot be bypassed:

- A hard red line is hit (doubtful employment history / frequent job changes / compensation far above budget / completely unrelated industry) → drop one level and add a warning
- A dimension is a gap and belongs to the role's core responsibilities → cannot be rated High
- A preferred item is a gap → does not affect a High rating, but must produce one Type R question to verify it
- Any dimension judged a gap must be written into the checkpoints and routed through the gap-question channel; noting it without following up is not allowed

Two further cross-checks sit outside the per-dimension table but inform the judgment:

- **Success-factor comparison** (2-3 items): does this *person* resemble someone who does well in this role? All dimensions met but success factors mismatched usually means "capable but not a fit"
- **Industry-mechanism fit** (3-5 items, when an industry pack is loaded): did he actually operate inside these mechanisms, or only watch from the side? This affects confidence in the overall rating but **never downgrades it on its own** — mechanism unfamiliarity can be learned, capability and motivation cannot. Only when the role "requires bringing your own industry resources to open shop" (e.g., a new region from 0 to 1) does a mechanism gap count as a core gap

### 3.4 Question Types and Allocation (v4.6: Doubt-Driven, Types Are Labels Only)

**Questions grow out of doubts, not out of type quotas.** Before writing anything, list the resume's **decisive doubts** in three lines — the few questions the interview must be able to answer, each with a rule of the form "if all he can say is X, judge Y."

| Step | Rule |
|---|---|
| Where doubts come from | Quality of the performance numbers; whether the big deals were his or the platform's; whether resources transfer to a new platform; whether management is real; motivation and stability. Five at most — more means the profile was not read carefully enough |
| Question count | One must-ask question per doubt; three doubts = three core questions + one migration scenario + one motivation question = five questions. Six or seven questions only when there are five doubts |
| Merging | All follow-ups on the same doubt merge into one question; never split it into "timeline card + management card + individual-sales card" |
| Labels | F1 fact ledger / F2 mechanism probe / S success factors / C forward-looking scenario / R risk verification / M motivation close are header labels only, **not quotas**; never add a question to complete the set, never split one to keep the count down |
| Structure | **5 must-ask (6 for management roles) + 2 optional** — seven cards in total, each bound to one doubt |

Where each type sits (used to check for omissions, not as a ratio):

| Type | Focus | Key constraint |
|---|---|---|
| **F1 Fact ledger** | What he actually holds: customer base and decision levels, composition of the numbers, real span of control, project playbook | Always first; **for outcome roles (sales / key accounts / channel / customer success) the "customer base + personal quota" pair is mandatory and sits second, right after the timeline** — it may not be demoted to optional |
| **F2 Mechanism probe** | Where he stood in the system: whose hands the budget is in, who writes the specs, which credential is missing, how payment flows | At most 2 questions; must keep a legitimate "not my seat" exit; ask about division of labor, not knowledge |
| **S Success factors** | What someone good in this role looks like → compare that against the candidate's actual experience | Never rewrite the JD into a question; every question anchors to one established fact |
| **C Forward-looking scenario** | Hand him a real role scenario to handle on the spot; gap questions live here | **First choice is highlight transfer** (move his strongest playbook into the target environment and ask him to adapt it); must contain ≥2 facts that only hold locally or for that customer group |
| **R Risk verification** | Doubt verification and gap attribution | Enter with a neutral frame; check facts, do not interrogate |
| **M Motivation close** | Two-way choice: what he wants, what the role offers | Always last |

Three mandatory constraints: F-type questions come before S/C/R; every S/C/R question must anchor to an established fact; F2 must keep the "not my seat" exit.

### 3.5 The Three-Step Management Probe (Prevent People Who Have Never Managed from Making Up Answers)

The most common mistake interviewers make: asking a candidate who has never managed a team, "If you were to lead 20 people, how would you structure it?" Someone without real management experience can only make things up.

| Step | What to do | Purpose |
|---|---|---|
| **① Establish the real span of control (F1)** | How many direct reports / indirect reports / who holds appraisal authority, people authority (hire / exit), budget authority | Use **authority boundaries** to judge what he actually managed. No people authority + fewer than 5 direct reports → **hard gap**; skip the next two steps |
| **② Probe management actions through real experience** | The hardest role you ever hired for / the most difficult report / an organizational change you ran / whom you exited | The five dimensions of **hire, develop, deploy, retain, exit**, each question anchored to a real person or event |
| **③ Extrapolate (only with evidence)** | Expanding from X people to 20, whom would you hire first and why | Extrapolation grounded in real experience, not invented design |

**v4.6 adjustment:** span of control (how many people, how you manage them) merges into the fact-ledger question's follow-ups instead of taking its own card; with no real management evidence, the scenario question is skipped rather than wasted. Only when management is the role's primary responsibility does the must-ask count rise to 6, with one highlight question removed.

### 3.6 Industry-Mechanism Layer (Step 2.5, Silent, No Added Interaction)

A silent step before question design: the model reads the industry pack and deconstructs the mechanisms itself, and **never asks the user "how does the deal chain work in your industry"** — users cannot answer it accurately, and every extra dialog is another chance to lose them.

One-line principle: **mechanisms are not exam questions; they are a reading ruler and a scenario generator.**

**Three hard rules:**

| Rule | Content | What breaking it looks like |
|---|---|---|
| **R1 Mechanisms feed question design and reading, not the question itself** | Mechanisms are used to build scenarios, set probes, and write listening points. The only exception: the role itself tests industry knowledge (industry expert, pre-sales director, solutions architect) | The card asks "name the five government procurement methods" |
| **R2 Ask about division of labor, not knowledge** | Standard phrasing: "who was driving this, where were you in the chain, who did you go to when it stalled" | The candidate can only say "I'm not sure about that part" and cannot name a single role |
| **R3 Listen only for contradictions, not ignorance** | A red flag is recorded only when the claim **contradicts** the mechanism; plain "don't know" is information | Judging a candidate fake because he cannot recite credential tiers |

**Six faces of a mechanism** (every mechanism must land on one, otherwise it is small talk): ① customers and budgets ② deal chain ③ credentials and compliance ④ cash flow ⑤ magnitude ⑥ reporting conventions. Face ⑤ is used only to judge "is this number plausible for this industry," never "is this person good."

**Five silent steps**: industry determination (customer type × product line × business model × entity type) → load **one** primary pack → write 1-2 mechanisms per face, keeping only those tied to the role's daily actions → pick 3-5 hooks by discriminating power → tag `source` (pack/model/web) and `confidence`, binding usage to confidence:

| Confidence | Permitted use |
|---|---|
| High | Main question and reading anchors |
| Medium | Follow-up branches only, phrased as "generally / usually" |
| Low | Background only; never in the question or the output |

**Three reading tiers (to prevent false negatives):**

| Tier | Behavior | Handling |
|---|---|---|
| A | Can explain the mechanism + has lived it | Raise credibility |
| B | Can explain the mechanism, no first-hand experience (accurate positional read) | **No credibility deduction; must never be read as C** |
| C | Cannot explain it, or clearly contradicts it | Strong red flag |

Getting tier B wrong makes the whole method unusable in real interviews — most candidates "know but never did" the upstream and downstream mechanisms.

**Industry packs**: each pack under `references/industry-packs/` has 12 sections and is written as "mechanism + probe," not as knowledge entries. Load only one primary pack at a time; when model knowledge conflicts with a pack, the pack wins; if a pack is clearly outdated, lower confidence rather than delete entries. Currently available: government & enterprise ICT / cybersecurity (`gov-ict-security.md`).

### 3.7 Teaching Card Structure (Six Parts, Front Stage and Reading Area Always Visible)

Each card is a teaching unit for the interviewer, not a script to read aloud. The old "design rationale" section is gone — why the question is asked now lives inside the wording that quotes the resume and names the contradiction.

| Part | Content | Requirement |
|---|---|---|
| **Header** | Question number + type label (F1/F2/S/C/R/M) + must-ask/optional + per-question time + one-line purpose + the doubt it covers | Every question binds to one decisive doubt; also used to locate cards when exporting by channel |
| **Main question** | Quote the resume → name the contradiction or measurement ambiguity → ask about the present | At most 2 sentences of setup plus a single question; the question must be behavioral; number audits move down into follow-ups |
| **Follow-up path** | 3-5 items, each tagged with a tactic | Every follow-up must demand a **deliverable** (name the customer, give the baseline, name one person you exited, show the contract amount page) or offer an **alternative hypothesis**; no tag-coverage or character limits |
| **What you should know after this** | One sentence | What this question must be able to answer |
| **Reading and response** | 2-3 rules: hearing A → means B → do C | Directions are deep / lateral / stop, and **at least one must be a stop-loss** (a signal after which you stop and move on) |
| **Strong-answer anchors / Red flags** | Two side-by-side sets of listening points, 3-5 each | Anchors cover both the strength axis (how good) and the authenticity axis (did he really do it); no scores or ratings; full sentences allowed |

### 3.8 Post-Generation Self-Check (Five Validity Rules)

Ask "is this question still valid" of every card; cards that fail are redone:

1. **Doubt mapping**: every must-ask question points back to one decisive doubt — would removing it change the hiring decision? If not, demote it to optional or delete it
2. **Main question quotes the resume**: it contains project names, numbers, or contradictions unique to this resume; if the question still works with the candidate's name masked, rewrite it
3. **Follow-ups are provable**: at least two follow-ups per question demand a deliverable or offer an alternative hypothesis; questions made of nothing but process interrogation get rewritten
4. **The reading area can decide**: reading and response rules read "hearing A → means B → do C" and include a stop-loss
5. **One question tests transfer**: the strongest playbook is moved into the target role's real environment, with ≥2 facts that only hold locally or for that customer group

Format metrics (tag coverage, per-item length, six-type quotas, follow-up counts) no longer constrain generation; they are left to the template and design judgment.

### 3.9 Time Allocation (Timed by Doubt)

Do the physical math first: of 30 minutes, only 20-22 remain for real depth after opening and closing.

| Type | Per-question budget | Note |
|---|---|---|
| F1 Fact ledger | 2' | Facts only, no motivation probing; 2-3 questions may share the clock |
| F2 Mechanism probe | 4' | Asks about position, not knowledge; must allow a fast stop-loss |
| S Success factors | 5' | One story told fully, 2-3 rounds of follow-up allowed |
| C Forward-looking scenario | 6-8' | The most expensive question; reserve it for the most realistic work scenario |
| R Risk verification | 3-4' | Neutral entry, facts only, no interrogation |
| M Motivation close | 4' | Two-way, including role-side information for the candidate |

- **The agenda schedules must-ask questions only and totals exactly 30'**; each row carries time range / segment / goal / duration, and the goal states the decisive fact this question must obtain
- **The 2 optional questions never enter the agenda**: they cover "this answer was vague, take another angle" or "we moved fast, there is time left" — arriving with 7 cards and running 5 is the normal state
- **Outcome roles** may run two F1 questions as must-ask (timeline + customer base), demoting gap attribution to optional and folding the agenda from five segments into four
- **The HR interview outputs no agenda**; it closes with a general pacing card (opening setup / five-minute close / follow-up etiquette)

### 3.10 Hard Constraints on Wording and Stance

| Rule | Description |
|---|---|
| Use formal "您" in Chinese throughout | "你" is prohibited; English uses a standard interview tone ("walk me through…") and avoids STAR-template phrasing |
| No leading or interrogating questions | "What exactly…", "Is it the case that…", "Have you ever…" are always rewritten into a curious tone |
| No question-bank phrasing | "Pick another one," "Give me three examples" → "Could you recall…", "Could you walk me through…" |
| Sensitive topics use a neutral frame + options | Gaps and short tenures get an easy exit option before the question; no direct pressure |
| Pre-known off-record signals are approached sideways | Arbitration, non-compete, disputes are never confronted or judged on the spot; they are split into four neutral angles — exit boundaries / contractual constraints / identity boundaries / references — and consistency goes to the background check and HR interview for written records |
| Opening stance = information gathering | "Let's spend a few minutes aligning on your basic situation first, so we can talk about specifics later" |

---

## 4. Output Form

### 4.1 Modular HTML (8 Modules)

```
header      → Header: candidate / target role / one-line four-segment positioning / focus chips / internal-use watermark
profile     → Candidate profile guide: conditional career path + merged capability three-column and number-anchor block (warn / red)
match       → Fit diagnosis: High / Medium / Low badge + one-line summary + per-dimension met / partial / gap tags
checkpoints → Checkpoints: red line / core / general tags + trigger signal and verification method
biz         → Business interview question list: doubt-driven teaching cards (type label + must-ask/optional, one doubt each)
hr          → HR interview question list: structured four-part template or AI free-form set
agenda      → Time allocation and pacing: 30-minute doubt-based table (four-column grid) + pacing card
footer      → Footer: generation notes and edit / export hints
```

All modules carry `data-mod="xxx"` markers that the JS rendering engine uses to locate and fill content; exports keep or drop modules per the business / HR / all three channels. The header keeps the "Internal Use Only · For Interview Evaluation" watermark (editable, deletable).

### 4.2 Editing Capability

Click any text block to edit in place:

- Text input is debounced at 500ms and saved automatically; adding or removing cards and focus chips saves immediately; edits are flushed when leaving edit mode
- Reopening the file restores the previous state; the storage key carries a version prefix and is isolated per output path so different candidates never overwrite each other
- "Reset" clears local records and restores the AI-generated version
- When storage is unavailable (private mode / quota full) it degrades silently without affecting editing or export

### 4.3 Three-Channel Export

| Channel | Content | Use |
|---|---|---|
| Business interview | header + profile + match + checkpoints + business cards + agenda + pacing card | Send directly to the business interviewer |
| HR interview | header + profile + match + checkpoints + HR list + pacing card | Send to the HRBP |
| All | Complete 8 modules | Archive / share |

**Export layout: 750px desktop first**

- The clone is fixed at 750px wide and the `.narrow` class is removed; portrait rules do not apply to the export
- Integer 2-3x scale; a 750px layout outputs 1500px and above, with sharp text on Retina screens
- Segmented rendering at 1500px CSS height avoids blank long images; PNG over ~12 MB is downgraded to JPEG
- Export is always complete (the reading area is already visible), with no "expand first" step; failures raise a toast and busy-lock prevents double clicks

### 4.4 Responsive Behavior

- Desktop: fixed 750px content width, centered page
- At ≤600px viewport: real portrait layout (canvas 100% wide, no proportional scaling, body text ≥14px, main question 17px, anchors and red flags stacked, follow-up tags on their own line)
- 600-820px: proportional scaling transition

---

## 5. Input Protocol

### 5.1 Three Input Modes

| Mode | Input | Dialogs | Use case |
|---|---|---|---|
| Default | JD + resume | JD fast track: 1 dialog; no JD: 3 selection dialogs | First time hiring for a role |
| Role library | Saved role + resume | 0-1 | Repeat hiring for the same function |
| Resume only | Resume | ≤1 | No JD; fit is marked "lacks role anchoring" |

### 5.2 JD Fast Track (One Confirmation Dialog)

First ask one plain-text question — "Do you have a JD? Paste it and I will extract the profile directly, leaving only one confirmation dialog; otherwise we go with three selection dialogs" (plain text, not counted as a dialog).

The extraction produces a three-level structure; none may be skipped:

| Level | Content | Destination |
|---|---|---|
| Structured dimensions | Direction / level / years / education / responsibility focus, mapped to profile keys | Profile key-value pairs; mapping is mandatory |
| JD-specific requirements | Sentences that map to no existing key | `jd_specifics[]`, shown as supplementary fit rows |
| 2-3 success factors | What someone good in this role looks like | `success_factors[]`, the anchor for question sources |

Cleaning constraints: company names, brand names, and internal project codes in the JD are never written into any field other than `jd_raw`; for overlong JDs only responsibilities and requirements are extracted; the raw JD is extraction input only and never feeds question design directly.

In the confirmation dialog, **`hr_mode` (HR interview: template or free-form) is mandatory and has no default** — it is a content-format choice that only a human can make. Unanswered items such as company stage fall back to defaults and are noted in the output.

### 5.3 No JD: Three Selection Dialogs

Dialog 1 = basic role profile (direction / level / years / education); dialog 2 = capability profile (responsibilities / capabilities / industry / adaptive fourth question); dialog 3 = preference calibration + HR interview mode + HR pre-known candidate information. **Never split into more than three**, and each question accepts free text in place of or in addition to options, with free text taking precedence.

Industry mechanisms are **not** asked in dialogs: deal chain, cash flow, credential thresholds, magnitude, and reporting conventions are deconstructed silently by the model. Dialogs ask only three things — what the role needs, which HR interview format to use, and what the HR already knows about the candidate.

### 5.4 Role Library

The library is read from and written to the user data directory `.interviewer-kit/common_jobs.json` (the bundled `data/common_jobs.json` is only an empty template, copied to the user directory on first use). On delivery the skill asks once whether to save the role; it writes only after confirmation.

A saved role may carry `industry_notes` (3-5 mechanism summaries used this time, plus confidence) to save one round of inference when the role is reused. Full industry-pack data never enters the role library nor the `SKILL.md` body — methodology, data, and personal accumulation stay in separate files.

Conflict priority: user override > `profile_notes` > JD extraction > defaults.

---

## 6. Compliance Hard Constraints

1. **No marital or childbearing questions**: do not ask about marriage, childbearing, or family situation; stability assessment is always reframed as work-arrangement questions ("Can your schedule cover X days of travel per month?")
2. **Do not apply Chinese wording to overseas roles**: English outputs are restructured per `en-localization.md` into Work Authorization / Compensation Expectations / Role Alignment / Motivation & Availability; age, marital status, nationality, religion, and disability are never asked; salary questions ask expectations only, never history; data and recording transcription require disclosure and consent; the footer keeps a not-legal-advice disclaimer
3. **Education, pay statements, and employment verification** belong to the HR interview and background check; the business interview keeps only capability-relevant fact checks
4. **Output confidentiality**: outputs are confidential material for internal interview evaluation only, and must not be uploaded to the public internet or sent to unauthorized channels; the header watermark stays
5. **PII minimization**: outputs contain the candidate's name by default — replace it with a code or alias before external sharing; repository samples and documentation examples use fictional names and fictional histories only, with no real names, employee IDs, phone numbers, or organization-identifying information
6. **Compliance boundary for mechanism questions**: ask only "how did you handle it, who did you work with" — never trade secrets (a former employer's pricing, bid ceilings, evaluator lists, customer budget files); never induce a candidate to admit wrongdoing (bid rigging, companion bidding, kickbacks). Presuming guilt is itself a violation

---

## 7. v4.6 Upgrade Summary (vs. v1.1)

- **Doubt-driven allocation**: questions grow out of decisive doubts; the five source types become labels. F splits into F1 fact ledger / F2 timeline and measurement, with the customer base mandatory for sales roles and placed right after the timeline. Standard structure is 5 must-ask + 2 optional, each bound to one doubt
- **Teaching card rewritten (six parts)**: three-part main question (quote → name the contradiction → ask about the present); 3-5 follow-ups, each demanding a deliverable or an alternative hypothesis; the reading area is always visible and reads "hearing A → means B → do C" with a stop-loss; the "design rationale" section is removed
- **Four-segment one-line header**: current positioning / career foundation / strongest playbook / objective shortfalls, replacing the single fit-conclusion sentence
- **Profile modules merged**: the capability three columns and the key number anchors merge into one block, with anchors rendered as cards graded warn / red
- **Agenda as a grid**: time allocation becomes a four-column grid, timed by the weight of each doubt and scheduling must-ask questions only
- **Sideways handling of pre-known signals**: arbitration, non-compete, and disputes are never confronted or judged; they are split into four neutral angles — exit boundaries, contractual constraints, identity boundaries, references
- **Ten-item self-check reduced to five validity rules**; scenario questions prefer highlight transfer (with ≥2 local facts); span of control merges into the fact ledger's follow-ups
- **Industry-mechanism layer**: new `industry-mechanism.md` and industry packs (government & enterprise ICT / cybersecurity first), aligning deal mechanics and role division before question design
- **Editing and export**: edits persist in localStorage (isolated per output path, resettable); export is always complete, 750px desktop first

---

## 8. Change Log

| Version | Date | Content |
|---|---|---|
| v4.0 | Dec 2026 | Mechanisms moved to the model side (Step 2.5), F1/F2 split, live branches, per-question budget, government ICT / security pack |
| v4.1 | Dec 2026 | Reading ruler reworked; narrow-screen typography fixes; gap follow-up added; dangling `examples/` reference removed |
| v4.2 | Dec 2026 | Front stage / back stage split, 7 must-ask → 5 + 2 optional; main questions de-audited; gap-attribution question added |
| v4.3 | Dec 2026 | "Reading ruler" module deleted (duplicated the per-card listening points); collapse layer moved to `.qc-back`; export made complete |
| v4.4 | Dec 2026 | F1 weight rule for outcome roles: customer base + personal quota mandatory, right after the timeline |
| v4.5 | Dec 2026 | Card slimming: "design rationale" and "mechanism basis" removed; reading area always visible; live branches lose their frame |
| v4.6 | Dec 2026 | Doubt-driven allocation replaces type quotas; three-part main question; follow-ups demand deliverables; reading area includes a stop-loss; highlight-transfer first for scenarios; five validity rules; four-segment header; sideways handling of pre-known signals |

---

## 9. Backlog (Non-Blocker, Future Versions)

- [ ] Redraw the flowchart (currently ASCII art in the README; Mermaid or SVG later)
- [ ] Expand the role library (`data/common_jobs.json` is only an empty template; actual roles live in the user directory `.interviewer-kit/common_jobs.json` and accumulate with use)
- [ ] A second industry pack (finance or healthcare suggested; comparable mechanism density to government ICT, and it would test whether the "role conflict family" really transfers)
- [ ] Interview transcript → retrospective report (a standalone tool outside the Skill system)
- [ ] Cross-language wording refinement (cultural adaptation hints for non-native-English HR users of English outputs)
- [ ] Harden the stop-loss threshold ("three vague answers on the same topic → change angle" is still a rule of thumb and should become a rule after ~10 real interviews)

---

## 10. File Structure

```
interviewer-kit/ (v4.6)
├── SKILL.md                      # Skill entry: triggers, workflow (incl. Step 2.5), data compliance and delivery constraints
├── README.md                     # Repository home page: pain points, solution, case demo, quick start
├── LICENSE                       # MIT license
├── .gitignore                    # Ignores local temporary files
├── .github/
│   └── workflows/pages.yml       # GitHub Pages: publishes examples/ as an online preview
├── assets/
│   └── template.html             # Single-file HTML template: inlined html2canvas, editing and three-channel export JS
├── data/
│   └── common_jobs.json          # Empty role-library template {"jobs":[]}, copied to the user directory at runtime
├── docs/
│   ├── PRD.md                    # Chinese PRD (v4.6)
│   ├── PRD.en.md                 # English PRD (v4.6)
│   └── Interviewer Kit · v4.6 产品需求文档（PRD）.docx
├── examples/                     # Fictional samples (v4.6 doubt-driven edition)
│   ├── 测试简历-网络安全销售-华东区域销售总监.docx
│   └── 测试简历-华东区域销售总监-面试清单（虚构示例）.html
└── references/
    ├── analysis-framework.md     # Profile guide / four-segment line / merged capability and anchor block / fit diagnosis
    ├── question-design.md        # Doubt-driven allocation / six-part cards / sideways questions on pre-known signals / validity check
    ├── industry-mechanism.md     # Industry-mechanism methodology: six faces / five steps / confidence tiers / translation to questions
    ├── industry-packs/
    │   ├── README.md             # Pack structure, writing rules, loading rules, how to add a pack
    │   └── gov-ict-security.md   # Industry pack: government & enterprise ICT / cybersecurity
    ├── job-profile-form.md       # Role profile: JD extraction with selection fallback
    ├── html-output.md            # HTML modules / typography and palette / export spec
    ├── en-localization.md        # English output wording and US/EU/UK compliance
    └── host-adapters.md          # Host capability mapping
```

---

## 11. Samples

Both samples under `examples/` are **fictional data** (names, companies, projects, and numbers are invented) and describe the same **cybersecurity · East China regional sales director** resume and output:

- `测试简历-网络安全销售-华东区域销售总监.docx`: fictional resume (13 years in B2B sales, 9 in cybersecurity, leading a team of six)
- `测试简历-华东区域销售总监-面试清单（虚构示例）.html`: v4.6 doubt-driven output with all 8 modules, 5 must-ask + 2 optional questions, interactive and exportable in the browser

Real cases are never distributed with the repository: outputs are named `<Candidate>-<Role>-Interview-Guide.html`, live in the task workspace, use codes instead of candidate names, and contain no organization-identifying information.
