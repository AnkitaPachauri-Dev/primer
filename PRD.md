# Primer — Product Requirements Document

> **Codename:** Primer (placeholder — not the shipping name)
> **Status:** Draft v1
> **Owner:** —
> **Last updated:** 17 Aug 2026

---

## 1. What this is

A tablet app where a 5–6 year old does 10–15 minutes of maths a day, wrapped inside a
story. The app watches *how* the child answers, builds a private picture of what they
understand and what they are confused about, and chooses what to show next. A parent
gets a short weekly note in plain language.

Long-term ambition is the Primer from *The Diamond Age*: a tutor that grows with a
child over years and eventually teaches thinking, character and judgement. This
document covers only the first version — the foundation that makes the rest possible.

## 2. Who it is for

**Primary user: the child.** Age 5–6 at launch. Cannot read. Short attention span
(6–12 minutes). Imprecise touch. Learns through story, repetition and voice.

**Buyer and second user: the parent.** Wants proof their child is progressing, wants
to know what to do about it, and is nervous about screen time and about what an AI
might say to their child.

**Age range policy:** build and tune for 5–6. Do not design for 4 or 7 yet.
A 4-year-old and a 7-year-old need different products. Stretch outward only after 5–6
works.

## 3. Why this rather than the alternatives

Existing children's maths apps fall into two groups: gamified drill that adjusts
difficulty by score, and fixed-sequence curriculum. Very few diagnose *why* a child is
wrong and respond to the specific misconception. That gap is the product.

## 4. Principles

These override feature requests. When in doubt, re-read them.

1. **A good tutor never charges for help.** Hints are free, unlimited, always.
2. **Diagnose, don't just score.** A wrong answer is a question, not a verdict.
3. **Voice first, pictures second, text last.** The user cannot read.
4. **Character comes through story, never instruction.** Nobody lectures a 5-year-old
   about ethics. They absorb it from what the character does.
5. **The child is never blamed.** No red crosses, no losing streaks, no shame.
6. **Every child-facing word is written by a human.** No improvised model output to a
   child in v1. Ever.
7. **Ten good minutes beat thirty mediocre ones.** Session length is a constraint, not
   a metric to grow.

## 5. Scope — v1

### 5.1 Subject matter

Addition and subtraction within 20, taught in a proper sequence:

- Counting and cardinality to 20
- Adding within 10
- Number bonds to 10
- Subtracting within 10
- Adding across ten (e.g. 8 + 5)
- Subtracting across ten (e.g. 13 − 5)

Nothing else. No multiplication, no fractions, no time, no money.

### 5.2 The story wrapper

Each session is one episode in an ongoing story with a small cast. The maths problems
are things the characters need solved. Each episode also carries exactly one value —
sharing, honesty, persistence, kindness, patience, courage, fairness — expressed
through what a character *does*, never stated as a lesson.

Values are hand-authored, reviewed, and visible to the parent. The parent can see the
full list of values in the story library, and can turn individual themes off.

### 5.3 Interaction

Everything the child must understand is **spoken aloud**. Text on screen is decorative
or supplementary only, never load-bearing.

Answer methods:

- Tap to choose
- Drag objects into a container (counting, grouping)
- Draw a digit with a finger

Every screen has a replay-instruction button. Every screen has a free hint button.

### 5.4 The hint ladder

Three levels, all free, requested by the child or offered automatically after a stall:

1. **Nudge** — re-focus attention ("How many are in the blue box?")
2. **Scaffold** — restate the problem in an easier form, or make it concrete
3. **Walkthrough** — do it together, step by step, then re-ask a near-identical problem

After a walkthrough, the same skill must reappear later in the session or the next one.

### 5.5 Learner model

Persistent per-child state. **Not a chat log** — a structured record.

For each skill in the sequence:

- Mastery estimate and confidence
- Last practised, times practised
- Observed strategies (counted from one, counted on, recalled)
- Response latency trend
- Active misconceptions from the catalogue, with evidence count

Plus session-level signals: time-on-task before disengagement, hint usage, abandonment
points.

**Misconception catalogue.** A hand-built list of the specific, repeating errors young
children make — derived from Stage 0 tutoring observations and existing research on
children's systematic arithmetic errors. Each entry has: an identifier, how to detect
it from answer patterns, and the intervention that addresses it. This catalogue is the
most valuable asset in the product.

### 5.6 The picker

Chooses the next activity from: current skill state, the active episode's script, time
elapsed in session, and recent success rate.

Rules:

- Target roughly 80% success. Below that the child gives up; above it they are bored.
- Never repeat an identical failed problem immediately. Go simpler, then return.
- After two failures in a row on a skill, drop to a prerequisite.
- After four minutes without a success, insert a guaranteed win.
- End every session on a success.

### 5.7 Rewards

Coins earned for effort and completion — **never for correctness alone**. A child who
struggled through a hard session earns as many as one who breezed it.

Coins spend on: character outfits, unlocking new story worlds, and choosing what
happens next in the story. **Coins never buy help, skips, or advantages.**

No streaks. No leaderboards. No loss of coins. No timers visible to the child.

### 5.8 Parent experience

- **Weekly note** in plain English: one thing going well, one thing being worked on,
  what it means, one concrete offline activity to try.
- **Values controls:** see the list, toggle themes.
- **Session settings:** daily length cap, reminders.
- No dashboards, no graphs, no percentile charts in v1.

## 6. Explicitly out of scope for v1

Recorded here so they are decisions, not oversights.

- Speech recognition / the child talking to the app
- Reading and writing instruction
- Any live LLM generation shown to a child
- Teacher or school features, classroom dashboards
- Multiple children per account
- Offline-first sync across devices, web version
- Social features, sharing, chat
- Ads, third-party analytics SDKs in the child experience
- Streaks, leaderboards, competitive mechanics
- Localisation beyond one language

## 7. Non-negotiable constraints

**Safety and privacy**

- No child-facing free-text generation in v1.
- No collection of personal data about the child beyond a first name and age band.
- No third-party trackers or ad SDKs in the child experience.
- No outbound links, no browser, no way out of the app to the open internet.
- Learner data stored locally on device by default; any sync is parent-opt-in.
- Applicable regimes to design against: COPPA, GDPR-K, India's DPDP rules on children's
  data. Verifiable parental consent before any account creation.

**Accessibility and hardware**

- Must run acceptably on a low-end Android tablet. Test on cheap hardware early — the
  product leans on audio and animation, which is exactly what cheap tablets do badly.
- Landscape orientation primary.
- Touch targets sized for imprecise small fingers.
- Full audio must work through a poor tablet speaker in a noisy room. Subtitle-free
  comprehension is the bar; visual redundancy for every audio instruction.

## 8. Success criteria

**Stage 2 (dumb app):** five children complete a session alone, without an adult
sitting beside them.

**Stage 3 (brain):** the picker chooses the next problem the way the human tutor would,
on a held-out set of logged real sessions.

**v1 launch readiness:**

- Median session completion above 80%
- Children return on their own for 4+ days in a first week
- Measurable gain on addition/subtraction within 20 after four weeks, against a simple
  pre/post assessment
- A parent, unprompted, tells you something true about their own child that they
  learned from the weekly note

## 9. Open questions

- Recorded human voice acting vs. synthesised speech — quality against cost and the
  ability to iterate on script changes
- Art production: licensed style pack vs. commissioned character set
- Pricing model and whether a free tier is required to compete
- Whether the pre/post assessment can be made child-friendly enough to run in-app
- How many episodes constitute "enough" content before first paid users
