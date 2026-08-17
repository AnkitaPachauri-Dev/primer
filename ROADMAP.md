# Roadmap

Each stage starts only when the previous one has proved its exit condition. The
exit conditions are the point of this document — the dates are guesses, the gates
are not.

**Current stage: 0**

---

## Stage 0 — Tutor real children. No code.

*4–6 weeks*

Five children aged 5–6, half an hour twice a week, free, with a parent present. Paper
and whiteboard only.

Deliverables:

- Session log for every session: exact wrong answers, hypothesis about the child's
  thinking, intervention used, whether it worked, and the moment attention broke
- First draft of the misconception catalogue
- First draft of the skill sequence, ordered as it actually plays out with real children

**Exit condition:** ten misconceptions that appeared across at least three different
children, each with an intervention that reliably worked.

---

## Stage 1 — Paper prototype

*1 week*

One story episode drawn on cards. You play the character and make the sounds.

**Exit condition:** a 5-year-old sits through a whole episode without wandering off.

---

## Stage 2 — The dumb app

*3–4 weeks*

One episode, one skill (adding within 10), one character, spoken instructions,
hardcoded activity order. No learner model. No accounts. No coins.

Builds: RN + Expo shell, landscape tablet layout, audio playback service, two activity
types (tap-to-choose, drag-to-count), hint ladder with hand-written hints, Lottie
character with a small reaction set.

**Exit condition:** five children complete a session alone, with no adult beside them.

---

## Stage 3 — The brain

*4–6 weeks*

The learner model, the misconception detectors, the picker. This is the product;
everything before was scaffolding.

Builds: skill graph, persistent learner state in SQLite, detectors from the Stage 0
catalogue, picker with explainable decisions, session replay harness for regression.

**Exit condition:** replayed against logged real sessions, the picker chooses what the
human tutor chose on a held-out set.

---

## Stage 4 — Content

*Ongoing, starts here — the slowest stage*

Twenty episodes covering the full sequence from counting to 20 through subtracting
across ten. Each with a value theme, hand-written script, audio, and art.

This stage is routinely underestimated. Budget more than feels reasonable.

**Exit condition:** four weeks of daily material a child will return to.

---

## Stage 5 — Parents and coins

*2–3 weeks*

Weekly parent note generated from learner state, values controls, session-length cap,
coin collection, cosmetic and story unlocks.

Deliberately last: none of it teaches anything.

**Exit condition:** a parent reads the note and tells you something true about their
own child that they did not already know.

---

## Stage 6 — Charge

Only once a parent has asked to keep using it.

Before this: pre/post assessment showing a measurable gain over four weeks. Without
that number there is nothing to sell and nothing to defend.

---

## Deliberately deferred

Kept here so they stay decisions rather than temptations.

| Item | Revisit at |
|---|---|
| Speech recognition, child reads aloud | After v1 has retention |
| Reading and writing instruction | After maths shows measurable gains |
| Ages 4 and 7 | After 5–6 works |
| Multi-child accounts | Stage 6 |
| Cross-device sync | Stage 6 |
| School / teacher product | Post-v1, needs efficacy evidence |
| Live model generation in the child experience | Not on the roadmap |
