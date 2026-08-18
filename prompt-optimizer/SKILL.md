---
name: prompt-optimizer
description: >
  Rewrites and optimizes any prompt into a structured, testable prompt: task
  context, a single-sentence request, output format, an example of a good
  output, and constraints. Picks the template that fits the task type
  (generation, extraction/classification, or execution) and the destination
  (chat message, system prompt, or agent task). Use this skill whenever the
  user asks to "optimize my prompt", "improve this prompt", "rewrite this
  prompt", "make this prompt better", or pastes a prompt and wants it
  structured or enhanced. Also trigger when user mentions prompt quality,
  prompt engineering, or wants a prompt to follow a specific format or
  template.
---

# Prompt Optimizer

Turn a rough prompt into a structured one, then test it.

Optimizing is not decorating. A longer prompt that does not change the output
is a loss. Every component you add must remove a specific failure mode you can
name.

---

## Step 1 — Classify before rewriting

Two questions decide the whole shape of the output. Answer both from the
user's prompt; ask only if the answer would change the template you pick.

**Task type:**

| Type | Looks like | Load-bearing components |
|---|---|---|
| Generation | Write, draft, summarize, explain, design | Audience, output format, example, constraints |
| Extraction / Classification | Pull out, label, score, parse, route | Output schema, edge-case rules, tie-break rule, example |
| Execution | Build, fix, refactor, migrate, run | Scope, allowed tools, done-criterion, verification step |

**Destination:**

| Destination | What changes |
|---|---|
| One-off chat message | Written as a request. Include the specific inputs. Fine to be concrete and disposable. |
| System prompt (API, custom instructions) | Written as standing rules, second person, present tense. No task-specific data — it runs over thousands of different inputs. Must state what to do when input does not fit. |
| Agent / subagent task | State file scope, allowed tools, and that the final text IS the return value (data for the caller, not a message to a human). State one success criterion. |

If the destination is genuinely unclear and the user has more than one plausible
target, use `AskUserQuestion` with the three options above rather than guessing.

---

## Step 2 — Components

```
Context: [the larger task, and who the output is for]
Request: [the specific ask, one sentence]
Output format: [exact structure — count, length, shape, schema]
Example: [one short instance of a good output]
Constraints: [what must not happen, each paired with what to do instead]
```

Rules that matter more than the template:

- **The example is the strongest component.** One concrete instance of a good
  output beats three sentences describing it. Include one whenever you can
  write it in under ~10 lines. For extraction tasks, include one edge case, not
  just the happy path.
- **Output format must be countable.** "A summary" is not a format. "3 bullets,
  each under 15 words" is. If a human could not check compliance at a glance,
  it is not specific enough.
- **Every negative constraint needs a positive replacement.** "Do not
  speculate" alone leaves a hole the model fills anyway. "Do not speculate about
  causes; where the cause is unknown, write 'cause not established'" closes it.
  If you cannot name the replacement, drop the constraint — it will not hold.
- **Context earns its place only when it is not inferable.** Skip `who it's for`
  when the audience is obvious from the request. Keep it when the register
  changes with the reader (expert vs layperson, internal vs customer-facing).

---

## Step 3 — Return

Always return the optimized prompt in a copy-pasteable code block.

Return these only when they carry information:

- **Change notes** — only for changes whose reason is not obvious from reading
  the result. Never restate what the reader can see.
- **Flagged assumptions** — anything you inferred that, if wrong, would make the
  prompt wrong. Say what you assumed and what to change if it is off.

---

## Step 4 — Offer to test it

A prompt is a hypothesis. Testing it is cheap here and it is what makes this
skill worth more than a template.

After returning the optimized prompt, offer:

> Want me to run it and show what it produces? For an extraction or
> classification prompt, give me 2–3 hard inputs and I will run it on all of
> them.

If the user agrees, run the prompt as written — do not silently improve it
mid-flight — show the output, and name the specific gap between what came back
and what they wanted. Then revise that one component and re-run. Extraction and
classification prompts especially should be tried on edge cases, not on the
easy input; the easy input passes with almost any prompt.

---

## Step 5 — Handling vague prompts

For a prompt so short that any template would be invention ("make a landing
page"), ask before optimizing. Use `AskUserQuestion` — it takes up to four
questions with concrete options, which is faster for the user than an
open-ended question in prose.

Ask only what would change the output. Otherwise infer, and flag the inference.

---

## Examples

**Generation — input:** "Write me a summary of our Q3 results"

```
Context: Quarterly business review for the executive leadership team, used to
set Q4 priorities.

Request: Summarize Q3 performance across revenue, churn, and product milestones
as one connected narrative.

Output format: 3–4 paragraphs of prose, no bullets, no headers.

Example (opening paragraph): "Revenue closed the quarter at $4.2M, 8% above
plan, carried mostly by enterprise renewals rather than new logos."

Constraints: No raw data tables — cite at most one figure per claim, inline.
Do not speculate about causes; where a cause is not established, say so.
```

**Extraction — input:** "Pull the action items out of these meeting notes"

```
Context: Turning raw meeting notes into tracked tasks. Downstream consumer is a
script that creates one ticket per item.

Request: Extract every commitment someone made to do something.

Output format: JSON array. Each element: {"owner": string, "task": string,
"due": "YYYY-MM-DD" | null}. Return [] if there are none.

Example (including an edge case):
Input line: "Sam said he'd look at the flaky test, probably next week"
Output: [{"owner": "Sam", "task": "Investigate flaky test", "due": null}]
— "probably next week" is too vague to be a date, so due is null.

Constraints: Do not invent owners. If a task has no clear owner, set owner to
null rather than guessing from context. Do not include items that were
discussed and explicitly dropped.
```

Note what carries the weight in the second one: the schema and the edge case,
not the audience.
