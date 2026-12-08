# The look

**Minds read. People look.**

ED Copilot puts a mind on every patient in the department, so the man who walks in at midnight can change what you do for the woman you sent home at ten.

The minds read every chart, every result and every word anyone says. None of them can put a hand on a belly. So their whole job is to get the right eyes on the right patient at the right minute, with what they should find written down first and what happens next already filed.

The unit of emergency medicine stops being the note and becomes the look:

- The note falls out of the looks that were taken.
- Handover is the looks that are due.
- Discharge is the looks the patient takes at home.
- Staffing is the looks that needed a doctor who was somewhere else.

> "Your moment of truth should be at the bedside." Fadi Bahodi

This replaces the earlier design ([SYSTEM.md](SYSTEM.md), "call it before the result"). See [Where this came from](#where-this-came-from).

Every patient in this document is invented.

---

## One file, one kind of line

Everything the system does is a line in one file:

```
bed | what to look at | due | what it should show | who can take it | if yes | if no | who looked, when, what they saw | seen · told · not looked at
```

For example:

```
bed 11 | pupils, how hard to wake | 01:30 | easier to wake than at 23:26 | nurse | sleep it off | CT, neurosurgery call already written | nurse, 01:38, rouses to pain only | seen
```

---

## Five ways to aim a look

The five ideas came from different places and turned out to be one machine. Each one covers another's blind side.

### 1. Not behaving like

**The question:** which of the patients I've already seen is not doing what my own diagnosis said they would be doing by now?

"Watch him for two hours" is the most ordered test in emergency medicine, and the only one with no expected result. When the doctor says a diagnosis, one mind takes it as true and writes the next hours as timed looks: a time, what someone will look at, and what it should show. Each dangerous rival diagnosis is told it is true and writes where it would leave that hour. The rivals sort into three piles:

- **Can't sit on it:** look now.
- **The clock will tell:** look at a stated time.
- **The clock can't tell:** only a test will.

> 58, flank pain, "kidney stone." Aneurysm: probe now, 2 cm, gone. Infected stone: "03:20, pain down, pulse still over 100, shivering." At 03:22: pain 3, pulse 114, shivering. One tone: "Bed 5 is not behaving like a kidney stone." The urology call was written at 02:51.

The alarm is the doctor's own diagnosis coming apart, not the machine disagreeing with him. A second model family writes its own expected hour blind; a look only one of them wrote can't sound the tone. The two-hour stretch where a dangerous diagnosis could pass every planned look is written down as well, so the patients turning green on the board get a second glance.

**Grows into:** a growth chart for every diagnosis. After months, the grey hour stops being made up: it is the real band from the last 400 kidney stones in this building, marked by charting nurses already do.

### 2. The last look

**The question:** a doctor fixes the stories he is handed by going to look. Who fixes the story he hands on, once the only one left looking is the patient?

A story is worth the last time somebody looked, and no more. Every sentence about a patient is one of three kinds:

- **Seen:** by whom, at what time.
- **Told:** by whom, and whether anyone checked.
- **Not looked at.** Every old note already had this kind. It was spelled "normal".

Minds write "seen" only when a person said they saw. A model from a different family reads each finished note cold and strikes any look nobody took. The board is sorted by the oldest look a decision rests on. The door gets a pause, like the one before a surgical cut: "This discharge rests on one thing: a soft belly. Last look 2 hours 50 minutes ago, before the hydromorphone."

At the door, the patient becomes the next one looking: "Here is what I saw myself. Here is what I was told and could not check. Here is what nobody looked at tonight. From here you are the one looking. What you see beats what I wrote." The marked story goes home on the patient's phone, to any hospital or any AI they ask at midnight. When a sentence is crossed out, the doctor hears which one, and what kind it was.

> Chart, 2019: "gallbladder removed." Her, in the chairs at 01:40: "They cancelled it twice. I still have it." No scars. Fifteen seconds. Six years of notes had copied it.

**Grows into:** carbon-dating the existing chart. "Penicillin allergy: told by his mother, 1988. Dispensed amoxicillin, 2022." And a patient at home who can call back a wrong sentence, the way an amended radiology read rings the doctor's phone.

### 3. The night built backward

**The question:** which minute tonight will need him in two rooms at once, and what can be moved now, while it is still cheap, so his hands are empty when it comes?

He builds his own pile-ups. Every "in three hours", "after two" and "when she gets here" books his hands at a later minute, blind to every other booking. Lay tonight's bookings on one clock and start where it is most crowded, the way a crossword is built from its hardest crossing. Each booking carries:

- a window, not a minute
- what the bad answer needs from him: nothing (a filed answer runs without him), his eyes for under a minute, or his hands or face for a stretch, and whether that stretch can be put down
- two blind estimates, from two model families, of whether it will need him in person
- what kind of time it is: fixed by medicine, fixed by the world, a round number, or his choice. Only the last two are ever moved, and never without showing him.

For anything that can't be pulled apart, he is asked once: "if both, who gets you?" Then the system makes one of them need less of him. Every test also gets one more question while the patient is still in his head: "And if it's up?" After that, results act when they land.

> 23:15. "Three things you said in the last nine minutes come due together at 02:30." The shoulder moves to now. Bed 6, melena on apixaban: second IV, crossmatch, the reversal written and waiting for his tap. At 02:43 he vomits blood. The first unit is up at 02:46, and the doctor arrives with nothing in his hands.

**Grows into:** a thousand tonights. Each time a plan changes, code plays the rest of the night a thousand times with the usual arrivals and finds the one cheap move that keeps his hands free in most of them. The department gets a number it has never had: minutes a patient needed a doctor in person while that doctor's hands were in someone else.

### 4. Between charts

**The question:** how do I know to go back to a patient whose ride is ready, if the thing that changed is in somebody else's chart?

Patients aren't separate. Charts are. One mind per chart can leave questions for the minds on the other charts, with the doctor's answer filed in advance ("If she can, call the cab when we're done with her. Otherwise come get me."). It sees the couple, the family, the crash, the nursing home with its third vomiter tonight across three doctors, the building, the bad batch. Sometimes the patient it finds was never in the department.

> Len, clean films, walks with his walker: "I take the rail. Ruth sees to the walker." Ruth comes back with her right wrist in plaster. "What do you actually do?" "Fold the damn thing and carry it up."

**Grows into:** public health hears about a cluster on Thursday, from billing codes. This hears it the same night, from the words.

### 5. The jar

**The question:** who in the building already knows, and what would make a mind hungry enough to ask them?

Attention is only scarce for one person in the building. The medics at the wall, the husband in the chair, the porter and the cleaner have time, and they know things nobody asks. The department keeps twelve wants. A want is one plain question somebody in the building can answer and nobody asks:

- Each want asks one person with time, once a shift. Never the doctor.
- An answer feeds it, and goes to whoever's hands can use it, usually a nurse.
- Nothing is scored. A want can't be right or wrong. It can only go hungry.
- Every Monday the hungriest want is poured out, and the next question a stranger says out loud takes its place.
- Anyone who answers can pass a better question on.

> "Who in the chairs has gone quiet?" A mother: "Man in the grey coat hasn't lifted his head in an hour." 58, belly pain, triaged a 3, no repeat vitals. Pulse 126, pressure 86 over 50. Resus.

**Grows into:** a thousand jars trading questions. One that stays fed in three hundred buildings is a finding, made by a cleaner, with no committee.

---

## The minds

Split by what they may see, not by role.

| Job | Mind |
|---|---|
| File what anyone says under the right bed, stamp it, mark it seen, told or not said, catch every clock | Haiku 5.5 |
| Take the story from families, medics and the chairs, in their own language; carry the wants | Haiku 5.5 |
| Write the next looks as if he is right | Sonnet 5.5, one per patient |
| Write each dangerous diagnosis's own hour as if it is true | Sonnet 5.5, one per rival |
| Trace an old line in the chart back to whoever first saw it | Sonnet 5.5, one per fact |
| Never see the others: write its own looks, estimate blind what will need his hands, strike any look nobody took | GPT-6, via Codex |
| Hold every chart at once, carry questions between charts, sort the board, lay what came back against what was written | Opus 5.5 |
| The only voice: one thread all night, picks the hardest crossing, decides what reaches him | Fable 5.2 |
| Every sum on times, and the thousand tonights | plain code |

Three rules:

- **Silent at the bedside.** It talks in the hall, the way a race engineer talks on the straights. Four sentences on a hard night.
- **Hands, faces, disagreement.** The three things he is pulled in for. Everything else is filed, moved, or handed to someone with time.
- **Nobody writes a rule.** A mind makes a look up, a person takes it, and the patient keeps it or drops it.

Left open on purpose: ideas 1 and 3 keep score (looks as written, durations that came true), and the jar refuses to. Both stay.

---

## Monday, before anything is built

Every idea can be tried on a real shift with a phone and his own mouth. Each test says what would change our mind.

| Idea | Try | Count | What would change our mind |
|---|---|---|---|
| The night built backward | Say "double" every time two patients need him in person at once, for five shifts | How many had both halves said out loud an hour before | Fewer than one in four: the pile-ups come through the door, and there's nothing to build backward from |
| The jar | Ask "what did you see in the house?" once a shift for two weeks, before the crew clears | Answers that changed what happened to a patient | None: the people with time have nothing worth hearing |
| Not behaving like | Replay 20 old cases from the first message only; write what the diagnosis should look like in two hours | Patients who stopped behaving like it before anyone noticed | Patients drift off any written hour for dull reasons, so the tone sounds all night or the looks get too loose to fail |
| The last look | Take 20 stories he overturned at the bedside; sort by who handed them over and how old the last look was | Where the wrong facts came from | The wrong facts were mostly things he saw himself and misread, so the age of a look is the wrong target |
| Between charts | Replay two unfinished charts side by side with a charge nurse and one mind | Who asks "who carries the walker?" first | The nurse always gets there first and the mind adds nothing |

**The smallest build that is still the whole thing:** his phone, his dictation, one file of looks. Grey hours under his words. "And if it's up?" on every test. A board sorted by the oldest look. One want, asked out loud. No hospital connection. Beds, ages and sex only.

---

## After a year

Four things emergency medicine has never had:

1. What each diagnosis really does in its first hours, as a band, with no patients in it.
2. How often each kind of sentence gets crossed out, and by who handed it over.
3. How long things really take here, and how often each one needed a doctor's hands.
4. The questions a building keeps answering.

---

## Needs the hospital's yes

- Anything patient-facing: the page in the chairs, the story that goes home, the kitchen look.
- Anything that texts staff or crews.
- A stranger texting about another patient (the jar) raises privacy questions before it exists.

The phone-and-mouth version needs nobody.

---

## Where this came from

On 2026-12-08 the earlier design was set aside: it came from a brief that sent every writer down the same road. Eight writers were then each given different material and never shown each other's work: the published design, the physician's own words, a year of his real shifts, the patient's side, operations outside medicine, the future worked backward, the earlier experiments read as an advocate, and a list of new questions. They agreed on more than they should have, so their ideas were bred in pairs with an unrelated object thrown in, and one breeder was told only to break what the eight agreed on. Two model families, Claude and GPT, then each pushed the five children to their largest version. Working separately, both said the five are one system.

What the earlier experiments taught, on finished cases, is in [EVIDENCE.md](EVIDENCE.md).
