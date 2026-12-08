# Evidence: what was tried, what it showed, and what was withdrawn

Between September and October 2026, an emergency physician and a set of AI coding agents built five generations of clinical reasoning software. The private record holds 39 numbered entries. Some are head-to-head trials; others are component measurements, retrospective research, or work that only partly ran. This page is the honest version, including what failed and what we took back.

The reasoning board is public at [FadiBahodi/clinical-live](https://github.com/FadiBahodi/clinical-live). The later "three reads" mode and the design catalogue stayed local.

**Where the numbers come from.** Later runs trace to run logs and grade files. The logs for runs before Oct 12 (synthetic and NEJM) were lost when a scratch folder was wiped; their numbers survive in summaries written at the time. The shift figures come from separate analyses of the physician's own chats, run in December. Those are three different kinds of evidence.

## What was built

| When | What | Result |
|---|---|---|
| Sep 2026 | A voice-first clinical sheet that streams a note while you talk | Worked; became the base |
| Early Oct | A case workspace: one strong model owns the note, helpers optional | Kept the note good; the comparison was inconclusive |
| Oct 4 to 5 | Five fixed roles in parallel (scribe, statistician, auditor, advocate, attending) | Rejected: one note, patched by a crew |
| Oct 5 to 7 | A reasoning board: eight blind reading entry points, merged hypotheses, cross-examination, pricing, head-to-head, a writer | Built to v5; event-driven; visible reasoning; first text at about 2.5 s |
| Oct 13 to 14 | "Three reads": the same prompt three times blind, then one merge | Tied the board at matched compute |

## What the experiments showed

**1. No design showed a reliable advantage over one call of the physician's own prompt on the final note.**
- **Eight invented cases:** 8 of 8 against 8 of 8. Diagnosis plus critical action, against an earlier baseline, read against the builder's own keys. This was regression evidence only.
- **NEJM case records published after the model's training cutoff:** repeated runs on **nine** cases. One call led 16 of 27 times; the board 13 of 18. That's inconclusive either way, and the board was tuned on these same nine cases.
- **27 hard published emergency cases:** the board caught 12, one call caught 12. Across 11 designs the best was 14 of 27, about +7 points, with an interval from −11 to +26.

Each set was too small to see a modest effect. A 15-point difference in top rank needs about 85 paired cases. This is "not shown," not "impossible." The board kept real process advantages: earlier first text, and catching planted contradictions.

**2. The board used four to five and a half times the compute of one call** (model slot-seconds, not wait time or dollars) for the same result.

**3. The right diagnosis was usually proposed; ranking was where it got lost.** Across four board builds on the nine NEJM cases, the true diagnosis was proposed 36 of 36 times and ranked first 25 of 36. A diagnosis ranked second can still be clinically active, so this locates a ranking problem rather than proving dismissal.

One published ectopic case shows the pattern sharply. In the input the model received, the bedside scan finding had been left out. Every setup named the ectopic and then set it aside on "no free fluid on transvaginal ultrasound", which that input never said. That was read from the notes, not counted. In the [published report](https://pmc.ncbi.nlm.nih.gov/articles/PMC12227135/), the emergency physician saw free fluid at the bedside, pursued the discrepancy, and the patient went to surgery.

**4. Dismissals often rest on findings the note itself stated.** One grader model read 567 one-call notes (189 published cases, 3 runs each) and tagged 2,486 dismissals of dangerous diagnoses. 1,376 of them (55%) rest on a finding only the note stated. On the 27 hardest cases it was 56 of 116 (48%). These are dismissal entries, not patients, misses or harms. No person has checked them. These screening runs had web search on, and only 3 of the 27 hard cases were published after the model's training cutoff.

**5. That explains only part of the misses.** An AI reviewer matched one call's 15 misses on the 27 hard cases against the grader's lists, without reading every note in full:
- 4 were dismissed on a predicted finding.
- 3 to 4 were dismissed on a real finding too weak to exclude the diagnosis.
- 7 were not in the dismissed list at all.

**6. The model mattered more than the design.** Across designs with an Opus 5.5 writer, cases caught ranged from about 30% to 52%. Across models running the same prompt, it was 12 of 27 for Opus 5.5, 7 for Fable 5.1, and 2 for GPT-6 sol. GPT ran without the web access the Claude writers had. Fable and GPT were never paired head to head.

**7. The only large structural effect was where the reading starts, inside one call.** "Go through every exposure first" found alpha-gal 4 of 4 times against 0 of 5. That was fitted on its own case and never tested on a held-out one.

**8. Designs built from a case flatter themselves on it.** The design built from one ectopic probe named it 3 of 3 times. On fresh cases it was among the worst.

**9. The instruments were the real bottleneck:**
- cases at ceiling
- one to three runs
- a grader that called the same sentence a catch in one run and a miss in the next
- tuning on the test set
- web search left on for the writers on the published web cases: 10 notes across three cases cite the source report, and most of those cases predate the cutoff

## What his real shifts showed

The physician's own clinical chats (63 conversations with real patients, never published) were read by a separate model family:
- **1,799 moments where he pushed back.** By topic:

  | Moments | Topic |
  |---|---|
  | about 715 | whether a test, treatment or disposition earned its place, in both directions |
  | 487 | the record |
  | 457 | facts and their meaning |
  | 105 | how the model works with him |
  | 35 | other |

  These are topics, not confirmed errors. The reader marked 931 as unclear about who was right.
- **One continuous shift chat:** 3,662 messages over 29 inferred full sittings (six hours or more), with a median of 32 chart pastes per sitting.
  - 295 of 977 pastes (30%) were updated copies of an earlier paste.
  - 224 of 976 (23%) contained at least three lines matching an earlier model reply. Which of those lines were guesses and which accurately restated what he'd seen was not measured.
- **His moves in that one chat** were model-counted and then clustered: 1,813 episodes from 800 named moves, roughly ±20% per number.

  | Share | Family of moves |
  |---|---|
  | 23% | The disposition as a bet, with gates, rechecks and revisions. Conditional discharge specifically is about 7%. |
  | 21% | Every order earns its place, both ways. |
  | 18% | The bedside beats the label. |
  | 17% | Other people and the real building. |
  | 11% | This patient over time. |
  | 10% | The record, and how he works with the model. |

  Very few are "think of more diagnoses."

That redirected the project toward the hours after the first note: conditions, results arriving out of order, handover. It doesn't show that the first note needs no help.

## Claims we withdrew

| Claim | What happened |
|---|---|
| "All four NEJM misses come from the design, not the model" | Too strong |
| "Every model of the same family inherits the same blind spots" | Wrong: a reading-order probe found alpha-gal and cryptococcus with the same model |
| "Pricing's emergency calibration rule loses zebras by design" | The rule was in every prompt |
| "The final note ties on his typed probes" | Withdrawn: 5 of 7 board notes came from an older mode. What survives is that three single calls together named every hypothesis the board seated. |
| "Three drafts beat the board on must-not-miss at matched compute" | Withdrawn after review; three reads stopped being the default |
| "The merge lost hypokalemia" | It was the builder's own regex |
| "One call named the ruptured ectopic 3 of 3" | Sampling: the base rate is 9 of 24 |

The working notes stay private because they sit beside real patient material.
