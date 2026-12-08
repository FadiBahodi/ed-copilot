# Roadmap

Each part has to survive a test that can kill it before it gets built. Kill lines are written here, before anything runs. Every item is an issue on the [project board](https://github.com/FadiBahodi/ed-copilot/issues).

## M0. Kill tests, before code

All of these use the physician's own material or saved notes. Most cost no big-model calls.

| # | Test | Calls | Kill if |
|---|---|---|---|
| 1 | **Rescreen today's prompt.** The prompt changed after the benchmark ran, so the baseline moved. Run 18 hard cases × 3. | 54 | If today's prompt already catches most of them, that's the finding, and the rest of this list shrinks. |
| 2 | **The record, on 60 of his moments.** Cut each just before his pushback. Does a line name the fact he then corrected? | 60 small, $0 | Fewer than 9 of 30, or it fires on more than 6 of 30 answers he accepted. |
| 3 | **Called shots, on saved notes.** Is the missed diagnosis on the "still owed" list? | 0 big | Fewer than 5 of 15 misses, or a median of more than 3 lines on caught cases. |
| 4 | **No receipt, no rule-out, on his chats.** Does the question before the note ask for the fact he corrected? Also run a refusal control. | about 150 | Fewer than 11 of 30, or it asks for what he refused in more than 9 of 30. |
| 5 | **Open bets, three arms**, at the moment a result lands: (A) what the model actually said; (B) one clean call per patient; (C) the record plus the bet check. | about 90 | C doesn't halve A's correction rate. If C doesn't beat B by 5 of 30, ship B and drop the bet machinery. |
| 6 | **Time Haiku 5.5.** It has never been measured. | 10 | Over 5 s for a short read. |

## M1. The slice (days)

- The shift file, with patients and facts rebuilt from it, plus three checks in code (about 150 lines)
- One design beside the single call: the physician's prompt unchanged, plus one small reader
- One page:
  - tonight's patients
  - one box (paste or dictate)
  - the note with Copy
  - at most two lines above it
- Real patient material moved out of every repository folder

## M2. One real shift

Run it beside the usual chat. The note is the same by construction, so the worst case is no worse than today. What it gains that night:
- patients that can't cross
- the lines above the note
- a clean record of every pushback

## M3. Across the shift

- Results matched to their call: "as called" or "not one of your answers"
- Branches worked out in parallel during the wait
- "Still owed" at the door
- Handover printed from the open calls

## M4. After the shift

- Bets settled against what happened
- Precedents, both directions. Tested with a time split: built from earlier chats, tested on later decisions.
- The gate: nothing ships unless it needs him less on his past pushbacks and disturbs almost nothing he accepted

## M5. A second doctor

- A doctor is a folder: their prompt, their style, their site, their precedents
- An API runner with the prompt cached
- A shared site file for the department

## Cleanup carried over from the earlier work

- Freeze the board in its best state, then retire it from the working tree. It stays public in history.
- Remove the "facts only" exam rule the physician rejected, which is still loaded on one old code path.
- Replace stale model ids.
- No full patient record goes to any outside classifier; short strings only, or off.

## Decisions that belong to the physician

- Predicted findings stay "predict and flag". The open question is whether a guess may close a dangerous diagnosis without his yes.
- Whether the fast classifier sees real patient text at all.
- Where he types on shift: his own laptop, a hospital machine, or a phone.
- "His findings override everything" versus his own "don't take my findings as law". The record can hold both: his exam is a seen fact, his impression is an inferred one.
- Whether "still owed" shows by default at discharge or only when asked.
- Whether to delete the old voice sheet and case workspace.
