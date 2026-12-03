# Interviewer Kit · v1.1 Product Requirements Document (PRD)

> Interviewer-side person-role fit question guide generator
> GitHub: zeldazmz/interviewer-kit · Release: v1.1.0 · Nov 2025

---

## 1. Product Positioning and Target Users

Interviewer Kit is an Agent Skill. In a single conversation it takes a resume file and JD text and automatically produces a **structured, editable, exportable** interview question guide in HTML. Its core goal is to let business interviewers who have never received structured-interview training walk into the room with question cards that are grounded in a clear methodology and anchored to the candidate's real experience, turning "gut feel" into "evidence."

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

The HRBP's problem as the intermediary: a new outline must be written from scratch for every interview, and the business interviewer may not even follow it. Cost is repeated, and quality is uncontrollable.

---

## 3. Methodology Design

### 3.1 Core Thesis: Interviewing Is Prediction, Not Audit

People who have actually done the work naturally reveal granularity when narrating their experience. An audit stance yields no new facts; it only pushes the candidate into a defensive mode.

This methodology does not aim to "catch the candidate lying." It aims to "help the interviewer surface the candidate's real experience and, on that basis, judge what this person can deliver in this role and how long they are likely to stay."

### 3.2 Candidate Profile Guide (Before Fit, Laid Out Neutrally)

**This is the new analysis entry point in v1.1**: before making any fit judgment, lay out the candidate first. The profile guide contains:

| Part | Rule | Purpose |
|---|---|---|
| One-line positioning | Objective description based on resume facts | Quick recognition |
| Career path | Render a timeline table when the resume meets any of the following (gap rows in red): ① 3+ roles ② a gap of 3+ months ③ a promotion or regression in level ④ a lateral move at the same level; otherwise use one sentence only | Let the interviewer see path complexity at a glance |
| Capability three-column inventory | Symmetric presentation: **validated capabilities / self-claimed capabilities pending validation / clearly missing capabilities** | Avoid the "selling the candidate" feel of highlighting only strengths, so the interviewer naturally knows where to dig |
| Key number anchors | Extract every number from the resume, place positive and negative side by side, without filtering (e.g., contracts 22.8M / collections 14.6M / **collection rate ~64%** / **8.2M uncollected** / **gap ~3 years 4 months**) | Let the interviewer see at a glance which numbers need verification |

### 3.3 Fit Diagnosis (Downgrade Rules Are Mandatory)

The overall rating has only three levels: **High / Medium / Low**. **The downgrade rules cannot be bypassed:**

- If a core responsibility (one of the hard requirements) is judged a gap → cannot rate High
- If employment continuity has a gap of 1+ years and the resume offers no reasonable explanation → triggers a red line → cannot rate High
- If a preferred item is judged a gap → does not affect a High rating, but must produce one Type R question to verify it

### 3.4 Five Question-Source Types (Produced in Order, with Hard Constraints)

```
F Fact-finding (2-3 questions)  →  S Success factors (3-4)  →  C Forward-looking scenarios + gaps (1-2)
   Establish the facts first          Then test the ceiling        Then test future fit
                                                                    ↓
                                                            R Risk verification (1-2)
                                                                Clear the mines
                                                                    ↓
                                                            M Motivation close (1)
                                                                Two-way choice
```

**Hard constraints on the five question-source types:**

| Type | Quota | Mandatory constraint |
|---|---|---|
| **F Fact-finding** | 2-3 questions | **Must come first**, turning vague resume claims into verifiable facts |
| **S Success factors** | 3-4 questions | Each S question's design rationale must state **which fact established by the F-type questions it anchors to** |
| **C Forward-looking scenarios** | 1-2 questions | Same as above; **scenario questions must include at least 2 specific parameters** ("Here is our store: average order value 300 RMB, peak-season budget halved…") |
| **R Risk verification** | 1-2 questions | Gaps / short tenures / core gaps must be covered by R-type questions; enter with a **neutral frame + options** ("Was this period family arrangements, starting a business, or taking a rest?") |
| **M Motivation close** | 1 question | The final question; two-way choice (what the candidate wants / what the role offers) |

### 3.5 The Three-Step Management Probe (Prevent People Who Have Never Managed from Making Up Answers)

The most common mistake interviewers make: asking a candidate who has never managed a team, "If you were to lead 20 people, how would you structure it?" Someone without real management experience can only make things up.

v1.1 introduces the **three-step management probe**. When the JD's core responsibilities include team building and management, the following order is mandatory:

| Step | What to do | Purpose |
|---|---|---|
| **① Establish the real span of control (Type F questions)** | How many direct reports / indirect reports / who holds appraisal authority / who holds people authority / who holds budget authority | Use **authority boundaries** to judge what the candidate actually managed. If there is no people authority + fewer than 5 direct reports → **hard gap**, judge immediately and skip the next two steps |
| **② Probe management actions through real experience** | The hardest role you ever hired for? The most difficult report you ever managed? An organizational change you led? Whom did you exit? | The five dimensions of **hire, develop, deploy, retain, exit**, with every question anchored to a real person or event |
| **③ Extrapolate (only when the first two steps yield evidence)** | If you were to expand from X people to 20, whom would you hire first, and why? | Extrapolation grounded in real experience, not invented design |

**Constraint:** Steps ① and ② are mandatory; Step ③ is skipped when there is no evidence, without wasting a question.

### 3.6 Hard Constraints on Wording and Stance

| Rule | Description |
|---|---|
| Use formal "you" in Chinese throughout | The informal "你" is prohibited; in English, use a standard interview tone ("tell me about…" "walk me through…") |
| No leading/interrogating questions | "What exactly…", "Is it the case that…", "Have you ever…" → always rephrase into a curious tone |
| No question-bank phrasing | "Pick another one," "Give me three examples" → always rephrase into "Could you start from…" |
| Sensitive topics use a neutral frame + options | Gaps and short tenures: "Was this period family arrangements, an entrepreneurial attempt, or taking a rest? Would you be comfortable recalling it month by month?" |
| Opening stance = information gathering | "Let's spend a few minutes aligning on your basic situation first, so we can talk about specifics later" — not an interrogation |

### 3.7 Teaching Card Structure (8 Elements)

Each card is a teaching unit for the interviewer, not a script to read aloud to the candidate:

```
┌─────────────────────────────────────────────────────┐
│ [F] Fact-finding    Main question: Could you start  │  ← Source tag + main question
│                     from your first deal?            │
├─────────────────────────────────────────────────────┤
│ Dimensions: one primary, two secondary               │  ← Dimensions
│ Primary: how to judge new-customer acquisition      │
│ Secondary: full process awareness of project /       │
│            budget / approval                         │
├─────────────────────────────────────────────────────┤
│ Design rationale:                                    │  ← Methodology anchor
│ Anchors the vague claim in the resume, "22.8M pure   │
│ software contracts in the first year"…               │
├──────────────────────┬──────────────────────────────┤
│ Strong-answer anchors│ Red flags                     │  ← Side-by-side (no scores)
│ ├─ Can name the      │ ├─ Only says "we followed    │
│ │  budget source     │ │  the process"              │
│ └─ Can name the      │ └─ Cannot say who decided    │
│    client's key      │                              │
│    decision-maker    │                              │
├──────────────────────┴──────────────────────────────┤
│ Follow-up path:                                      │  ← Tactic tag + trigger + stopping point
│ [Strength deep-dive] How much weight did your own    │
│ part carry in that deal?                             │
│   Trigger: candidate says "our whole team did it"    │
│   Stop: the fact is anchored for later S questions   │
└─────────────────────────────────────────────────────┘
```

### 3.8 Post-Generation Self-Check List (10 Items)

Every generated question guide must pass the following ten items; cards that fail must be redone:

| # | Item | Standard |
|---|---|---|
| 1 | Source coverage | All of F/S/C/R/M are present |
| 2 | F-type ordering | At least 2 F-type questions, placed before all other questions |
| 3 | Fact anchoring | Each S/C/R question's design rationale states the F-type fact it anchors to |
| 4 | Three-step management probe | When core responsibilities include team building, all three steps must be followed and Step ① must appear |
| 5 | Tag coverage | At least 9 of the 11 follow-up tactic tags are covered; no single tag exceeds 25% |
| 6 | Stance ratio | Opening / forward-looking questions ≥60%; pure verification questions ≤2 |
| 7 | Professionalism | Scenario questions include at least 2 specific parameters; no placating tone / filler words |
| 8 | Anchor format | Both axes present (strong-answer anchors ↔ red flags); no scores / ratings |
| 9 | Wording hard constraints | Formal "you" in Chinese throughout; no leading questions / question-bank phrasing |
| 10 | Management-role extrapolation | When there is no people authority + fewer than 5 direct reports, no extrapolation question appears |

### 3.9 Time Allocation (30 Minutes, Five Segments)

| Segment | Source | Duration | Intent |
|---|---|---|---|
| 1 | F Fact-finding | 4-5' | Turn vague claims into facts and build a fact ledger |
| 2 | S Success factors | 6-7' | Start from the candidate's strongest experience and test the ceiling |
| 3 | C Forward-looking scenarios | 7-8' | Have the candidate handle a real scenario on the spot to test future fit |
| 4 | R Risk verification | 4-5' | Enter doubts with a neutral frame and clear the mines |
| 5 | M Motivation close | 4-5' | Two-way choice — what the candidate wants and what the role offers |

---

## 4. Output Form

### 4.1 Modular HTML (7 Sections)

```
hero        → Candidate profile guide (career path / capability three columns / number anchors)
match       → Fit diagnosis (dimension-by-dimension table + downgrade rule explanation)
checkpoints → Checkpoints (red line / core / general, three-color tags)
biz         → Business interview question cards (9-10 cards, five source-type tags)
hr          → HR interview question list (8 sections, Mode A four-part template / Mode B free-form)
agenda      → Time allocation table (five-segment pacing)
footer      → Footer (version / methodology notes)
```

All sections are marked with `data-mod="xxx"`; the JS rendering engine locates and fills content by these markers.

### 4.2 Editing Capability

Click any text block to edit in place; edits are saved to `localStorage` and persist when the file is reopened.

### 4.3 Three-Channel Export

| Channel | Content | Use |
|---|---|---|
| Business interview | hero + match + checkpoints + biz + agenda | Send to the business interviewer |
| HR interview | hero + match + checkpoints + hr + agenda | Send to the HRBP |
| All | Complete 7 sections | Archive / share |

**Export layout: 750px desktop first**

- The clone has a fixed width of 750px and the `.narrow` class is removed; portrait rules do not apply to the export
- Integer 2-3x scale; 750px layout outputs 1500px and above, with sharp text on Retina screens
- Portrait (≤600px) is only for mobile reading; export is unaffected by viewport
- PNG over ~12 MB is automatically downgraded to JPEG
- Segmented rendering at 1500px CSS height avoids blank images on long pages
- Export failures show a toast; busy-lock prevents double clicks

---

## 5. Input Protocol

### 5.1 Three Input Modes

| Mode | Input | Profile intake dialogs | Use case |
|---|---|---|---|
| Default | JD + resume | ≤3 (can be combined) | First time hiring for a role |
| Role library | Built-in role + resume | ≤1 | Repeat hiring for the same function |
| Resume only | Resume | ≤1 | No JD; fit is marked "lacks role anchoring" |

### 5.2 Profile Intake Dialog (Hard Constraints)

- Role direction (free text)
- Level and reporting relationship (free text)
- Company stage (options: early / growth / mature and stable)
- HR interview mode (options: four-part template / AI free-form)
- **Success factors** (mandatory, 2-3 items; no piling up of adjectives; must include observable behaviors + quantifiable outputs)

Conflict priority: user override > profile_notes > JD extraction > defaults

---

## 6. Compliance Hard Constraints

1. **No marital or childbearing questions**: do not ask about marriage, childbearing, or family situation; stability assessment is always reframed as work-arrangement questions ("Can your schedule cover X days of travel per month?")
2. **Do not apply Chinese wording to overseas roles**: English outputs are restructured per `en-localization.md` — Work Authorization / Compensation Expectations / Role Alignment / Motivation & Availability
3. **Education, pay statements, and employment verification** belong to the HR interview and background check; the business interview keeps only questions directly related to capability
4. Candidate private data (name, phone, email, ID number) **must not enter repository samples**; samples use fictional names and fictional companies

---

## 7. v1.1.0 Upgrade Summary (vs. v1.0.0)

| Dimension | v1.0.0 | v1.1.0 |
|---|---|---|
| Analysis entry | Fit + core strengths (reasoned backward from the conclusion) | Profile guide (laid out neutrally) → fit (emerges naturally) |
| Question sources | Three sources (success factors / forward-looking scenarios / risk verification) | Five types (F fact-finding must come first / S / C / R / M) |
| Management assessment | No dedicated method; questions derived directly from success factors | Three-step method (authority → experience → extrapolation; no people authority = immediate gap) |
| Wording | No hard constraints | Formal "you" in Chinese throughout; no leading / question-bank / interrogating stance |
| Fact anchoring | Optional explanation | Hard constraint: every S/C/R question must anchor to an F-type fact |
| Export | 750px desktop (intentional) | 750px desktop + integer 2-3x scale (sharp on Retina) |
| Conditional profile expansion | None (one-size-fits-all rendering) | Timeline expands only for complex paths / gaps |

---

## 8. Backlog (Non-Blocker, Future Versions)

- [ ] Redraw the flowchart (currently ASCII art in the README; Mermaid or SVG later)
- [ ] Expand the role library (currently 5 function archetypes + general; expand based on real collection)
- [ ] Interview transcript → retrospective report (a standalone tool outside the Skill system)
- [ ] Cross-language wording refinement (cultural adaptation hints for non-native-English HR users of English outputs)

---

## 9. File Structure

```
interviewer-kit/
├── SKILL.md                      # Skill entry, Step1-5 workflow
├── assets/template.html          # HTML template (7 sections + JS rendering engine)
├── data/                         # Role library (function archetypes + success factors)
├── references/
│   ├── job-profile-form.md       # Profile intake dialog definition
│   ├── analysis-framework.md     # Analysis methodology (profile guide / fit / checkpoints)
│   ├── question-design.md        # Question design methodology (five source types / three-step management probe / wording constraints / self-check)
│   ├── html-output.md            # HTML section structure / typography and palette / export spec
│   ├── en-localization.md        # English output wording / compliance constraints
│   └── host-adapters.md          # Host adapters (no hard-coded tool names)
├── examples/                     # Chinese and English samples (fictional data)
├── LICENSE                       # MIT
├── README.md                     # Repository home page (Chinese)
└── docs/
    ├── PRD.md                    # Chinese PRD
    └── PRD.en.md                 # English PRD
```
