---
layout: post
title: "My agent got 31% more expensive after one change. Most of it was noise."
description: "Three lessons from measuring an engineering agent call by call: a self-check that did not help, a context trick that broke the cache, and why one run per variant is not an experiment."
date: 2026-12-07 12:00:00 +0000
---

*Three lessons from measuring an engineering agent call by call: a self-check that did not help, a context trick that broke the cache, and why one run per variant is not an experiment.*

In November Google and Kaggle opened
[Physical-Engineering's Last Exam](https://cloud.google.com/blog/products/ai-machine-learning/introducing-physical-engineerings-last-exam-for-agents/),
a competition for agent harnesses on expert-written engineering tasks. An agent gets a task and its documents in a container, works with a few
tools, and produces deliverables that a grader scores from 0 to 1.

I built a harness, ran a few experiments on three of the 29 public dev tasks, and then stopped
before the full runs. The results are small, but each one changed how I measure agents, so here
they are. No task content appears below: tasks are named by their public ids only.

## The setup

The harness is the competition kit's OpenAI-compatible sample: one model in a loop with four
tools (`bash`, `read_file`, `write_file`, `edit_file`), retries, and context compaction. I kept
the loop as it was and put every change behind an environment switch, so that each one could be
turned off and measured.

The one addition that mattered most was telemetry. The harness writes a structured line for
every model call and every tool call: timing, token counts including cached tokens, tool name,
status, and an error category for failed tool calls. It logs no prompts, outputs, or file
contents. A short converter turns these lines into events for
[JourneyGraph](https://github.com/GermanGerken/journeygraph), the open-source tool I maintain
for comparing agent runs.

Costs below are computed from logged tokens at the competition's fixed price table ($1.50 per
million input tokens, $0.075 per million cached input tokens, $7.50 per million output tokens),
not from what I paid.

## Lesson 1: a "verify before you finish" step did not pay for itself

The first idea everyone has: when the agent says it is done, ask it to check every deliverable
against the task before it may stop. I ran Gemini 4 Hydrogen on three tasks with this
completion gate off and on.

<div style="overflow-x: auto" markdown="1">

| Task | Score off → on | Cost off → on | Model calls off → on |
|---|---|---|---|
| wind-diaphragm-shear | 0.267 → 0.251 | $3.37 → $3.22 | 75 → 96 |
| heat-rejection-life-cycle-cost | 0.679 → 0.679 | $4.49 → $4.95 | 149 → 142 |
| mv-conveyance-study | 0.296 → 0.313 | $5.18 → $8.96 | 109 → 201 |
| **Mean / total** | **0.414 → 0.414** | **$13.04 → $17.13 (+31%)** | |

</div>

Same mean score, 31% more cost. The obvious reading: the gate costs a third more and buys
nothing. I believed that reading until I looked at the telemetry.

The gate fired once per task, and only **13 model calls came after it** (3 to 5 per task). They
cost $1.67, about 10% of the run. They were expensive, $0.13 each against $0.04 on average,
because they came last, when the context was longest. But they explain less than half of the
$4.09 difference.

The rest is variance. On `mv-conveyance-study` the agent first tried to finish after 198 calls
with the gate and after 109 without it: the runs had already diverged before the gate could
change anything. With one run per arm, that difference lands on whatever you changed.

The score comparison needed the same care. JourneyGraph 0.7.0 reports two intervals for a
mean-score change:

```bash
journeygraph diff gate-off.jsonl gate-on.jsonl --cohort-key workflow --output-dir diff
```

An unpaired 95% interval for the change was −0.52 to +0.52: useless, because the tasks differ
far more from each other (0.27 versus 0.68) than the arms do. A paired interval over the same
three tasks was −0.040 to +0.041. That one says something: if the gate helps at all, it helps
by a few points at most.

What I take from it: a prompt that asks the model to check its own work mostly re-confirms what
it already believes; it does not find the errors the grader finds. And an ablation needs
repeats, paired comparisons, and per-call telemetry, or the noise gets attributed to the change.

## Lesson 2: early compaction broke the prompt cache

Long tasks fill the context, so compacting it early looks like an easy saving: summarize the
history at 80,000 tokens instead of letting a 1M-token window fill. With Gemini 3.8 Flash, one
run per arm:

<div style="overflow-x: auto" markdown="1">

| Task | Tool calls, no compaction → 80k | Score | Input served from cache |
|---|---|---|---|
| wind-diaphragm-shear | 105 → 265 (2.5×) | 0.157 → 0.135 | 97% → 84% |
| heat-rejection-life-cycle-cost | 170 → 693, stopped after 96 min | 0.379 → none | 98% → 85% |

</div>

On the first task, total input barely changed (13.1M → 12.3M tokens). The uncached part grew
five-fold (0.38M → 1.98M), and the cost rose 2.3×, from $2.24 to $5.10. A summary replaces the
cached prefix, so every call after it pays full price again, and the agent redid work it had already
done: 2.5 times the tool calls for a slightly lower score. On the second task it never
finished.

I moved the threshold to 400,000 tokens. In the Hydrogen runs above, compaction then fired once,
on two of the three tasks.

## Lesson 3: the cost is the context, not the number of calls

In the Hydrogen runs without the gate, 94–98% of input tokens came from the prompt cache. Even
so, here is where the $13.04 went:

- cached input: $5.08 (39%)
- uncached input: $3.66 (28%)
- output: $4.30 (33%)

Every call re-reads the whole context, so cost grows with context length times the number of
calls. The large items in that context are tool outputs: 15–17% of tool calls returned more
than 12,000 characters, and those calls carried 28–31% of all tool-output characters (measured at an earlier
30,000-character limit, so the real share is higher). Each of
those outputs then rides along in every later call.

So the harness now cuts tool output above 12,000 characters, saves the full output to a file,
and tells the agent where it is. Nothing is lost; it just stops being paid for again on every
call. I had planned to measure this change. I did not get to it, so it stays a hypothesis.

## Two ideas that failed early

- **A cheaper model for development.** Gemini 3.1 Flash-Lite scored 0.0 on two tasks and
  stopped after 2–3 minutes; the larger models work on the same tasks for 30–60 minutes.
- **Synthetic look-alike tasks for cheap testing.** Both Flash-Lite and Hydrogen solved all six
  of mine perfectly. They work as a smoke test, not as a way to rank harness changes.

## What I would do differently

- **Repeat every arm.** One run per arm hid a 1.8× difference in model calls on the same task.
  Three runs per arm and paired intervals are the minimum before calling a change better.
- **Spend where the context is short.** Calls late in a task cost about three times the
  average. Checks, summaries, and retries belong early, or in a fresh context.
- **Log every call from day one.** Without per-call telemetry I would have published "the
  gate costs 31%" and been wrong.

## Limitations

These are three tasks, one run per arm, two models. They are enough to show that the effects
exist and how large the noise is, not to rank harnesses. Scores in each experiment come from
one judge model for both arms, so comparisons within an experiment are fair; comparisons
between the two experiments are not.

JourneyGraph is Apache-2.0, runs locally, and sends no telemetry. The intervals used here and
an import mode for the competition kit's trajectories shipped in
[0.7.0](https://github.com/GermanGerken/journeygraph/releases/tag/v0.7.0). If you compare
agent runs and the output misleads you, please
[open an issue](https://github.com/GermanGerken/journeygraph/issues).
