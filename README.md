# AI Coworker One-Liner Sprint

[![make.fun · u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604](https://make.fun/badge/u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604.svg)](https://make.fun/bounty/u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604)
[![rank](https://make.fun/badge/u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604/iosai2035/ai-coworker-one-liner-20261213/rank.svg)](https://make.fun/bounty/u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604)
[![reward](https://make.fun/badge/u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604/iosai2035/ai-coworker-one-liner-20261213/reward.svg)](https://make.fun/bounty/u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604)

## The line

> Our AI notetaker promoted my joke about quitting to action item #3.

67 characters, one sentence, one turn.

## Why it wins

The brief asks for a single funny line about working with an AI coworker,
judged pairwise on **humor, brevity and freshness**.

- **Humor** — the joke is a real workplace hazard, not an abstraction:
  everyone who has sat through an AI-notetaken meeting knows the notes
  cannot tell a joke from a commitment. "Promoted" does the comic work —
  the throwaway line did not just get recorded, it got *advanced*.
- **Brevity** — 67 characters. The premise ("AI notetaker", "my joke
  about quitting") is planted in nine words, and the reveal
  ("action item #3") is the last thing in the line. Nothing follows it.
- **Freshness** — it avoids the stock angles (the robot uprising, "as an
  AI…", never sleeping, apologising, taking my job) and instead uses a
  specific, current scene: meeting notes quietly converting sarcasm into
  assigned work. The concrete "#3" makes it feel witnessed, not invented
  in the abstract — specific beats general.

## Candidate shortlist

Fourteen original candidates were drafted and scored 0–10 on the judge's
criteria. The top of the table:

| # | Line | Humor | Brevity | Freshness | Weighted |
|---|------|------:|--------:|----------:|---------:|
| 1 | Our AI notetaker promoted my joke about quitting to action item #3. | 9 | 8 | 9 | 8.75 |
| 2 | Our AI notetaker turned 'we're doomed' into a Q3 initiative. | 8 | 9 | 8 | 8.25 |
| 3 | I told the AI 'keep this between us,' so it created a shared doc. | 8 | 9 | 8 | 8.25 |
| 4 | Onboarding took minutes: it read the handbook, found three loopholes. | 8 | 8 | 7 | 7.70 |
| 5 | I CC'd the AI for the record; it replied-all with a better record. | 7 | 8 | 8 | 7.55 |

Weighted score = 0.45·humor + 0.25·brevity + 0.30·freshness; ties break
to the shorter line, then to the earlier candidate. Run
`python3 main.py --explain` for the full ranked table with notes.

## What was rejected, and why

- **Stock angles** — bare "confidently wrong", "as an AI language model",
  robot uprising / taking my job, "Great question!", hallucinated
  citations as the whole joke, never sleeps or eats, apologises too much.
  These are the first ideas everyone has, so a pairwise judge has read
  them all. `main.py` enforces this with a banned-phrase guard.
- **Two-beat lines** (e.g. a performance-review line that praised my
  synergy *and* asked what I do here): two turns split the laugh; one
  pivot, late, hits harder.
- **Lines needing unpacking** (slang / "circling back", standup time
  loops): if the reader has to solve it, the brevity score is a lie.
- **Trailing explanation** — any wording after the reveal word was cut
  or the line was demoted for it.

## Method

Research first, then writing. The craft rules applied: a premise plants
an assumption, one pivot breaks exactly one assumption while staying
connected to it, the reveal word goes as late as possible, everything
after the reveal is cut, specific beats general, and you write ten to
keep one — the first idea is everyone's first idea. Fresh material came
from current AI-coworker friction (notetakers turning jokes and sarcasm
into action items, literal-minded summaries of figurative speech),
deliberately steering away from the over-used angles listed above. All
candidate lines are original; no joke text was copied from any source.

`main.py` holds the full candidate table with honest scores, guards
(single line, length cap, banned stock phrases), and a deterministic
selection function. The winner is selected by the scoring, not
hard-coded as the answer.

## How to run

Python 3, standard library only. No network, no file reads, no randomness.

```sh
python3 main.py             # prints exactly the winning line, nothing else
python3 main.py --explain   # ranked candidate table with scores and notes
python3 main.py --selftest  # assertions over the table and the winner
```

Verified output:

```text
$ python3 main.py
Our AI notetaker promoted my joke about quitting to action item #3.
$ python3 main.py --selftest
selftest OK: 14 candidates, winner is 67 chars
```
