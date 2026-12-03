---
name: neuro-confabulation-audit
description: "Detect and scrub Left-Hemisphere Interpreter confabulations, post-hoc rationalizations, Introspection Illusions, and Choice Blindness from executive memos, customer win/loss calls, user research surveys, and engineering postmortems, then lock in execution with behavioral logs, story-editing, and Ulysses Contracts. Use when explanations sound suspiciously tidy, when survey claims clash with usage data, or when smart teams break their own resolutions."
---

# Left-Hemisphere Confabulation & Post-Hoc Rationalization Audit

> **Core Premise:** Human speech centers do not have direct read-access to why we acted; they act as a rapid press secretary that invents seamless, 100%-sincere explanations *after* subconscious networks already made the move. Treat confident first-person "because" stories as unverified hypotheses until checked against revealed behavior.

> **Operational Scope Note:** Non-clinical decision-hygiene, customer-discovery, and operational-accountability protocol derived from cognitive and split-brain neuroscience.

## When to Use

- Auditing **executive strategy memos, sales win/loss interviews, churn surveys, exit interviews, or incident postmortems** where explanations sound eerily neat yet feel disconnected from raw logs.
- Designing **customer discovery or UX interviews** so buyers do not fabricate polite, fictional preferences on the spot (**Choice Blindness** guard).
- Leaders or teams repeatedly endorse a plan in Monday meetings ("we all agree!") and then revert to old impulses by Wednesday (**Team of Rivals** internal conflict -> needs a **Ulysses Contract**).
- Trying to change entrenched self-defeating team or customer stories through **behavior-first story-editing** rather than lecturing.

**When NOT to Use:**
- Checking acute physiological crisis threat vs. objective risk (use `neuro-threat-circuit-breaker`).
- Unblocking physical visual-feedback paralysis in operations (use `neuro-feedback-loop-diagnostics`).

## Problem Solved

Businesses waste enormous capital trusting verbal self-reports:
1. **The Interpreter Trap (Gazzaniga):** Classic split-brain experiments prove the speaking Left Hemisphere confidently invents plausible causes (*"you need a shovel to clean out the chicken shed"*) with near-100% felt certainty and 0% access to the real cue. Intact brains do the exact same thing whenever actions arise from habit, emotion, or implicit bias.
2. **The Introspection Illusion (Wilson):** The **Adaptive Unconscious** runs fast pattern matching outside awareness; asking customers or staff *"Why did you choose X?"* forces them to infer a plausible cultural story rather than read an internal log.
3. **Choice Blindness (Hood / Johansson):** People routinely defend a choice they did not even make when handed a swapped option — proving stated rationales are often built backward from the outcome.
4. **Willpower Amnesia (Eagleman):** Because the brain operates as a **Team of Rivals** (short-term craving/avoidance circuits competing against long-term planning circuits), calm Monday resolutions collapse under Friday pressure unless bound in advance by external **Ulysses Contracts**.

## Grounding & Source Attribution

- **Michael S. Gazzaniga, *Who's in Charge? Free Will and the Science of the Brain* (2011) & *Tales from Both Sides of the Brain: A Life in Neuroscience* (2015):**
  - *Left-Hemisphere Interpreter Module*: Modular brain architecture and callosotomy evidence (e.g., chicken-claw/snow-scene shovel & `"WALK"` trials) showing high-confidence post-hoc verbal fabrication.
  - *Emergent Social Responsibility*: Accountability operates in real-time interaction and shared social rules between people, not in mythical isolated-neuron willpower.
- **Timothy D. Wilson, *Strangers to Ourselves: Discovering the Adaptive Unconscious* (2002):**
  - *Adaptive Unconscious vs. Introspection Limits*: Why looking inward often degrades decision accuracy (e.g., jam/poster over-rationalization studies) while observing one's own external behavior yields truer self-knowledge.
  - *Story-Editing & "Do Good, Be Good"*: Durable mindset shifts follow concrete behavioral action first (creating real evidence the narrative self must update around).
- **David Eagleman, *Incognito: The Secret Lives of the Brain* (2011):**
  - *Iceberg Processing & Team of Rivals*: Competing subconscious neural coalitions driving conflict between long-term goals and short-term impulses.
  - *Ulysses Contracts*: Pre-committing environmental constraints, automated defaults, or friction barriers while the long-term coalition is in charge.
- **Bruce M. Hood, *The Self Illusion: How the Social Brain Creates Identity* (2011):**
  - *Choice Blindness & Audience-Shaped Self*: How social context and interviewer cues silently rewrite stated preferences and post-hoc justifications.

**Scientific Honesty Boundary:** Split-brain Interpreter confabulation, Adaptive Unconscious processing, and Choice Blindness are extensively replicated cognitive findings. This does not mean introspection is *always* wrong — people accurately report raw present sensory states (`"I feel overwhelmed"`) and verifiable external facts (`"I clicked cancel on step 3"`); unreliability spikes specifically when explaining *causal motives* behind past or hypothetical choices.

See [references/confabulation-red-flags-checklist.md](references/confabulation-red-flags-checklist.md) for the exact memo and interview scrubbing guide.

## Diagnostic Intake Questions

1. **What exact claim, memo, interview transcript, or failed resolution are we auditing?**
2. **What timestamped behavioral logs, usage metrics, or financial actions exist alongside the verbal explanation?**
3. **Were the verbal reasons collected *before* the outcome (pre-registered) or *after* the choice/failure occurred (post-hoc)?**
4. **Which competing short-term impulse ("rival coalition") keeps hijacking the long-term plan under stress or fatigue?**

## Step-by-Step Operational Protocol

### Step 1: Split Every Claim Into Observable Action vs. Interpreter Story
Go line by line through the memo, win/loss summary, or postmortem and separate two strictly distinct columns:
- **Column A — Verified Behavioral Record:** Timestamps, clicks, invoices, calendar blocks, git commits, verbatim pre-decision predictions (`"Prospect visited pricing page 4x, stalled at SSO security doc, went silent 11 days"`).
- **Column B — Post-Hoc Interpreter Narrative:** Any retrospective `"because..."`, `"we felt..."`, `"customers prefer..."`, or `"I always knew..."` statement lacking pre-decision evidence (`"They chose Competitor B because our brand felt less enterprise"`).
Tag every Column B claim **`[INTERPRETER HYPOTHESIS — UNVERIFIED]`** until tested against independent behavioral data.

### Step 2: Run the 4-Point Confabulation & Choice-Blindness Scrub
Inspect the document or interview script for four telltale signatures:
1. **Suspiciously Tidy Coherence:** Real decisions involve messy friction; an instant, frictionless story with 99% confidence and zero surprise is a classic Interpreter press release.
2. **Hypothetical Future Promises:** *"Would you pay $99/mo for feature X?"* triggers audience-pleasing self-presentation (Hood). Replace with revealed-behavior tests (pre-order deposit, live workflow task, real calendar booking).
3. **Post-Hoc Motivation Polling:** Asking *"Why did you churn?"* in an open survey invites polite socially acceptable excuses (`"budget cuts"`). Replace with **behavioral timeline reconstruction** (`"Walk me through the last time you tried to use the product before canceling — what happened on screen?"`).
4. **Over-Analyzing Gut Choices (Wilson Jam-Study Trap):** Forcing stakeholders to invent long verbal lists of reasons for simple preference calls often skews them toward easily verbalized trivia over real satisfaction. Pair structured objective criteria with behavioral pilot tests.

### Step 3: Apply Wilson's "Do Good, Be Good" Story-Editing Reset
When trying to shift a stuck team habit or customer perception, stop arguing against their current narrative head-on:
1. Design one **tiny, concrete, observable action** that proves the new capability within 48 hours (e.g., shipping one clean automated handoff, running one transparent customer fix).
2. Capture the external behavioral evidence visibly so the team's own Interpreter naturally updates its story around real proof (*action -> evidence -> new identity*).

### Step 4: Bind the "Team of Rivals" With a Ulysses Contract (Eagleman Protocol)
Whenever a founder or team agrees on a rule while calm (Coalition A: Long-Term Strategy) and breaks it under crunch/temptation (Coalition B: Short-Term Relief), stop relying on willpower and engineer a physical/software **Ulysses Contract**:
- **Friction / Lock-Out on Bad Path:** Automated PR check blocking direct main pushes, calendar lock blocking afternoon meetings, spend limit requiring dual sign-off, removing distractions physically from reach.
- **Default / Auto-Fire on Good Path:** Pre-scheduled review slots, automated CRM handoff gates, pre-committed decision criteria written *before* results arrive (**Pre-Registration** defeats post-hoc Interpreter rewriting!).

## Structured Output Template

````markdown
# Confabulation Audit & Ulysses Execution Plan: <Memo / Research / Resolution>

## 1. Observable Behavior vs. Interpreter Narrative Split
| Item | Column A: Verified Behavioral Record | Column B: Post-Hoc Interpreter Claim | Verification Status |
| :--- | :--- | :--- | :---: |
| 1 | `<Timestamped action / metric>` | `<Tidy retrospective "because">` | `VERIFIED / CONFABULATION RISK` |

## 2. Interview / Survey / Memo Rewrites (Choice-Blindness Guard)
| Flawed Introspection Prompt | Revealed-Behavior Replacement | What Reality It Proves |
| :--- | :--- | :--- |
| `"Why did you choose X?"` | `"Show me the last 3 times you ran this task..."` | `<Actual friction vs. polite excuse>` |

## 3. Behavior-First Story-Edit (Wilson Protocol)
- **Stuck Narrative:** `<Current self-limiting team or customer story>`
- **48-Hour Concrete Action Generating Counter-Evidence:** `<Exact observable win>`

## 4. Team-of-Rivals Ulysses Contract (Eagleman Protocol)
- **Calm Long-Term Coalition Goal:** `<Target standard>`
- **Competing Short-Term Impulse (When It Strikes):** `<Trigger + temptation>`
- **Hard Pre-Commitment / Environmental Lock:** `<Automated rule, pre-registered criterion, or friction barrier>`
````

## SMB Problem-Solving Applications

- **SaaS Churn Interviews Lying About "Price":** Customers routinely tell exit surveys `"too expensive"` (polite Interpreter script). Switching to behavioral timeline reconstruction reveals 70% never completed initial data import within Day 3 — redirecting engineering from discounting to onboarding repair.
- **Founder Breaking "No Custom One-Off Deals" Pledge:** Under end-of-quarter cash pressure, the short-term rival coalition overrides strategy. Installing a **Ulysses Contract** (mandatory $5k scoping deposit + Delivery Lead veto sign-off required in CRM before quoting custom work) protects margin automatically.
- **Postmortem Saving Face After Outage:** Separating timestamped incident logs (Column A) from confident hindsight explanations (Column B) prevents the team from fixing an invented root cause while leaving the real race condition live.

## Quality Rubric & Anti-Patterns

**Pass Criteria:**
- [ ] Every audited narrative is split cleanly into verified behavioral logs vs. unverified post-hoc Interpreter hypotheses.
- [ ] Self-report `"Why?"` or hypothetical survey questions are replaced with revealed-behavior reconstruction or real-action tests.
- [ ] Recurring willpower failures are solved with concrete environmental **Ulysses Contracts** (not motivational reminders).
- [ ] Pre-decision criteria are recorded *before* outcomes arrive so post-hoc storytelling cannot move the goalposts.

**Anti-Patterns to Reject:**
- **Weaponized Cynicism:** Accusing teammates of lying maliciously — Gazzaniga's Interpreter is *sincere* and unconscious; treat it as universal human wiring that *you* share too.
- **Dismissing Direct Experience:** Ignoring raw factual reports (`"this page took 12 seconds to load"`, `"I feel exhausted"`) — skepticism targets *post-hoc causal motives*, not lived observations.
- **Willpower Sermons:** Asking a Team-of-Rivals brain to simply "try harder next week" with zero environmental pre-commitment.
