# Evidence: what was tried, what it showed, and what was withdrawn

Between September and October 2026, an emergency physician and a set of AI coding agents built and tested five generations of clinical reasoning software. There were 39 experiments, on four kinds of case. This page is the honest version, including what failed and what we had to take back.

The code for those generations is public at [FadiBahodi/clinical-live](https://github.com/FadiBahodi/clinical-live).

## What was built

| When | What | Result |
|---|---|---|
| Sep 2026 | A voice-first clinical sheet that streams a note while you talk | Worked; became the base |
| Early Oct | A case workspace: one strong model owns the note, helpers optional | Kept the note good; no reasoning gain |
| Oct 4 to 5 | Five fixed roles in parallel (scribe, statistician, auditor, advocate, attending) | Rejected: one note, patched by a crew |
| Oct 5 to 7 | A reasoning board: blind entry points, merged hypotheses, cross-examination, pricing, head-to-head, a writer | Built to v5; event-driven; visible reasoning |
| Oct 13 to 14 | "Three reads": the same prompt three times blind, then one merge | Tied the board at matched compute |

## What the experiments showed

**1. Nothing beat one call of the physician's own prompt on the final note, on any case set.**
- Invented cases: 8 of 8 against 8 of 8.
- NEJM case records published after the model's training cutoff: one call 16 of 27 leads, the board 13 of 18.
- His own typed probes: a tie.
- 27 hard published emergency cases: the board caught 12, one call caught 12.
- The best of 17 designs was 2 cases ahead, with an interval spanning zero.

Each set was too small to see a modest effect (a 15-point difference needs about 85 paired cases). So this is a consistent absence of evidence, not proof there's nothing to find.

**2. The board cost four to five and a half times the compute of one call** for the same result.

**3. The right diagnosis was usually named, then dismissed.** On the NEJM cases the board proposed the true diagnosis 36 of 36 times and ranked it first 25 of 36. On the web cases one published ruptured ectopic went home in four runs of four on "no free fluid on ultrasound". The case never reported free fluid.

**4. Dismissals rest on findings the note itself predicted.** Across 567 one-call notes on 189 published cases, a grader tagged 2,486 dismissals of dangerous diagnoses. 55% rest on a finding only the note stated. On the 27 hardest cases it was 48%. This is one grader model's tags and has not been checked by a person.

**5. But that is only half of the misses.** Read by hand, of one call's 15 misses on the 27 hard cases:
- 4 were dismissed on a predicted finding
- 3 to 4 were dismissed on a real finding too weak to exclude the diagnosis
- 7 never appeared in the dismissed list at all

**6. The model matters more than the design.** Across designs on Opus 5.5, cases caught ranged from 44% to 52%. Across models running the same prompt, it ranged from 7% to 44%. Opus 5.5 beat Fable 5.1, which beat GPT-6 sol as the writer. GPT-6 writes as a literal scribe and predicts nothing.

**7. The only large structural effect was where the reading starts, inside one call.** "Go through every exposure first" found alpha-gal 4 of 4 times against 0 of 5. That was fitted on its own case and never tested on a held-out one.

**8. Designs built from a case flatter themselves on it.** The design built from one ectopic case named that ectopic every time. On fresh cases it was the worst Opus design.

**9. The instruments were the real bottleneck.** Cases at ceiling, one to three runs, a grader that gave the same sentence a catch in one run and a miss in the next, tuning on the test set. On the published web cases, web search was left on for the writers, and 10 notes cite the source case report itself.

## What his real shifts showed

The physician's own clinical chats (63 conversations, real patients, never published) were read by a separate model family:
- **1,799 moments where he pushed back on the model.**
  - About 715: a test, treatment or disposition that hadn't earned its place. His caution runs both ways: against reflex testing, and toward acting when the physiology doesn't fit.
  - About 487: the note.
  - About 457: facts that should have limited the explanation.
  - About 105: how the model works with him.
- **One continuous shift chat, read patient by patient:** 3,662 messages, 29 full shifts, a median of 32 chart pastes a shift.
  - 30% of pastes are updated copies of an earlier paste.
  - 23% contain lines the model itself wrote earlier that shift.
- **His moves, clustered:**

  | Share | Move |
  |---|---|
  | 23% | The disposition is a bet with conditions ("if X, home; if not, admit"). |
  | 21% | Every order earns its place, both ways. |
  | 18% | The bedside beats the label. |
  | 17% | Other people and the real building. |
  | 11% | This patient over time: baseline, separate clocks, done versus planned. |
  | 10% | Only this share concerns the note. |

  Almost none is "think of more diagnoses."

That last finding redirected the whole project. The first note is where he needs the least help. The work happens in the hours after it.

## Claims we withdrew

| Claim | What happened |
|---|---|
| "All four NEJM misses come from the design, not the model" | Too strong |
| "Every model of the same family inherits the same blind spots" | Wrong: a reading-order probe found alpha-gal and cryptococcus with the same model |
| "Pricing's emergency calibration rule loses zebras by design" | The rule was in every prompt |
| "Three drafts beat the board on must-not-miss at matched compute" | Withdrawn after review; three reads stopped being the default |
| "The merge lost hypokalemia" | It was the builder's own regex |
| "One call named the ruptured ectopic 3 of 3" | Sampling. The base rate is 9 of 24 |
| "A third case set where the final note ties" | Most of those notes came from an older mode |

Every number here traces to a run log or a grade file in the working notes. The working notes stay private because they sit beside real patient material.
