---
layout: post
title: "I checked my Gemini traces against the API's own token counts. Four things were off."
description: "The same Gemini call, as the SDK reports it and as two OpenTelemetry-based instrumentations record it: cached tokens counted twice, thinking tokens missing from output, and tool-use tokens that vanish or switch sides."
date: 2026-12-12 17:00:00 +0000
---

*The same Gemini call, as the SDK reports it and as two OpenTelemetry-based instrumentations
record it: cached tokens counted twice, thinking tokens missing from output, and tool-use tokens
that vanish or switch sides.*

*Update, 15 December: the thinking-token fix (#2) has been merged into OpenTelemetry, and a fix
for the OpenTelemetry part of #3 is in review. The status lines below are current as of that date.*

If you track what your agent costs, you probably don't read token counts from Google's usage
object. You read them from traces: an instrumentation library turns every model call into a
span with `input_tokens` and `output_tokens`, and a dashboard multiplies them by a price.

I wanted to know how far I could trust those spans for Gemini. So I made real calls, printed
the usage object the SDK returned, and put it next to the span the instrumentation recorded for
the same call. I found four problems. In the worst one, the span reported 52% more input
tokens than the API did.

## The setup

Two instrumentation libraries, both built on OpenTelemetry:

- **OpenInference** (`openinference-instrumentation-google-genai`), used by Arize Phoenix.
- **OpenTelemetry GenAI** (`opentelemetry-instrumentation-google-genai`), the official
  OpenTelemetry instrumentation.

Calls went through the `google-genai` SDK 3.8.0 to two models, `gemini-3.1-flash-lite` and
`gemini-3.8-flash`, on 8 and 9 December 2026. Gemini has two APIs for a model call:
`generate_content`, the long-standing one, and `interactions.create`, the newer stateful one.
Each test exercised one feature that changes the token accounting: an implicitly cached prompt,
thinking, or a server-side tool (`code_execution`).

The check itself is a dozen lines: an in-memory span exporter, one call, then both sets of
numbers side by side.

```python
r = client.interactions.create(model=model, input=prompt, tools=tools)
print("sdk :", r.usage.model_dump(exclude_none=True))
span = exporter.get_finished_spans()[-1]
print("span:", {k: v for k, v in span.attributes.items() if "usage" in k or "token" in k})
```

On `generate_content`, OpenInference's token counts were correct in every case I tried. Everything below is
either on the Interactions path or in the OpenTelemetry instrumentation.

## 1. Cached tokens counted twice

A long prompt, sent for the second time, so part of it came from Gemini's implicit cache.
OpenInference, Interactions API:

| | SDK usage | Span |
|---|---|---|
| Input tokens | 7,901 | **11,981** |
| Of which cached | 4,080 | 4,080 |
| Total tokens | 7,904 | **11,984** |

The span added the cached tokens to the input count, but Gemini's `total_input_tokens` already
includes them. The difference, 4,080, is exactly the cached amount. Implicit caching kicked in
even on the first call with this prompt, so any long or repeated prompt was affected.

This bug had happened before. The same double count on `generate_content` was reported in
[openinference#3013](https://github.com/Arize-ai/openinference/issues/3013) and fixed in April.
The Interactions path was written later and repeated it, and its unit test encoded the same
assumption: a fixture where total = input + cached + output.

**Status:** I fixed it in
[openinference#4640](https://github.com/Arize-ai/openinference/pull/4640). It was released in
`openinference-instrumentation-google-genai` 1.7.1 on 10 December.

## 2. Thinking tokens missing from output

`gemini-3.8-flash`, no tools, a one-line question that made the model think first.
OpenTelemetry GenAI, Interactions API:

<div style="overflow-x: auto" markdown="1">

| | SDK usage | Span |
|---|---|---|
| Input tokens | 17 | 17 |
| Output tokens | 28 | **28** |
| Thought tokens | 222 | 222 (`gen_ai.usage.reasoning.output_tokens`) |
| Total | 267 | |

</div>

The span records the 222 thinking tokens, but in a separate attribute, and leaves them out of
`gen_ai.usage.output_tokens`. The semantic conventions say output tokens SHOULD include
reasoning tokens. If your dashboard prices `output_tokens`, this call shows 28 output tokens
when the model produced 250. Thinking tokens are billed as output, so most of this call's
output cost is invisible.

The same instrumentation already does the right thing on `generate_content`: there, the same
model reported 184 output tokens on the span, 24 of answer plus 160 of thinking. Only the
Interactions path reads `total_output_tokens` alone.

**Status:** reported in
[opentelemetry-python-genai#1241](https://github.com/open-telemetry/opentelemetry-python-genai/issues/1241);
my fix, [opentelemetry-python-genai#1243](https://github.com/open-telemetry/opentelemetry-python-genai/pull/1243),
was merged on 15 December and will ship in the next release.

## 3. Tool-use tokens: missing, or on the wrong side

With a server-side tool such as `code_execution`, Gemini runs code and feeds the result back
to the model. Those tokens are reported separately: `tool_use_prompt_token_count` on
`generate_content`, `total_tool_use_tokens` on Interactions. Google's documentation describes
them as tokens present in tool-use prompts, that is, input the model reads.

OpenTelemetry GenAI, `gemini-3.1-flash-lite`, one call per API:

<div style="overflow-x: auto" markdown="1">

| | `generate_content` | `interactions.create` |
|---|---|---|
| SDK: input / output / tool-use / total | 14 / 327 / 420 / 761 | 14 / 326 / 420 / 760 |
| Span: input / output | 14 / 327 | 14 / 326 |

</div>

Neither field is read anywhere in the instrumentation. On these calls 420 of 761 tokens, 55%,
were not on the span at all.

OpenInference does count them, but not consistently. On a similar `code_execution` call:

<div style="overflow-x: auto" markdown="1">

| | `generate_content` span | `interactions.create` span |
|---|---|---|
| Prompt | 434 (14 + 420 tool-use) | 14 |
| Completion | 341 | 726 (320 + 406 tool-use) |

</div>

The same kind of token is input on one API and output on the other. A test in the code base
names the Interactions behaviour as intended, so this is a design question rather than an
obvious bug, and the answer matters for cost: output tokens usually cost several times more
than input tokens.

**Status:** OpenTelemetry: reported in
[opentelemetry-python-genai#1242](https://github.com/open-telemetry/opentelemetry-python-genai/issues/1242);
another contributor's fix, [opentelemetry-python-genai#1244](https://github.com/open-telemetry/opentelemetry-python-genai/pull/1244),
is in review. OpenInference: not changed; I
plan to ask the maintainers which side they want before sending anything.

## 4. Thinking tokens with no breakdown

A smaller gap. On `generate_content`, OpenInference records thinking tokens as
`llm.token_count.completion_details.reasoning` (272 on one call). On Interactions it did not,
although `total_thought_tokens` (237 on the same kind of call) was right there. The completion
total was correct, so costs were fine, but you could not see how much of the output was
thinking.

**Status:** fix open in
[openinference#4659](https://github.com/Arize-ai/openinference/pull/4659).

## Why this keeps happening

None of these is a careless bug. Each comes from the same thing: Gemini's usage fields don't
mean the same thing across its two APIs, and each instrumentation has to translate them into
one schema.

<div style="overflow-x: auto" markdown="1">

| Question | `generate_content` | `interactions.create` |
|---|---|---|
| Does the input count include cached tokens? | Yes (`prompt_token_count`) | Yes (`total_input_tokens`) |
| Does the output count include thinking? | No (`candidates_token_count`) | No (`total_output_tokens`) |
| Where are tool-use tokens? | `tool_use_prompt_token_count` | `total_tool_use_tokens` |
| What adds up to the total? | input + output + thinking + tool-use | input + output + thinking + tool-use |

</div>

Every row is a place where a reasonable reading of a field name gives the wrong sum. "Total
input" sounds like it excludes the cache, so code adds the cache. "Output" sounds like
everything the model generated, so code leaves thinking out. A newer API arrives with new
names, the translation is written again, and an old bug comes back.

## Check your own traces

You don't need to read instrumentation code to find this. One call per feature you use is
enough:

1. Make one call each with caching, thinking, and any server-side tool you rely on.
2. Print the SDK's usage object and the span's token attributes for the same call.
3. Check one identity: the span's input + output should match the API's total. If a separate
   reasoning or tool-use attribute is needed to make the sum work, find out whether your cost
   dashboard reads it.

It takes ten minutes, and it tells you whether the cost numbers you show your team are
measured or translated.

## Limits

These are a handful of calls on two models and one SDK version, in December 2026. The
differences are exact, not statistical, but which ones show up depends on the model and the
tool: a `google_search` call on `gemini-3.1-flash-lite` reported no tool-use tokens at all.
Instrumentations change quickly; by 15 December every issue above except the OpenInference
side of #3 was fixed or had a fix in review. Check the version you run rather than taking these tables as current.

I maintain [JourneyGraph](https://github.com/GermanGerken/journeygraph), an open-source tool
that compares agent runs from their traces, which is why token counts on spans matter to me:
a cost comparison between two agent versions is only as good as the counts underneath it.
