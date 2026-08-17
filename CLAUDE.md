# CLAUDE.md

Context and working rules for this repository. Read `PRD.md` before writing code.
`ROADMAP.md` says what stage we are in — do not build ahead of the current stage.

---

## What we are building

A tablet learning app for 5–6 year olds. Maths (addition and subtraction within 20)
taught inside hand-written story episodes. The app tracks what each child understands
and chooses what to show next. Parents get a weekly plain-language note.

The users cannot read. Everything is spoken and shown.

---

## Hard rules

Break these and the build is wrong, no matter how good the code is.

1. **No live model output ever reaches a child.** All child-facing copy is
   hand-authored and lives in content files. If you find yourself adding an API call
   whose result is spoken or shown to the child, stop and ask.
2. **Hints are free and unlimited.** No mechanic may gate help behind currency, time,
   or performance.
3. **Coins never buy advantages.** Cosmetics and story unlocks only.
4. **No text is load-bearing.** If understanding a screen requires reading, it is
   broken. Audio + visual redundancy for every instruction.
5. **No child PII.** First name and age band only. No third-party analytics or ad SDKs
   in the child experience. No outbound links or web views.
6. **No shame mechanics.** No red crosses, no failure sounds, no streak loss, no
   visible timers, no leaderboards.
7. **The learner model is framework-free.** It must be pure TypeScript, importable and
   testable without React Native. Never let UI concerns leak into it.

---

## Stack

| Layer | Choice | Notes |
|---|---|---|
| Runtime | React Native + Expo (managed) | Cross-platform, tablet-first |
| Language | TypeScript, strict | No `any` in `domain/` |
| State | Redux Toolkit + RTK Query | Slices per feature |
| Navigation | Expo Router | |
| Animation | Lottie + Reanimated | Lottie for character, Reanimated for interaction |
| Gestures | react-native-gesture-handler | Drag-and-drop activities |
| Drawing | react-native-skia | Finger-writing digits |
| Audio | expo-av | Pre-rendered audio files, not runtime TTS |
| Local storage | expo-sqlite | Learner state is local-first |
| Testing | Jest + React Native Testing Library | |

**Orientation:** landscape primary.
**Performance target:** a low-end Android tablet, not a flagship. Budget accordingly.

---

## Architecture

```
src/
  domain/           # PURE TS — no React, no RN, no Expo imports
    skills/         # skill graph, prerequisites, sequence
    learner/        # learner model: state shape, update rules
    misconceptions/ # catalogue + detectors
    picker/         # next-activity selection
  content/          # episodes, scripts, value themes, audio manifests
  store/            # RTK slices, persistence middleware
  features/         # UI by feature: session, activity types, parent, rewards
  components/       # shared presentational components
  audio/            # playback service, queueing, ducking
  data/             # sqlite schema, migrations, repositories
```

**The dependency rule:** `domain/` imports nothing from the other folders. Everything
else may import `domain/`. This is what makes the core testable and portable.

### Domain conventions

- Learner-model updates are **pure functions**: `(state, event) => state`. No side
  effects, no dates read from the clock inside them — pass timestamps in.
- Every misconception detector is a pure predicate over a window of recent responses,
  with its own unit tests and named fixtures drawn from real logged sessions.
- The picker returns a decision object with a `reason` field. Every choice must be
  explainable — we compare it against human tutor decisions.

### Redux conventions

- One slice per feature domain; no god slice.
- Slices hold UI and session state. The learner model is the source of truth for
  knowledge state and is persisted through a dedicated repository, not through
  redux-persist.
- Async work through RTK Query or explicit thunks. No fetch calls inside components.
- Selectors are memoised and colocated with their slice.

### Content conventions

- Episodes are declarative data, not code. An episode file names its beats, its
  activities, its skill targets, its value theme, and its audio keys.
- Audio keys resolve through a manifest so scripts can change without touching
  components.
- Every activity declares which skill it exercises and which misconceptions it can
  detect. If it declares neither, it should not exist.

---

## Testing

- `domain/` requires unit tests. Aim for full branch coverage on picker and detectors.
- Session-level regression: replay logged real sessions through the picker and assert
  the decisions match the human tutor's choices on the held-out set.
- Component tests for interaction correctness (drag lands, hint fires, audio replays).
- Manual pass on a low-end Android tablet before any release is considered done.

---

## Working style for this repo

- Small commits, one concern each. Conventional commit prefixes.
- Do not add dependencies without asking — every package is a size and startup-time
  cost on a cheap tablet.
- Do not scaffold features from later roadmap stages. If the current stage does not
  need it, leave it out.
- When a requirement is ambiguous, ask rather than assume. Guessing wrong about a
  5-year-old's experience is expensive to unwind.
- Prefer boring, obvious code. This codebase will be read more than written.

---

## Vocabulary

- **Skill** — one teachable unit in the sequence (e.g. `bonds-to-10`).
- **Activity** — one interactive task instance the child performs.
- **Episode** — one story session containing several activities and one value theme.
- **Beat** — a narrative moment within an episode.
- **Misconception** — a specific, repeating, diagnosable wrong mental model.
- **Hint ladder** — nudge → scaffold → walkthrough.
- **Picker** — the component choosing the next activity.
- **Parent note** — the weekly plain-language summary.
