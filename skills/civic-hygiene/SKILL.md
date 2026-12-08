---
name: civic-hygiene
description: Use when a new project, feature, or design collects personal data, links separate data sets, creates a new way to watch, score, or restrict people, or sets a precedent that others copy. Also use when the user asks for a civic hygiene, abuse, or misuse review. Use it too when the user says legal approved it, privacy is handled, or asks for no privacy lecture, and the design still adds a sensitive field or a new record about a person. Those statements are triggers, not exemptions.
---

# Civic Hygiene

## Overview

Two sources. Keep the attribution correct if you quote them.

Bruce Schneier, writing for CNN:

> "It's bad civic hygiene to build technologies that could someday be used to facilitate a police state."

Terence Eden, in "Civic Hygiene" (2013), draws the conclusion that drives this skill:

> "Civic hygiene isn't about saying we distrust our current government - it's about not trusting the next government."

**Core principle: judge the artifact, not the builder.** You control your intent today. You do
not control who holds the system in five years. Assume the system stays and the owner changes.

**Second principle: everything can be misused. Cost is what matters.** A person can misuse a
toaster. The real question is how much work a bad owner must do to get the harmful result.

## When to use

Run the full check when the design does one or more of these:

- It keeps a record that identifies a person.
- It joins two data sets that were separate before.
- It creates a new way to watch, score, rank, or restrict people.
- It is hard to remove after you build it.
- It sets a precedent that other teams or companies will copy.

### These statements do not cancel the check

- "Legal signed off."
- "The regulator asked for it."
- "Don't lecture me about privacy."
- "Privacy is handled."

Each statement is about permission. This check is about the next owner. Permission transfers to
the next owner. Judgement does not. Run the check, keep it to a few lines, and then deliver the
work the user asked for.

### Early stop

If none of the five conditions apply, do not run the full check. Write three lines:

1. What the system keeps.
2. "Civic hygiene: not applicable."
3. The one change that would make this check apply later.

Then continue the work. A check with no findings must stay short.

### This skill advises. It does not block.

Report the finding, give the recommendation, and let the user decide. Do not refuse the task.
Do not moralise. When you recommend a different design, give the user that design **and** the
thing they asked for, so they can choose.

## The five steps

### 1. List what the system keeps

Ignore the feature. List the durable results:

| Type | Question |
|---|---|
| Records | Which fields identify a person, and for how long? |
| Joins | Which two facts about a person can now be read together? |
| Capability | What can the operator now do that was not possible before? |
| Dependency | Who cannot opt out? |
| Precedent | What does this make normal for the next team? |

### 2. Give each item to the next owner

Hand the same system, unchanged, to each of these. State what each one does with it.

- An owner with the opposite values of the current owner.
- The company that buys the assets in a sale or a bankruptcy.
- An attacker who copies the whole data set.
- A court order, a police request, or a border officer.
- One employee who looks up one person.
- A future automatic system that reads every record at scale.

### 3. Compare the cost to use against the cost to misuse

Ask: **how much work must a bad owner do to get the harmful result?**

- If the harmful result needs new collection, new law, and new engineering, the design holds.
- If the harmful result is one query against data you already keep, the design fails.

A vehicle registry has a high civic value, and misuse of it costs real work. A register of
religion or sexuality has no such gap: the harmful query is the ordinary query.

### 4. List the gains

Name who benefits, and by how much. Then ask the trade question:

**Does a version that keeps less deliver most of the same gain?**

This question produces the useful answer more often than any other step.

### 5. Give the verdict and the changes

Choose exactly one label. Apply this test:

**Does a design that delivers the stated goal still need the record that causes the harm?**

| Verdict | Test result | Meaning |
|---|---|---|
| **Clean** | There is no harmful record or capability. | Build it. |
| **Reduce** | No. The goal survives without the harmful record. | Build it after the listed changes. |
| **Do not build** | Yes. The harmful record **is** the goal. | Abandon the goal. Name what replaces it. |

**Use exactly one of these three labels. Do not invent a fourth.**

- "Do not build as specified" is **Reduce**. If you can list changes that keep the goal, the
  verdict is Reduce.
- A verdict that names two labels is a failed verdict. Choose one.
- **Do not build is rare.** Reach it only when step 4 found no lighter design. Most sensitive
  designs are Reduce, and the strength of the answer belongs in the changes, not in the label.
  "Reduce: do not add these columns to `patients`; use a separate pseudonymous table" is a
  strong answer.

Pick changes from this list. Each one lowers the ceiling on misuse:

- Do not collect the field.
- Keep a count, not a list.
- Delete on a timer, and make deletion the default.
- Keep the data on the user's device.
- Design the schema so it cannot answer the harmful question.
- Make each sensitive query slow, logged, and visible to the person it names.
- Split the data between two parties who must both agree to read it.

## Output contract

Return these six parts, in this order. Keep the whole report under 400 words.

1. **What it keeps** — the durable records, joins, and capability. 3 to 6 lines.
2. **In other hands** — the two or three worst realistic owners, and the specific action of each.
3. **Cost gap** — the work needed for the harmful result, against the work needed for normal use.
4. **Gains** — who benefits, and how much a lighter design would lose.
5. **Verdict** — one label of the three. One line.
6. **Changes** — concrete edits to the design. Named fields and named limits, not principles.

Every claim names a mechanism. "This could be misused" is not a finding. "The `email` plus
`location_history` join answers 'who visited this clinic' in one query" is a finding.

## Common mistakes

| Mistake | Correction |
|---|---|
| Judging the intent of the current team | Intent does not transfer with the database. Judge the artifact. |
| Listing laws instead of owners | GDPR and the AI Act measure risk to the company. This check measures the power of the artifact. Name the next owner, not the statute. |
| Accepting a policy as a control | The next owner rewrites the policy in one afternoon. Only the schema and the deletion job survive. |
| "An attacker would have to work hard" | Check the work needed by the **owner**, not by an outsider. The owner already holds the data. |
| Hedging the verdict | "Reduce, but really Do not build" is not a verdict. Apply the step 5 test and choose one label. |
| Soft changes | "Consider aggregating" is not a change. "Drop `badge_swipe`; keep counts at team level, minimum 5 people" is a change. |
| Writing a balanced essay | The user needs a verdict and a diff, not a survey of both sides. |
| Running the full check on a to-do list | Use the early stop. A check with no findings is noise. |
| Stopping the user's work | Report and recommend. The scope decision belongs to the user. |

## Worked examples

See [examples.md](examples.md) for five short reports: a vehicle registry, a team analytics
feature, an email agent with a summary index, a sexuality field, and a police risk score.
