# ED Copilot

**Call it before the result.**

Emergency physicians already make the call before the result: "if the CT is normal, home." Nothing holds that call while four other patients go by, and nothing checks it when the answer lands. ED Copilot writes down every order, disposition and dangerous diagnosis set aside as a call before the result exists. It holds those calls across the shift, keeps what the doctor saw apart from what the model guessed, and checks each call when its result arrives.

**[See it on the page →](https://fadibahodi.github.io/ed-copilot/)**

## Why

Emergency medicine writes the note after it decides, and the chart quietly mixes what was seen with what was assumed. Five generations of clinical reasoning software, three of them multi-agent, never showed a reliable advantage over one good call of a physician's own prompt on the note. The tests were small, so read that as "not shown." The misses weren't usually missing ideas. The right diagnosis was often proposed and then ranked down or dismissed, sometimes on a finding nobody had recorded.

The physician's real shifts said where the work actually is: in the hours after the first note, when conditions are set, results land out of order, and patients interleave. One call can't hold any of that. A system can.

## The five parts

1. **The record knows what you saw.** Every fact is tagged seen, chart, guessed, planned or done.
2. **No receipt, no rule-out.** A dangerous diagnosis can't be set aside on a guess without the doctor's yes.
3. **Call it before the result.** Every order carries its question, what we expect, and what each answer does.
4. **Still owed at the door.** Unpaid rule-outs and unmet conditions get said once, at discharge and at handover.
5. **Settled after the shift.** Bets meet outcomes; pushbacks become precedent; nothing ships unless it passes the doctor's own record.

## Read more

- [The system](design/SYSTEM.md): parts, models, privacy, and how a second doctor plugs in
- [The evidence](design/EVIDENCE.md): what was tried, what it showed, and what we withdrew
- [Principles](design/PRINCIPLES.md)
- [Roadmap](ROADMAP.md): kill tests before code
- Earlier work: [clinical-live](https://github.com/FadiBahodi/clinical-live)

## Status

This is a design with a test plan and an interactive design prototype, not a product. Nothing here is for patient care.

What's what:
- The demo patient is invented, and the demo is scripted.
- Short quotes are the physician's own words.
- A few examples adapt published case reports, and the evidence page links them.
- Real patient records never enter this repository.

Built by Fadi Bahodi, an emergency physician, with AI coding agents.

MIT License.
