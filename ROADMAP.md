# Roadmap

> **2026-12-08: the design changed to [The look](design/THE_LOOK.md).** The first steps are now its five Monday tests, which need nothing built: say "double", ask the medics one thing, replay 20 old cases, sort 20 overturned stories, and two charts with one charge nurse. The milestones below predate the change and will be re-cut around the five ideas.

First, something the physician can use on his next shift. Every other part has to beat it, on a test written before it runs. Every item is an issue on the [project board](https://github.com/users/FadiBahodi/projects/1).

These tests can kill a bad idea. Passing one earns a bigger test, not a verdict. A sample of 30 can only see a large effect.

## M0. Usable on the next shift, with the tests running alongside

**The simple version, built first (days):**
- tonight's patients
- one box (paste or dictate)
- a clean thread per patient, with his prompt unchanged
- the note with Copy
- one line a single call can't give: when a dangerous diagnosis is set aside on a finding nobody recorded, a question before the note

This is also arm B of test 5, the strongest simple option, so building it first costs the comparison nothing. Where he types on shift has to be settled first ([his call](#decisions-that-belong-to-the-physician)).

**The tests, run alongside on his own material.** Each one names its grader. A model grades every one, and he reads a blind sample of 10, because the earlier grading flipped on identical sentences.

| # | Test | Calls | Dropped if |
|---|---|---|---|
| 1 | **Today's prompt, on the hard cases.** The prompt changed after the benchmark ran. Run the old and new prompts on 18 hard cases × 3, both with web search off, and check the model id on every call. The cases were chosen because one call missed them, so some improvement comes from luck alone; the old-prompt arm measures that. | 108 | Nothing is dropped. The result says how much room is left for everything below. |
| 2 | **The record, on 60 of his moments.** Cut each exchange just before his pushback. Does a line name the fact he then corrected? | 60 small, $0 | Fewer than 9 of 30, or it fires on more than 6 of 30 answers he accepted. |
| 3 | **Still owed, on saved notes.** Is the missed diagnosis on the list at the door? | no new runs of his prompt | Fewer than 5 of 15 misses, or a median of more than 3 lines on caught cases. The ceiling is about 7 or 8 of 15 by construction: only 4 of the 15 rested directly on a guess. |
| 4 | **No receipt, no rule-out, on his chats.** Does the question before the note ask for the fact he corrected? Also run a refusal control. | about 150 | Fewer than 11 of 30; or it asks for what he refused in more than 9 of 30; or it doesn't beat a fresh single call by at least 8 of 30. |
| 5 | **Open bets, three arms**, replayed on intact encounters at the moment a result lands: (A) what the model actually said; (B) the simple version, his prompt on that patient with the same information at the same moment, its own conditional lines kept; (C) the record plus the bet check. His real next message exists only for A, so a model judges B and C against his later actions, and he blind-reads 10. Include ordinary controls. Report "inconclusive" when it is. | about 90 | C doesn't halve A's correction rate. If C doesn't beat B by at least 5 of 30, B ships and the bet machinery goes. |
| 6 | **Time Haiku 5.5.** It has never been measured. | 10 | Over 5 s for a short read. |
| 7 | **Different starting points, on the misses that never reached the list.** Seven of 15 misses were never among the diagnoses set aside. Read those cases starting from exposures, from the timeline, or from the one finding that doesn't fit; this is the only design that ever showed a large effect, 4 of 4 against 0 of 5, on its own case. Test on new cases, never the one it was built from. | about 60 | It names the missed diagnosis no more often than his prompt alone. |

The thresholds are set so that 30 cases can see a large effect, not a modest one.

## M1. One complete decision

One patient's decision carried end to end:
- file his conditions
- switch to other patients
- take a result that arrives out of order
- match it to the right patient and the call it answers
- update the current note in place
- hand off what's left

The build:
- The shift file, with patients and facts rebuilt from it, plus three checks in code. Every event is bound to an encounter, and late replies land on the right patient.
- When he answers a question, the copyable note changes to match.
- Doubting the case: flag a value that can't be right (a pulse of 19), a likely transcription error, or a story that doesn't hold together. It shouldn't take his correction to reopen something.
- Demonstrated on the real device: ambiguous input, an amended result, a restart, and a fallback when a model is down.
- Real patient material moved out of every repository folder.

## M2. A shadow shift

Run it beside the usual way of working on one real shift. Measure:
- time to the right action
- useful changes
- errors it introduced

Judge the decisions independently, not only by whether he pushed back, because a new error he never notices doesn't show up in his corrections. Check every reminder for the wrong patient. No guarantee of "no worse than today" until that's measured.

## M3. Across the shift

- Branches worked out in parallel during the wait
- "Still owed" at the door
- **An accepted handover:** the incoming doctor accepts each open question, and an amended result reaches its new owner after the first shift closes

## M4. After the shift

- **An outcome source that doesn't depend on his memory**, such as the hospital's own record the way [LOOP](https://humanfactors.jmir.org/2022/1/e30130) works. First settle whether looking up a discharged patient for personal learning is an authorized use where he works.
- **Calls scored both ways:** returns, and the admissions and tests that didn't need to happen. Test whether a call can carry a probability or an expected value with a time horizon, so it can be scored for calibration and not just as a hit rate.
- Precedents in both directions, tested with a time split: built from earlier chats and tested on later decisions. Show a later patient where the lesson helps, and a near-match where applying it would be wrong.
- The gate: nothing ships unless it needs him less on his past pushbacks and disturbs almost nothing he accepted, checked by his blind read of a sample.

## M5. A second doctor

- Their own prompt and an empty history
- One pending result followed across doctors, shifts and an amendment
- A second site only after ownership, outcome coverage, clinical benefit and cost hold up at the first

## Cleanup carried over from the earlier work

- Freeze the board in its best state, then retire it from the working tree. It stays public in history.
- Remove the "facts only" exam rule the physician rejected, which is still loaded on one old code path.
- Replace stale model ids.
- No full patient record goes to any outside classifier: short strings only, or off.

## Decisions that belong to the physician

- Predicted findings stay "predict and flag." The open question is whether a guess may close a dangerous diagnosis without his yes.
- Whether the fast classifier sees real patient text at all.
- Where he types on shift: his own laptop, a hospital machine, or a phone. This one blocks M0.
- "His findings override everything" versus his own "dont take my findings as law". The record can hold both: his exam is a seen fact, his impression is an inferred one.
- Whether "still owed" shows by default at discharge or only when asked.
- Whether to delete the old voice sheet and case workspace.
