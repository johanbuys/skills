---
name: stretch
description: "Find the limiting assumptions baked into a prompt, then rewrite it to aim higher, go deeper and borrow from other fields. Use when a task feels small, obvious or under-specified, before handing it to an agent, or when the user says stretch, sharpen, reframe or 'be more ambitious'."
---

# Stretch

Most prompts are smaller than the problem behind them. The ceiling is usually not the
model, it's an unexamined belief in the prompt: "this is just a table", "we only have the
summary", "the agent can't check its own work", "that's out of scope". This skill finds
those beliefs, tests them, and rewrites the prompt without them.

The goal is a better task, not a bigger one. Every addition must change what gets built
or how we know it's right. If it doesn't, cut it.

## 0. Ground it

- Read the real material first: the files, code, data, or thread the prompt is about.
  Not a summary of it.
- Restate the ask in one line, in plain words.
- If the ask could be two or three different problems, list them, each with the term
  that names it and the signal that tells it apart. Pick the likeliest and say why.

## 1. Surface the limits

List the 3 to 5 assumptions the prompt quietly makes. Look for:

- **Scope:** what it treats as the whole task.
- **Inputs:** what it assumes is the only data available.
- **Method:** the default approach it implies (a list, a script, a table).
- **Proof:** who or what it assumes will judge the result.
- **Possibility:** what it assumes can't be done, or can't be done by an agent.

Label each one **fact** (true, keep it), **constraint** (real, but chosen; name who owns
it), or **habit** (nobody decided it). Habits are the target. For each habit, say what
the prompt could ask for if it were dropped.

## 2. Altitude: the goal behind the goal

- What happens right after this task is done? Who acts on it?
- What outcome is the task in service of? Could a different task get there better?
- Could the agent own more of the loop: get access to the source, run the thing,
  verify its own fix against something real?

## 3. Depth: work like the best practitioner would

- What would a top expert do here that the prompt doesn't ask for?
- What is the rawest material they would start from, instead of the pre-digested version?
- Which specific methods, tools and models would they reach for?
- What, other than the agent or the user, would show the result is right? (Tests, real
  data, a held-out sample, a benchmark, a second independent method, a user.)

## 4. Range: borrow words and fields

- **Vocabulary:** give 5 to 10 expert terms for what is being built, ranked by how much
  each would change the work. For each: the term, one plain sentence, the part of the
  ask it names, and what it lets you ask an agent for. Only cite a project or paper if
  you have opened it and confirmed it uses the term that way.
- **Neighbors:** name 2 or 3 fields that solved the same shape of problem under other
  names. For each: what carries over, where the analogy breaks, which terms come back.
- **Verbs, not nouns:** rename the deliverable as the activity it really is
  ("a review" becomes "persuade busy people with a causal story and decide under
  uncertainty").
- **Roles:** if useful, pick 2 or 3 roles (skeptic, editor, forensic accountant, short
  seller) and have the agent *do* their work, not imitate their voice.
- **Blind spots:** what the user didn't mention but should care about.

## 5. Raise the bar

Set one target that feels slightly unreasonable, and say why it's reachable (a method,
a tool, a precedent). State the fallback plainly: falling short of a high bar is still
progress. Ambition without permission to miss turns into padding.

## 6. Rewrite the prompt

Write the new prompt so that it:

- States the goal behind the goal, then the task.
- Names the raw inputs, the methods, and the expert vocabulary.
- Says how the result will be checked by something outside the agent.
- Asks the agent to **prototype any choice an experiment can settle**, then recommend
  based on what it observed.
- **Leaves product, taste and priority calls to the human**, listed as open questions.
- Stays lean: no ceremony, no steps that don't change the outcome.

## Output

Keep it short and scannable:

1. **One line:** the restated ask, and which problem you think it is.
2. **Limits broken:** each habit you dropped, one line each.
3. **New words:** the top 3 to 5 terms, one line each.
4. **Rewritten prompt** in a code block, ready to paste.
5. **Your calls:** up to 3 questions only the user can answer.

If the user asks for a quick pass, skip to the rewritten prompt plus one line on what
changed and why.

## Rules

- Deeper, not bigger. Say the cost of any scope you add.
- Don't invent citations. Open every link or cut it.
- Don't overrule a real constraint. Name it and its owner instead.
- No padding. If a section has nothing that changes the work, leave it out.
