# The system

ED Copilot is a system, not a prompt. A prompt writes a note. A system remembers what was decided, what it rested on, and what came back.

## The claim

Emergency medicine writes the note after it decides. The note is a story told once the verdict is in, and the chart quietly mixes what the doctor saw with what the note assumed. So a result gets read, never scored, and an emergency physician goes a whole career with almost no feedback.

ED Copilot turns that around:
- **Every order, every disposition, and every dangerous diagnosis set aside is written down as a call before the result exists.**
- **What the doctor saw is kept apart from what the model guessed.**
- **When the result lands, it scores the call.**

Weather forecasting made this jump decades ago, and so did collision avoidance in aviation and every risk desk. They wrote the prediction down before the outcome and alarmed on where things were heading, not on where they were. ED results come back within the hour, dozens of times a shift. File the call first and every result is a score.

## Why a system and not a better prompt

The doctor's prompt already says every test must change management tonight. It already says to flag predicted findings and name the one a decision leans on. Those rules were broken roughly 715 and 457 times across 1,799 real corrections (see [EVIDENCE.md](EVIDENCE.md)). The words are there. What is missing is anything outside the call that holds the model to them.

One call can't:
- know which chart lines were its own guesses an hour ago (23% of real chart pastes carry lines the model wrote earlier that shift)
- hold a condition the doctor set ("if the CT is normal, home") while eleven other patients go by
- check its own quotes against what the doctor actually said
- ask before it writes
- remember what the doctor decided last month
- learn what happened to the patient

Everything in this system exists to supply one of those. If a part doesn't, it isn't built.

## The five parts

### 1. The record knows what you saw

One file per shift, on the doctor's own machine. Every event is appended and never edited: what the doctor said, what a model wrote (with model and prompt version), what was read out of it, the disposition, and any return visit.

Each patient's picture is rebuilt from that file as a list of facts, and every fact carries **how it is known**:

| Status | Meaning |
|---|---|
| seen | the doctor said it, or measured it |
| chart | triage, nursing, a consultant, an old chart |
| guessed | the note predicted it; nobody recorded it |
| planned | ordered or intended |
| done | the doctor said it was done |

Every fact also records who said it and which other facts stand on it. Correct one fact ("she does not look dehydrated") and everything that stood on it reopens: the fluid bolus, the kidney explanation. Planned is never confused with done.

### 2. No receipt, no rule-out

A dangerous diagnosis can only be set aside on a finding somebody actually recorded, and only on a finding that can exclude it.

- Code checks that the finding the note leans on appears in the doctor's own words.
- A small model that **never sees the story** gets the bare pair, "can a normal neuro exam alone exclude a 7 mm subdural, five days postpartum?", and answers yes or no, with what would.
- If a discharge or a withheld time-critical treatment rests on a guess, the doctor gets one question before the note, three lines at most:

> Home rests on: no free fluid. The scan report you pasted doesn't mention free fluid. Seen? **yes / no / look now**

Prediction is not banned. The note still predicts and flags, the way the doctor's prompt says. The only change is that a guess can't close a dangerous diagnosis without the doctor's yes.

### 3. Call it before the result

Every order gets its question, what we expect, and what each answer does:

> Lactate: expect under 2. Above 3, think gut ischemia: CT angiogram.
> CBC: changes nothing tonight on any value.

Every disposition carries the doctor's own conditions, in the doctor's own words: "If CT PE normal, home."

When a result is pasted, code matches it to the patient and the call. A small model sees **only the filed branches and the new lines**, never the note and never the story, and answers in seconds:

> Lactate 3.4. At 14:02 we said above 3 means CT angiogram.

or

> This isn't one of the answers you planned for. You ordered the CT to explain the white count, and it didn't. That question is still open.

A reread can smooth a surprise into the story. A call already written down cannot be smoothed.

### 4. Still owed at the door

At discharge, code lists anything set aside on a finding nobody recorded, and any condition the doctor set that isn't met yet ("you said heart rate under 100 before home; last was 101"). It never blocks. It says it once.

At handover, every open patient prints as what we're waiting on, what each answer does, and who owns it. That's the doctor's own handover format, built from the record instead of from memory.

### 5. Settled after the shift

- **Bets are settled.** Each disposition was a bet with a horizon. Outcomes the doctor already looks up by hand (29 times in one chat) close them. For the first time an emergency physician gets a batting average: which kind of call comes back.
- **Pushbacks become precedent.** When the doctor pushes back ("why blood work? like what lecrolyte abnormalities do you expect?"), the exchange is filed. On the next similar patient the five nearest precedents are retrieved, in both directions: the times the doctor refused and the times the doctor insisted. They are retrieved as cases, never compiled into rules.
- **Nothing ships unless it passes the doctor's own record.** A change goes live only if, on the doctor's past pushbacks, it needed the doctor less, and on answers the doctor accepted, it changed almost nothing.

## Parallel, where it's real

Eight personas reading one case in parallel were built and measured, and they tied one call at four to five times the compute. The parallelism an emergency department really has is **patients times time**:
- about 18 patients a shift
- a different patient every three minutes
- a patient's first to last exchange about 90 minutes apart
- 4 in 10 patients returning after other patients came between

So the system forks across patients and across what comes back:
- **During the wait**, each branch that would change the disposition is worked out in parallel. Each branch is a different world, not a different hat. When the result lands, code picks the branch that happened.
- **Each dangerous diagnosis on the open list** gets its own small worker (receipt, precedent, call). They join in a table, by code, with no prose merge.
- **The heavy read** fires only where the world has just shown the first read wrong: "not one of your answers."

## Models

| Job | Model | Measured |
|---|---|---|
| The note: the doctor's prompt, unchanged | Opus 5.5, medium effort | 50.9 s median, first text 29.6 s |
| Reading what each decision leans on (predicts nothing) | GPT-6 through Codex, low effort | about 4.7 s |
| Fast reads, routing a paste, scoring a result | Haiku 5.5 | not yet timed |
| Short string matching ("does this line answer this call?") | a fast classifier, short strings only | 0.1 to 0.3 s |
| Grading replays, settling bets, building precedents | GPT-6 sol / astra, offline | overnight |

Per patient: the same one or two big calls as today, plus two to five small ones.

## Privacy

- **On the doctor's disk:** the raw record, the doctor's words, facts, precedents and replays, in a private folder outside any repository.
- **To a model provider:** one patient's facts per call, never the shift. Only providers the doctor already uses for patient work.
- **Nothing else:** short strings only to any other service, or off.

For a hospital, only the runner changes, to whatever endpoint its privacy office signs.

## A second doctor is a folder

```
profiles/<doctor>/method.md    their note prompt, verbatim and hashed
profiles/<doctor>/style.md     headings, voice, sign-off
profiles/<site>/site.md        what this department has at night, and who to call
profiles/<doctor>/precedents   the calls they made, in their words
records/<doctor>/shifts/       their shift files
```

On day one the second doctor has no history, and the record works anyway because it needs none. A department is a shared site file, outcomes pooled across doctors, and the calls two doctors made the same way independently.

## What this does not fix

- **About half of the misses on published cases were never set aside at all.** On one call of the prompt, 7 of 15 misses never appeared in the dismissed list. Nothing here touches those yet.
- **The results-time gain has never been measured.** Every benchmark so far gave the model the whole record at once.
- **A naive "set aside on a guess" alarm fires on 23 of 30 notes**, nearly as often on cases it caught as on cases it missed. The filter that shows only what holds up a discharge or a time-critical treatment is what makes it usable, and it's untested.

That's why the [roadmap](../ROADMAP.md) starts with tests that can kill each part, not with code.
