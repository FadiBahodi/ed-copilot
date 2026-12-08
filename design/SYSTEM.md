# The system

> **Superseded on 2026-12-08 by [The look](THE_LOOK.md).** This was the earlier design, "call it before the result". It is kept for history. Some of its parts live on inside the new one: the seen/told marking became the last look, and "call it before the result" became "And if it's up?" and the expected hours of a diagnosis.

ED Copilot is a system, not a prompt. A prompt writes a note. A system remembers what was decided, what it rested on, and what came back.

## The claim

Emergency medicine writes the note after it decides. The note is a story told once the verdict is in, and the chart quietly mixes what the doctor saw with what the note assumed. So a result gets read, never scored, and an emergency physician goes a whole career with almost no feedback.

ED Copilot turns that around:
- **Every order, every disposition, and every dangerous diagnosis set aside is written down as a call before the result exists.**
- **What the doctor saw is kept apart from what the model guessed.**
- **When the result lands, it scores the call.**

The doctor already makes many of these calls before the result: "IF ct pe normal, then HOME". In one long shift chat, about one move in four set conditions on the disposition. What's missing isn't the call. It's something that holds the call while other patients go by, and checks it when the answer lands.

Weather forecasting writes the forecast down before the weather and scores every one against what happened. That scoring is one reason forecasts improved, alongside better models and data. Aviation's collision alarms warn on where the aircraft is heading, not where it is.

What already exists in medicine:
- outcome feedback for ED clinicians ([LOOP](https://humanfactors.jmir.org/2022/1/e30130), JMIR Human Factors 2022)
- AI notes linked back to their source ([Abridge Linked Evidence](https://support.abridge.com/hc/en-us/articles/30235128433811-Verify-a-Note-With-Linked-Evidence))
- return-visit audits ([Ontario](https://www.ontariohealth.ca/quality/hospital/emergency-dept-return-visit))
- the old teaching question, "will this result change management?"

What this adds is the link between them: a call written before the result, held across the shift, and checked against it when it lands.

## Why a system and not a better prompt

The doctor's prompt already says every test must change management tonight. It already says to flag predicted findings and name the one a decision leans on. Yet across 1,799 real pushbacks, about 715 were about whether an order or disposition earned its place, and 457 were about facts and their meaning (see [EVIDENCE.md](EVIDENCE.md)). Those are topics, not counted rule violations. But the words are already in the prompt. What's missing is anything outside the call that holds the model to them.

One call can't:
- know which chart lines it wrote itself an hour ago (23% of real chart pastes carried lines matching an earlier model reply)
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
- A small model that **never sees the story** gets the bare pair and answers yes or no, with what would settle it. For example: "can a normal neuro exam alone exclude a subdural, five days postpartum, with a headache that has changed?"
- If a discharge or a withheld time-critical treatment rests on a guess, the doctor gets one question before the note, three lines at most:

> Home rests on: no free fluid. The scan report you pasted doesn't mention free fluid. Seen? **yes / no / look now**

Prediction is not banned. The note still predicts and flags, the way the doctor's prompt says. The only change is that a guess can't close a dangerous diagnosis without the doctor's yes.

### 3. Call it before the result

Every order gets its question, what we expect and by when, and what each answer does:

> Repeat troponin at 3 h: expect flat. If it rises: admit.
> Lipase, for left-sided pelvic pain with spotting: changes nothing tonight.

Every disposition carries the doctor's own conditions, in the doctor's own words: "IF ct pe normal, then HOME".

When a result is pasted, code matches it to the patient and the call. A small model sees **only the filed branches and the new lines**, never the note and never the story, and answers in seconds:

> Troponin 48, up from 12. At 14:02 the call was: if it rises, admit.

or

> This isn't one of the answers you planned for. You ordered the CT to explain the white count, and it didn't. That question is still open.

A reread can smooth a surprise into the story. A call already written down can't be smoothed. "As called" is reserved for an expectation somebody actually stated. A plan with a branch for every answer records a contingency, not a prediction.

### 4. Still owed at the door

At discharge, code lists anything set aside on a finding nobody recorded, and any condition the doctor set that isn't met yet ("you said heart rate under 100 before home; last was 101"). It never blocks. It says it once.

At handover, every open patient prints as what we're waiting on, what each answer does, and who owns it. That's the doctor's own handover format, built from the record instead of from memory.

### 5. Settled after the shift

- **Bets are settled.** Each disposition was a bet with a horizon. Today the doctor reopens cases by hand to see what happened, and those look-ups close them. Over time this becomes a record of which kinds of calls held, for the outcomes that get looked up. Scoring has to count both ways: the patients who came back, and the admissions and tests that didn't need to happen. A hit rate on returns alone rewards admitting everyone. Two things are open:
  - Can a call carry an expectation precise enough to be wrong, such as a probability or an expected value with a time horizon, so it can be scored for calibration?
  - Can outcomes come from a source that doesn't depend on the doctor remembering, the way LOOP reads the hospital's own record? And is looking up a discharged patient for personal learning an authorized use where he works?
- **Pushbacks become precedent.** When the doctor pushes back ("why blood work? like what lecrolyte abnormalities do you expect?"), the exchange is filed. On the next similar patient the five nearest precedents are retrieved, in both directions: the times the doctor refused and the times the doctor insisted. They are retrieved as cases, never compiled into rules.
- **Nothing ships unless it passes the doctor's own record.** A change goes live only if, on the doctor's past pushbacks, it needed the doctor less, and on answers the doctor accepted, it changed almost nothing.

## Parallel, where it's real

Eight parallel readers on one case were built and measured. They tied one call at four to five times the compute. That doesn't rule out parallel reading of one genuinely ambiguous case; our tests couldn't show it either way, and it gets its own test with headroom. The parallelism an emergency department plainly has is **patients times time**, measured in one long shift chat:
- about 18 patients a sitting (a rough count)
- a message every three minutes or so
- a patient's first and last exchange a median of 89 minutes apart
- 4 in 10 patients reappearing after others came between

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
- **To a model provider:** one patient's facts per call, never the shift, and only through an endpoint approved for patient data.
- **Nothing else:** short strings only to any other service, or off.

Sending one patient per call to a provider the doctor already uses does not by itself settle de-identification or authorization. Both have to be settled before a real-shift trial. For a hospital, the runner points at whatever endpoint its privacy office signs, and the questions of who can retrieve, retain and pool records get answered there.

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
- **A naive "set aside on a guess" alarm fires on 23 of 30 notes** (15 that caught the diagnosis, 15 that missed it), nearly as often on catches as on misses. The filter that shows only what holds up a discharge or a time-critical treatment is what makes it usable, and it's untested.
- **Safety on a real shift is unmeasured.** A reminder attached to the wrong patient can cause harm even when the note is perfect. A new error he never pushes back on would never show up in his corrections. The trial has to judge decisions independently, not just count pushbacks.

That's why the [roadmap](../ROADMAP.md) starts with tests that can kill each part, not with code.
