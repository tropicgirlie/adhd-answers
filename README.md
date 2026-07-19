# adhd-answers

A Claude Code skill that stops burying the answer. Action on line one, numbered atomic steps, the next move in bold, zero filler.

Most assistant replies open with a warm-up, weigh three options, and put the actual thing to do in the last sentence. For an ADHD brain that is where attention has already gone. This flips it.

## What it does

While the skill is active, every reply follows these rules:

- Answer on line one. No preamble, no "great question", no "let me think".
- Bold the single next move near the top.
- Numbered, atomic steps. Real commands, real `file:line`.
- One decision at a time. Recommend one thing, at most one alternative.
- Externalise the state: "2 of 4 done. Next: X."
- End with "If you do one thing: X" so you can stop after the essential.
- No "hope this helps", no apologising, no restating.

## Install

```
/plugin marketplace add tropicgirlie/adhd-answers
/plugin install adhd-answers@adhd-answers
```

## Use

Invoke it directly:

```
/adhd-answers:adhd-answers
```

Or just ask in your own words ("action first", "adhd-friendly", "stop burying the answer") and Claude loads it from the description.

There is a sibling skill tuned for women managing ADHD through perimenopause: [adhd-perimenopause](https://github.com/tropicgirlie/adhd-perimenopause).

## Licence

MIT. Take it, fork it, make it yours.
