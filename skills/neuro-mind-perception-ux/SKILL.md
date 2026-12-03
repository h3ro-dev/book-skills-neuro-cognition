---
name: neuro-mind-perception-ux
description: "Map and calibrate perceived Agency vs. Experience for AI agents, customer support bots, corporate brands, and crisis communications using Mind Perception Theory, Attention Schema legibility, and Umwelt native-environment evaluation. Use when designing AI product personas, preventing uncanny-valley distrust or corporate moral backlash, debugging why users over-blame or ignore an AI assistant, or auditing misaligned AI/user benchmarks."
---

# Agency vs. Experience Mind-Perception & Human-AI Trust Map

> **Core Premise:** Minds are not directly seen; they are *perceived* by observers along two independent dials — **Agency** (capacity to plan, act, and be held accountable) and **Experience** (capacity to feel pain, joy, or vulnerability). Mis-calibrating either dial in an AI agent, product UX, or brand statement triggers instant uncanny distrust or fierce moral backlash.

> **Operational Scope Note:** Non-clinical product UX, AI interaction design, evaluation methodology, and brand-trust protocol grounded in experimental social cognition and comparative ethology.

## When to Use

- Designing the persona, copy, error states, and human handoffs for an **AI agent, copilot, voice assistant, or customer support bot**.
- Users recoil in uncanny distrust when a bot pretends to "feel sorry" or "care deeply," OR users angrily blame an AI tool as a malicious actor when it makes a simple error.
- Preparing **crisis PR, outage postmortems, price-increase notices, or refund policies** where a faceless corporation risks moral-typecasting fury.
- Evaluating AI agents, software interfaces, or diverse user groups whose current benchmarks feel rigged or disconnected from their actual operating environment (**Umwelt mismatch**).
- Stakeholders confuse impressive LLM linguistic fluency with genuine sentience or inner feeling (**Easy vs. Hard Problem** literacy check).

**When NOT to Use:**
- Optimizing visual dashboard clutter or alert timing without persona/trust framing (use `neuro-attention-workspace-ux`).
- Fixing internal team fairness or compensation disputes (use `neuro-social-cohesion-fairness`).

## Problem Solved

Builders repeatedly sabotage AI adoption and brand trust through three mind-perception errors:
1. **The Uncanny Experience Trap:** Giving a machine fake emotional warmth (*"I'm genuinely heartbroken about your shipping delay!"*) pushes perceived **Experience** up without real feeling — triggering human creepiness, cynicism, and rage when the bot cannot actually solve the issue.
2. **Moral Typecasting Backlash:** Humans instinctively split moral scenes into a **Moral Agent** (high Agency -> gets blamed and punished) and a **Moral Patient** (high Experience -> gets protected and forgiven). Corporations are perceived as **High Agency, Zero Experience** — meaning customers punish corporate mistakes harshly unless a real accountable human steps forward and centers the customer's lived Experience.
3. **Anthropocentric Benchmark Failure (Umwelt Blindness):** Testing an AI agent, field operator, or specialized user with tests built for a completely different sensory/tool environment yields false failure verdicts (like testing a primate or octopus with human-centric cues).

## Grounding & Source Attribution

- **Daniel M. Wegner & Kurt Gray, *The Mind Club: Who Thinks, What Feels, and Why It Matters* (2016):**
  - *Two-Dimensional Mind Perception Matrix*: Large-scale factor analyses (Gray, Gray & Wegner, 2007) showing human observers map all entities along two largely orthogonal axes — **Agency** (self-control, planning, morality, memory) and **Experience** (hunger, fear, pain, pleasure, consciousness).
  - *Moral Typecasting*: High Agency invites moral responsibility/blame; high Experience invites moral rights/protection. Explains corporate distrust (high Agency, zero Experience), uncanny-valley robot discomfort (machines creeping onto the Experience axis), and why victims vs. perpetrators lock into asymmetric perceptions.
- **Michael S.A. Graziano, *Consciousness and the Social Brain* (2013):**
  - *Attention Schema Legibility*: Humans predict and trust other agents by modeling *what that agent is currently attending to*. Making an AI agent's current focus, constraints, and uncertainty explicitly visible ("Attention Legibility") builds calibrated trust far better than human-like chit-chat.
- **Frans de Waal, *Are We Smart Enough to Know How Smart Animals Are?* (2016):**
  - *Umwelt Principle (von Uexküll / de Waal)*: Every cognitive system operates inside its own sensory-action world (*Umwelt*). Valid capability evaluation requires testing the agent inside its native input/action environment rather than judging it on mismatched human rituals.
- **Susan Blackmore, *Consciousness: A Very Short Introduction* (2003):**
  - *Easy vs. Hard Problems Literacy*: Cleanly separating functional information processing, reporting, and task execution ("Easy" problems, which AI models execute well) from subjective phenomenal experience ("Hard" problem, which current AI outputs do not prove), preventing hype or deceptive anthropomorphism.

**Scientific Honesty Boundary:** Wegner & Gray's two-dimensional Mind Perception framework maps *how humans project and perceive* Agency and Experience — never proof of actual sentience in corporations, algorithms, or inanimate systems. Graziano's Attention Schema Theory is one active neuroscientific model of consciousness; its engineering takeaway (legible attention cues improve human-agent coordination) stands independently of metaphysical debates.

See [templates/mind-perception-matrix-worksheet.md](templates/mind-perception-matrix-worksheet.md) for the plotting grid and UX copy checklist.

## Diagnostic Intake Questions

1. **What exact entity is interacting with users or customers?** (Autonomous AI agent, chat/voice bot, SaaS workflow, corporate brand during a crisis, or evaluated workflow.)
2. **Where do users currently perceive it on Agency (1–10) and Experience (1–10)?** (And where *should* it sit to match reality?)
3. **What exact moments trigger user anger, creepiness, over-trust, or abandonment?** (Paste 2–3 real error messages, bot replies, or customer tickets if available.)
4. **How does the system currently show what it is attending to, what it can/cannot do, and when a real human takes over?**
5. **What is the system's native *Umwelt* (actual inputs, tools, context limits), and how are you currently testing or judging its performance?**

## Step-by-Step Operational Protocol

### Step 1: Plot Current vs. Target Coordinates on the Mind Club Matrix
Place the entity (and the user/customer) on the 2D Agency (X: 1–10) vs. Experience (Y: 1–10) grid:
- **AI Assistants & Automation Tools:** Target **Calibrated Agency (`6–8`) + Zero Fake Experience (`1–2`)**. Communicate clear capability, crisp boundaries, tool-use visibility, and fast human handoff; ban fake biological feelings (`"I feel so sad"`, `"I'm exhausted"`, `"I truly care"`).
- **Corporate Crisis / Outage / Pricing Comms:** Recognize that the brand is perceived as **High Agency (`9`), Zero Experience (`1`)** while affected customers feel **High Experience (`9`), Low Agency (`3`)** (classic Moral Typecasting). *Never* issue passive-voice robotic statements or ask sympathy for the company's internal hardship; pair a **named accountable human leader** with direct acknowledgment of the customer's concrete impact + immediate agency-restoring remedies.

### Step 2: Run the Uncanny-Experience & Moral-Backlash Copy Scrub
Audit all system prompts, bot templates, error messages, and PR drafts against four rules:
1. **Strip Simulated Feelings:** Replace `"I'm deeply sorry to hear how frustrating this must be for you!"` (high fake Experience) with `"I see your invoice double-charged $240 on May 3. I can reverse it now or connect you to billing specialist Maria in 60 seconds."` (useful Agency + respect for user Experience).
2. **Expose Capability & Escalation Seams:** State plainly what the agent *did*, *did not* inspect, and the exact 1-click path to a human owner (prevents hidden-Agency resentment).
3. **Avoid Moral Preaching From Machines:** An AI bot lecturing a user on tone or policy feels like an illegitimate high-Agency scold; state neutral operational limits instead.
4. **Enforce Easy-vs-Hard Honesty (Blackmore Guard):** Never claim or imply in marketing or UI that an LLM "understands like a human," "feels empathy," or "is conscious." Frame capabilities strictly in verifiable functional outputs.

### Step 3: Engineer Attention-Schema Legibility (Graziano Layer)
Humans collaborate smoothly with minds whose **focus of attention** they can track effortlessly. Upgrade the UX with three legibility cues:
- **Active Context Beacon:** Show concisely *what exact data/records* the AI or team is currently reading (`"Checking Order #4812 + FedEx scan log"`).
- **Confidence & Blind-Spot Indicator:** Flag explicitly what the agent *cannot see* (`"No access to phone-call notes; verify before approving refund"`).
- **Next-Action Intent Preview:** Before irreversible actions (sending email, charging cards, editing records), preview the exact target and payload so the human retains clear Agency.

### Step 4: Run the Umwelt Evaluation Audit (de Waal Check)
Before concluding an AI agent, product feature, or specialized role "isn't smart enough," inspect the test harness for anthropocentric mismatch:
1. **Native Inputs Check:** Did the eval supply structured signals matching the agent's real *Umwelt* (clean schemas, logs, tool feedback), or vague implicit social hints humans pick up visually?
2. **Native Action Affordances:** Does the agent have reversible sandbox tools to test and observe outcomes, or is it forced into single-shot guessing?
3. **Target Success Metric:** Are we measuring actual task completion inside the real operating environment rather than stylized human parlor trivia?

## Structured Output Template

````markdown
# Mind-Perception & Human-AI Trust Blueprint: <Product / Agent / Brand>

## 1. Mind Club Matrix Audit (Agency vs. Experience)
```mermaid
flowchart LR
    LOW_A["Low Agency (1-4)"] --> Q_PATIENT["High Experience: Moral Patients\n(Customers / Vulnerable Users)"]
    LOW_A --> Q_TOOL["Low Experience: Inert Tools\n(Static Utilities)"]
    HIGH_A["High Agency (6-10)"] --> Q_PEER["High Experience: Human Peers\n(Accountable + Feeling)"]
    HIGH_A --> Q_AI["Low Experience: Calibrated AI & Brands\n(High Utility, Zero Fake Feel)"]
```

| Entity | Current (Agency, Experience) | Target (Agency, Experience) | Mismatch Risk Caught |
| :--- | :---: | :---: | :--- |
| `<AI Agent / Brand>` | `(<A>, <E>)` | `(<A>, <E>)` | `<e.g., Uncanny fake sympathy / moral backlash>` |
| `<Customer / User>` | `(<A>, <E>)` | `(<A>, <E>)` | `<e.g., Feeling trapped with zero agency>` |

## 2. Copy & Interaction Scrub (Before -> After)
| Moment (Onboarding / Error / Crisis) | Old Phrase (Risky Signal) | New Calibrated Copy (Clear Agency, Zero Fake Feel) |
| :--- | :--- | :--- |
| `<e.g., Bot escalation>` | `"I'm so deeply sorry..."` | `"I couldn't verify tracking #X; routing to Sam with full log."` |

## 3. Attention-Schema Legibility Upgrades (Graziano)
- **What the Agent Sees (Visible Context):** `<Exact UI indicator>`
- **What the Agent Cannot See (Explicit Blind Spot):** `<Warning badge>`
- **Irreversible-Action Confirmation Preview:** `<Exact human-agency gate>`

## 4. Umwelt Benchmark & Eval Corrections (de Waal)
- **Mismatched Anthropocentric Test Removed:** `<Flawed eval>`
- **Native-Umwelt Eval Added:** `<Real-environment task & verification check>`
````

## SMB Problem-Solving Applications

- **E-Commerce AI Support Bot Driving 1-Star Reviews:** Bot opened every ticket with gushing simulated empathy (*"I totally understand your pain!"*) while looping users through 4 dead-end menus. Shifting to low-Experience / high-Agency transparency (*"Checking order #8821 -> carrier stalled 4 days -> choose instant reship or refund, or tap Human"*) cuts escalation rage and raises resolution CSAT.
- **SaaS Outage Postmortem Avoiding Moral-Typecasting Backlash:** Replacing an anonymous corporate legal statement (*"An unexpected service interruption occurred"*) with a named engineering lead's direct factual timeline, clear acknowledgment of customer disruption, and proactive SLA credit neutralizes corporate-villain framing.
- **Evaluating an Internal AI Coding or Ops Agent:** Instead of grading an agent on open-ended verbal trivia, applying de Waal's Umwelt audit shifts evals to real repository diffs, test exits, and schema-verified tool calls — revealing true reliability immediately.

## Quality Rubric & Anti-Patterns

**Pass Criteria:**
- [ ] Both the product/AI/brand AND the customer/user are explicitly plotted on Agency (1–10) and Experience (1–10).
- [ ] All simulated machine emotions and deceptive sentience claims are scrubbed from copy and prompts.
- [ ] Attention-Schema legibility cues (visible context, blind spots, pre-action preview) are specified concretely.
- [ ] Evaluation harness is audited for Umwelt alignment when assessing AI or specialist performance.

**Anti-Patterns to Reject:**
- **Performative Bot Empathy:** Scripting machines to profess personal grief, excitement, or love — reliably triggering uncanny skepticism under real stakes.
- **Corporate Victim Framing:** Asking angry customers to sympathize with a high-Agency company's internal difficulties during an outage or price hike.
- **Anthropocentric Evals:** Measuring an AI system or neurodiverse workflow using tests mismatched to its actual input/tool environment.
- **Consciousness Hype:** Conflating fluent LLM text generation with actual subjective Experience.
