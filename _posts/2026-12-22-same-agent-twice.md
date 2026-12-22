---
layout: post
title: "Your AI agent went from 75% to 76%. Did it actually improve?"
description: "I analyzed 3,560 public Terminal-Bench attempts to see how much a benchmark score moves by itself, and when an improvement is worth believing."
date: 2026-12-22 21:20:00 +0000
image: /assets/images/same-agent-twice.png
---

*I analyzed 3,560 public Terminal-Bench attempts to see how much a benchmark score moves by itself, and
when an improvement is worth believing.*

You change a prompt, run the benchmark again, and the score goes from 75% to 76%. Is the new
version better?

I wanted to see how often this happens in real benchmark data. The Terminal-Bench 2 leaderboard
publishes the result of every attempt, so I took eight submissions. Each one contains five attempts at
each of 89 tasks: 445 attempts per submission, 3,560 in total.

Below, an *attempt* is one agent working on one task, and a *run* is one attempt at every task.

## The same agent does not agree with itself

First I compared each agent with itself. I drew one attempt per task and called it a run, then drew a
different attempt per task and called it the second run. Same agent, same model, same tasks. How far
apart are the two scores?

![Distribution of the score difference between two runs of the same agent: in 67% of pairs the scores differ by two percentage points or more](/assets/images/same-agent-twice.png)

All eight submissions give a similar answer:

- the scores differ by **2 percentage points or more in 66% to 72%** of the pairs;
- they differ by **5 points or more in 19% to 28%**.

The reason is simple. In each submission, 23 to 34 tasks have mixed results: the agent solves them in
some attempts and fails in others. Every run flips those coins again.

So if you run a benchmark once, change nothing, and run it again, a difference of two points or more is
the normal outcome.

## 445 attempts and still no answer

Now two different agents. [Meta-Harness](https://github.com/stanford-iris-lab/meta-harness-tbench2-artifact)
is built on top of [Terminus-KIRA](https://github.com/krafton-ai/KIRA): before the agent starts, it
collects a snapshot of the environment and adds it to the first prompt. Both submissions use Claude
Opus 4.6. That makes them a good example of the everyday question: is the new version better than the old
one?

<div style="overflow-x: auto" markdown="1">

| Metric | Terminus-KIRA | Meta-Harness | Estimated change | 95% interval | Verdict |
|---|---:|---:|---:|---:|---|
| Success | 74.7% | 76.4% | +1.7 points | −3.5 to +6.9 points | can't tell |
| Cost per attempt | $1.62 | $2.06 | +9.7% | −0.1% to +20% | can't tell |
| Agent time | 761 s | 565 s | −31% | −35% to −27% | shorter |
| Tokens | 1.53M | 2.33M | +27% | +12% to +45% | higher |

</div>

The first two columns are averages over the tasks. For cost, time, and tokens, the estimated change is
that of a *typical* task, so it is not the ratio of the two averages. Average cost grew by 27%, but for a
typical task the estimate is only 9.7%. I come back to this below.

The two scores are the ones that were published. Meta-Harness did better on 16 tasks, worse on 14, and
the same on 59. The results are consistent with a gain of almost seven points and also with a loss of more
than three. If each agent had done only one run, Meta-Harness would have scored *lower* in 26% of the cases.

`can't tell` does not mean that the agents are equal, and it is not a criticism of either of them: five
attempts per task is what the leaderboard asks for. It means that these attempts cannot answer the
question.

They do answer another one. In these submissions Meta-Harness took less time and used more tokens, and
both differences are far outside the noise. One caution: the submissions were made six weeks apart and
called the model through different providers, so the time says something about these submissions, not
only about the agents.

## Five times the budget, not five times the certainty

For this pair, I calculated how large a difference in success must be before a comparison finds it in
about four cases out of five:

| Attempts per task | Attempts per agent | Detectable difference |
|---:|---:|---:|
| 1 | 89 | 12 points |
| 2 | 178 | 10 points |
| 3 | 267 | 8 points |
| 5 | 445 | 7 points |

Five times the budget takes you from 12 points to 7. In the same calculation, even an unlimited number of
attempts stops at about 5. More attempts remove the luck inside a task. They do not remove the fact that
one agent is better on some tasks and worse on others. If you want to know how the agents compare beyond
these 89 tasks, at some point only new tasks help.

And if you only care about these 89? Then the interval is narrower, from −1.9 to +5.2 points. It
still includes zero.

Large differences are another story. In five other pairs from the same data the gap was 8 to 13 points,
and with five attempts per task all five were clear. With one attempt per task, the same check found them
in only 29% to 78% of the draws.

## A few tasks can dominate the average

Average cost went from $1.62 to $2.06 per attempt, which is +27%. Leave out the five tasks where it grew
most, and the increase is 12%. One of them, a task that trains a text classifier, added $8.64 per attempt.

Neither number is wrong. "What will my bill do?" is a question about the average. "Does this agent usually
cost more?" is a question about the typical task.

## Timeouts can quietly distort your token counts

Two of the eight submissions have no token counts at all, and that is easy to notice. Two others are more
dangerous. There, every attempt that hit the time limit lost its count, 36 of 36 in one and 90 of 90 in the
other, while 93% and 98% of the remaining attempts have one.

If you average only the recorded values, you leave out exactly the attempts that ran into the time
limit. I prefer no number to that one.

## What I would do before believing a new score

1. **Give every task several attempts,** in the old version too. Then the data itself shows how much the
   score moves when nothing changes.
2. **Compare task by task,** on the same tasks, and not two totals.
3. **Decide first which improvement matters to you.** One point and ten points need very different budgets.
4. **Plan the comparison and look once.** If you add runs until something shows up, something will.
5. **If you can choose, add tasks before you add attempts.**
6. **Look at what was left out:** failed environments, timeouts, tasks that only one side finished, missing
   costs.
7. **Allow yourself to write "can't tell".**

## Try it on your runs

I maintain [JourneyGraph](https://github.com/GermanGerken/journeygraph), an open-source command-line
tool, and I added this comparison to it for [Harbor](https://github.com/harbor-framework/harbor), the
framework that Terminal-Bench runs on. It reads the `result.json` files of two jobs on your machine and
sends nothing anywhere:

```bash
uvx journeygraph@latest compare jobs/old jobs/new
```

If you run it on your own jobs and something in the output is unclear or looks wrong, please
[tell me](https://github.com/GermanGerken/journeygraph/issues). That is the feedback I need most.

## How I calculated this

- **Attempts.** 36 of the 3,560 attempts have no grade: the environment, the provider, or the verifier
  failed, or the attempt hit the time limit and was not graded. I left them out. In three submissions this leaves one task with a single graded attempt, so the
  comparison with itself uses 88 tasks there. Between Terminus-KIRA and Meta-Harness, three attempts are
  missing.
- **An agent with itself.** The shares are exact, not simulated. For every task I took the chance that two
  different attempts disagree, and combined the tasks into the distribution of the score difference.
- **Two agents.** Attempts are averaged per task, and each task is one paired observation. The intervals are
  95% paired t-intervals over tasks. Cost, time, and tokens use logarithms of the ratios, with a correction
  for their bias.
- **Verdicts.** A change counts only if it holds after Holm's correction for testing several metrics. The
  intervals in the table are not corrected.
- **Detectable difference.** The estimate assumes 80% power and a 5% level for one metric.
- **A check on real data.** I split each submission at random and compared the halves, where nothing can have
  changed. At least one metric was flagged as changed in 4.2% of the splits on average, and in 5.9% for the
  worst submission.

The data is the public
[terminal-bench-2-leaderboard](https://huggingface.co/datasets/harborframework/terminal-bench-2-leaderboard)
set (Apache-2.0, revision `572b261`). The comparison was made with JourneyGraph 0.9.0. The scripts are
[here](https://gist.github.com/GermanGerken/07049c72ef466514cdc7cf8cc5026466).

## Limits

- These are eight submissions to one benchmark, an older version of it, and the tasks are about coding and
  the terminal. Your tasks can be more or less noisy.
- Each submission was made within two days. Runs made weeks apart can differ more, for example when the
  provider changes the model.
