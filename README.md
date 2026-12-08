# ED Copilot

**Call it before the result.**

A system for emergency medicine that writes every order, every disposition, and every dangerous diagnosis set aside down as a call before the result exists. It keeps what the doctor saw apart from what the model guessed, and it lets the result score the call.

**[See it on the page →](https://fadibahodi.github.io/ed-copilot/)**

## Why

Emergency medicine writes the note after it decides, and the chart quietly mixes what was seen with what was assumed. Five generations of multi-agent reasoning software, built and tested over 39 experiments, never beat one good call of a physician's own prompt on the note. The misses weren't missing ideas. The right diagnosis was usually named, then dismissed, often on a finding nobody had recorded.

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

This is a design with a test plan, not a product. Nothing here is for patient care. Every example on the page and in these documents is invented. Real patient material never enters this repository.

Built by Fadi Bahodi, an emergency physician, with AI coding agents.

MIT License.
