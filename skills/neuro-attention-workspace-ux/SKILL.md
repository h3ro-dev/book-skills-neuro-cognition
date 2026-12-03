---
name: neuro-attention-workspace-ux
description: "Audit SaaS interfaces, executive dashboards, safety checklists, alert pipelines, and AI agent human-in-the-loop (HITL) approval flows against biological conscious bandwidth limits: ~300ms Global Workspace ignition, Attentional Blink dead zones, Change Blindness, ~80ms temporal action-feedback binding, and Stakeholder Attention Schemas. Use when users miss critical warnings, rubber-stamp AI approvals, ignore dashboards, or feel interfaces are laggy or cluttered."
---

# Global Workspace Attention-Ignition & Stakeholder Focus Auditor

> **Core Premise:** Conscious awareness is a **single-lane serial broadcast deck**, not a multi-core processor. When a dashboard fires five competing alerts, silently mutates state off-axis, or asks a human to approve two complex AI actions back-to-back, the second signal literally bounces off a closed cortical gate and vanishes unseen.

> **Operational Scope Note:** Non-clinical UX architecture, observability/alerting design, and human-in-the-loop (HITL) interaction protocol grounded in experimental consciousness and attention science.

## When to Use

- Users, operators, or clinicians **miss obvious warning banners, error states, or status changes** right on their screen (**Change Blindness** & **Attentional Blink**).
- Designing **Human-in-the-Loop (HITL) approval modals** for AI agents (payments, deletes, external emails, code deploys) so reviewers actually inspect the payload instead of reflexively clicking `"Approve"`.
- Auditing executive dashboards, telemetry consoles, or onboarding tours where teams assume *"it's on the screen, so they saw it"* while users stay blind to key numbers.
- Interactive controls feel oddly disconnected, sluggish, or cause accidental double-clicks (**temporal binding & agency latency** check).
- Mapping where busy executives, buyers, or support reps *actually* point their attention vs. where product specs fantasize they look (**Stakeholder Attention Schema Map**).

**When NOT to Use:**
- Designing AI bot persona copy, empathy tone, or corporate crisis framing (use `neuro-mind-perception-ux`).
- Restructuring live meeting duration or slide-deck storytelling (use `neuro-cognitive-load-meetings`).

## Problem Solved

Product and engineering teams repeatedly build interfaces for a mythical "Grand Illusion" human who perceives every pixel continuously in parallel. Experimental neuroscience reveals four hard hardware limits:
1. **The Serial Conscious Bottleneck (~300ms Ignition, Dehaene):** Unconscious sensory circuits run in parallel, but reaching conscious reportable awareness requires global workspace broadcast (~270–350ms P3b signature) — a strictly **single-lane serial gate**.
2. **The Attentional Blink (`~180–500 ms` Refractory Blind Spot):** While conscious workspace finishes processing Target 1 (e.g., reading a confirmation toast or modal), a rapid follow-up Target 2 flashes straight into early visual cortex and gets dropped before awareness!
3. **Change Blindness (Blackmore / Simons & Rensink):** Even massive screen mutations go completely unnoticed across blinks, scroll jumps, or tab switches unless explicitly anchored with a visual diff cue.
4. **Action-Feedback Temporal Binding (Eagleman):** Human brains expect tight causal latency (~80–150 ms) between pressing a control and seeing acknowledgement; inconsistent or long silent lag breaks felt Agency and triggers duplicate clicks or user mistrust.

## Grounding & Source Attribution

- **Stanislas Dehaene, *Consciousness and the Brain: Deciphering How the Brain Codes Our Thoughts* (2014):**
  - *Global Neuronal Workspace Theory (GNWT)*: Contrast between fast parallel non-conscious processing and all-or-none nonlinear conscious ignition (~300ms fronto-parietal broadcast).
  - *Attentional Blink & Psychological Refractory Period*: Empirically verified serial bottleneck causing missed secondary cues when two targets arrive too closely or compete for central access.
- **Michael S.A. Graziano, *Consciousness and the Social Brain* (2013):**
  - *Attention Schema Theory*: The brain builds a simplified, predictive control model of both its own attention and other people's attention — operationalized here as **Stakeholder Attention Schema Mapping** (explicitly modeling where real users allocate focus under time pressure).
- **Susan Blackmore, *Consciousness: A Very Short Introduction* (2003):**
  - *Grand Illusion & Change Blindness*: Dismantling the naive designer assumption that users hold a rich pixel-complete visual picture of a UI in mind across transitions.
- **David Eagleman, *Incognito: The Secret Lives of the Brain* (2011):**
  - *Temporal Binding & Motor-Sensory Recalibration (~80 ms anchor)*: Why immediate (<100 ms) visual/tactile acknowledgement preserves felt user agency, whereas variable lag distorts perceived cause-and-effect.

**Scientific Honesty Boundary:** Global Neuronal Workspace Theory (Dehaene) and Attention Schema Theory (Graziano) are leading empirical models actively tested alongside competing frameworks such as Integrated Information Theory (IIT) and Recurrent Processing Theory (e.g., whether late fronto-parietal P3b tracks subjective qualia itself vs. cognitive access/reporting). Regardless of that theoretical debate, the **behavioral and ergonomic facts** — serial central bottleneck, Attentional Blink, Change Blindness, and sub-100ms interactive agency feedback — are rock-solid replicated findings directly governing safe UX and HITL design.

## Diagnostic Intake Questions

1. **What exact interface, alert system, dashboard, checklist, or AI HITL approval screen are we auditing?**
2. **What is the single highest-stakes signal or action the user MUST NOT miss or rubber-stamp?**
3. **What competing pings, toasts, badges, charts, or back-to-back modals fire in the same 5-second window?**
4. **When state changes (price update, AI edit, filter shift, background job), how is the exact diff made visually unmistakable?**
5. **What is the actual end-to-end UI feedback latency after the user clicks a primary control?**

## Step-by-Step Operational Protocol

### Step 1: Map the Real Stakeholder Attention Schema (Graziano Audit)
Before changing pixels, trace the user's actual real-world mental load and gaze path:
- **What task is occupying their single serial lane RIGHT NOW?** (e.g., answering an impatient customer on phone, triaging 20 Slack messages, approving 8 AI PRs.)
- **Where does their eye naturally land first, second, and never?**
- **False Spec Assumption Flag:** Highlight every crucial piece of information currently parked in a peripheral sidebar, faint grey subtitle, or collapsed accordion that assumes unlimited parallel scanning.

### Step 2: Run the 300ms Ignition & Attentional-Blink Bottleneck Check (Dehaene Audit)
Inspect every high-stakes moment (destructive delete, money out, security escalation, clinical/ops alert) against three hard rules:
1. **One Critical Target Per Attention Window:** Never fire a status toast, onboarding tooltip, AND critical warning simultaneously. Suppress low-priority noise whenever a P0/P1 confirmation enters the workspace.
2. **Defeat HITL Rubber-Stamping (Refractory Separation):** When humans review sequential AI agent actions, rapid identical `"Approve"` modals cause workspace habituation and blind clicking. Break the blink loop for high-risk actions by:
   - Showing **only the exact 1–3 changed high-risk fields** (recipient, dollar amount, target host) in high contrast — zero wall-of-JSON dumping.
   - Requiring an explicit **distinct action verb** (`"Charge $4,200 to Acme"` instead of generic `"OK"`).
   - Batching low-risk reversible confirmations separately from irreversible gates so alert fatigue never numbs true danger.

### Step 3: Execute the Change-Blindness Diff Audit (Blackmore Check)
Walk through every screen transition, modal close, AI auto-edit, or live table refresh:
- **Where can state change silently across a blink or scroll?** (e.g., an AI agent silently editing line 42, a checkout shipping fee changing after zip entry, a filter resetting.)
- **Mandatory Diff Beacon:** Every meaningful state mutation MUST render a brief localized visual highlight (`Before -> After` delta badge or 1.5s highlight pulse anchored right at the user's focal point) so Change Blindness cannot hide critical shifts.

### Step 4: Calibrate Temporal Binding & Felt Agency Latency (Eagleman Check)
Audit perceived responsiveness across key user actions:
- **Immediate Acknowledgement (`<= 100 ms`):** Every button press, save, or agent dispatch must show crisp immediate state transition (pressed detent + pending status beacon) inside the natural temporal binding window so the user's brain registers clean cause-and-effect agency.
- **Honest Progress for Slow Work (`> 400 ms`):** Never freeze the UI silently; show live structured step telemetry (`"Reading 3 invoices -> Checking tax rule"`).
- **Idempotency Shield:** Disable or debounce duplicate taps during network flight so frustrated re-clicks never double-charge or spawn duplicate jobs.

## Structured Output Template

````markdown
# Attention-Workspace & HITL UX Audit: <Product / Dashboard / Agent Flow>

## 1. Stakeholder Attention Schema Map (Graziano)
- **User's Real Active Task & Noise Environment:** `<What actually fills their serial lane>`
- **Assumed vs. Actual Gaze Path:** `<Spec fantasy vs. reality>`
- **Single Must-Ignite Signal:** `<The #1 cue that must cross conscious threshold>`

## 2. Serial Bottleneck, Blink & Change-Blindness Findings
| Screen / Moment | Cognitive Failure Mode Caught | Impact on User / Business | Concrete Structural Fix |
| :--- | :--- | :--- | :--- |
| `<e.g., AI Bulk Approval>` | `Attentional Blink / Rubber-Stamp` | `<Missed wrong recipient>` | `<Diff-only highlight + verb button + separate low/high risk>` |
| `<e.g., Live Cart Total>` | `Change Blindness` | `<Surprise fee drop-off>` | `<Inline Before->After highlight pulse at focal point>` |
| `<e.g., Save Button>` | `>800ms Silent Lag (Broken Agency)` | `<Double submissions>` | `<Instant <80ms optimistic state + idempotent lock>` |

## 3. Clean HITL / Alert Tier Architecture
- **Tier 0 (Auto-Suppress During Critical Focus):** `<Low-value toasts muted>`
- **Tier 1 (Silent Reversible Log):** `<Undoable actions requiring zero modal interruption>`
- **Tier 2 (High-Contrast Serial Ignition Gate):** `<Exact irreversible triggers, max 3 fields shown>`
````

## SMB Problem-Solving Applications

- **Eliminating Costly AI Agent Approval Mistakes:** An ops team rubber-stamped an AI billing agent's erroneous `$14,000` credit because 20 identical gray `"Confirm?"` modals trained automatic clicking. Splitting reversible Tier-1 logs from high-contrast diff-only Tier-2 gates (`"Issue $14,000 Credit to Client X"`) drops review errors to zero while cutting total review time 60%.
- **Rescuing an Ignored Executive Operations Dashboard:** A 28-widget KPI screen suffered total Change Blindness (red anomalies hid in widget #19). Rebuilding around a 3-metric focal ignition strip with explicit week-over-week delta badges gets leaders acting within 30 seconds of opening the page.
- **Stopping Double-Booked Field Dispatch Tickets:** A `1.4s` silent lag on mobile form submit broke temporal agency binding, causing technicians to tap `"Dispatch"` twice. Adding `<80 ms` instant state confirmation + button lock eliminates duplicate truck rolls immediately.

## Quality Rubric & Anti-Patterns

**Pass Criteria:**
- [ ] Explicitly models the user's real competing mental load (**Attention Schema**) before tweaking visual styling.
- [ ] Eliminates concurrent alert collisions and protects high-stakes signals from **Attentional Blink** and rubber-stamp habituation.
- [ ] Closes **Change Blindness** blind spots with explicit localized `Before -> After` visual diffs.
- [ ] Enforces `<100 ms` immediate tactile/visual acknowledgement + idempotency for user Agency calibration.

**Anti-Patterns to Reject:**
- **"It Was On the Screen!" Defense:** Blaming users for missing tiny gray disclaimers or peripheral badges during a crowded workflow.
- **Alert-Everything Safety Theater:** Putting a red modal on every minor action until users click through real warnings on autopilot.
- **Silent Background Magic:** Having AI agents mutate critical fields without explicit focal diff indicators.
