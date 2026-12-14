# Idea: The Funniest One-Line Late Excuse

Gate: `entry.txt` must be UTF-8 text of 1–160 characters, not only white space.

Judge criteria, most important first:

1. A single sentence that reads as a real excuse for being late, with a funny twist.
2. Fresh — skips dog-ate-my-homework and traffic cliches; an unexpected image or twist.
3. Tight — the funny beat lands once, in a single clause; every word earns its place.
4. Sounds like something a person would really say to a boss, a friend, or a date.
5. Good-natured — pokes at the situation, not at a group of people.

## Candidates (character counts exclude the trailing newline)

| # | Chars | Line |
|---|------:|------|
| 1 | 108 | Sorry I'm late — a goose blocked the park gate, charged a bread toll, and I had to go home for exact change. |
| 2 | 90 | Sorry I'm late — my cat sat on my keys and negotiated a hostage exchange involving treats. |
| 3 | 116 | Sorry I'm late; I left on time, but my reflection in the elevator looked so tired I had to go back and check on him. |
| 4 | 89 | Sorry I'm late, my GPS said 'recalculating' so many times I started taking it personally. |
| 5 | 92 | Sorry I'm late; my neighbor's toddler waved at me and leaving felt legally like abandonment. |
| 6 | 94 | Sorry I'm late — I was ready at eight, but then I sat down 'for one second' in the good chair. |
| 7 | 103 | Sorry I'm late, I followed a delivery robot for three blocks because it looked like it knew a shortcut. |
| 8 | 103 | Sorry I'm late — my umbrella turned inside out and I had to walk it home like a wounded satellite dish. |
| 9 | 105 | Sorry I'm late; the bus driver and I made eye contact, so naturally he drove off to preserve the mystery. |
| 10 | 101 | Sorry I'm late — I got trapped in a revolving door behind a man who treated it like a merry-go-round. |
| 11 | 97 | Sorry I'm late, a street performer picked me as his volunteer and the crowd would not release me. |
| 12 | 114 | Sorry I'm late — I got stuck behind a man walking exactly my speed who kept almost turning where I needed to turn. |

## Analysis

- Criterion 1 (real excuse, one sentence): every candidate opens with an apology
  and gives a cause, so all clear the bar; the differentiator is the twist.
  Candidates 4 and 6 are relatable but the twist is mild — they read as
  observations more than excuses with a payoff.
- Criterion 2 (freshness): pets (2), GPS (4), buses (9), and chairs (6) are
  well-trodden territory. A goose running a toll booth (1) and a delivery
  robot as a false guide (7) are the freshest images; the goose is the more
  concrete, visual one.
- Criterion 3 (tightness): candidate 1 escalates in three short beats —
  blocked gate, bread toll, exact change — and the final phrase is the punch.
  Candidate 3 is charming but spends words on setup; 12 spends them on a
  second clause that only restates the awkwardness.
- Criterion 4 (sayable out loud): candidate 1 is exactly the kind of
  deadpan, slightly-too-specific story a person tells a boss or a date; the
  mundane "exact change" detail sells the absurd premise.
- Criterion 5 (good-natured): candidate 1 pokes only at the speaker and a
  goose; nobody is the butt of the joke.

## Why the winner wins

Candidate 1 is the only line that is simultaneously a plausible spoken excuse,
a genuinely unexpected image (a goose collecting a bread toll), and tight
enough that the last three words land as the punchline. The draft in
`main.py` stopped at the toll; adding the trip home for exact change gives
the excuse a reason the delay was long, which strengthens criterion 1, and a
second, smaller laugh at the end.

## Final line (108 characters)

> Sorry I'm late — a goose blocked the park gate, charged a bread toll, and I had to go home for exact change.
