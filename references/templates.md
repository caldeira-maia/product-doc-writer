# Templates for the seven document types

Read only the section for the type you are writing. Text in `[brackets]` is guidance to replace, not to keep. Translate section names into the document's language.

Contents:
1. Stakeholder brief
2. Feature spec (PRD)
3. Task breakdown
4. Risks and blockers
5. Initiative context
6. Action plan
7. Executive summary

---

## 1. Stakeholder brief

Informative, not technical. The reader needs to understand what is happening and why it matters, without knowing how it works inside. Technical detail belongs in a feature spec.

**Extra questions:** if the change affects customers or end users directly (a new version, a platform change, a pricing or process change), ask whether it has already been communicated to them, or whether this brief comes first. That changes how openly the Difficulties section can be written.

```
# Brief: [Title]

**Type:** Informative
**Date:** [Month and year]
**Author:** [Name — role]
**Audience:** [Declared audience]
**Status:** [What is decided and in progress / what is under evaluation, named separately]

---

## Context

[Current state first, with the central numbers when relevant, each with source and date.
Then the problem, tension or change that motivates the document.
End with why now: what makes this the moment to write about it.]

---

## What we are doing

[What is being built or changed, concretely.
If there are several workstreams, give each a ### subsection.]

---

## Why it matters

### For users and customers
[Direct impact on the people who use or buy the product.]

### For the product
[Impact on metrics, capabilities or positioning.]

[Add subsections the audience needs, e.g. "For the business", "For support".]

---

## Difficulties

[Real challenges, not generic ones. Group by nature when useful: product, operational, governance.
If part of the work has already solved its piece while another part is still blocked, say so explicitly.
"There are challenges" must not erase what has already moved.]

---

## What comes next

[Pending decisions, each named as the decision itself, not "we will decide".
Follow-ups in progress, with the owning team named.
Where updates will appear (weekly meeting, planning, a dedicated channel).]
```

Style:
- Open Context with the current state, never with the solution.
- The Status line separates what is decided from what is under evaluation. A brief almost always mixes both; name the boundary.
- Write the impact on users and customers before the impact on the product. Concrete impact comes before institutional impact.
- Difficulties must be specific: "the biggest effort is in training, which is late" beats "there are execution challenges".
- What comes next names decisions and owners, and always ends by telling the reader where they will hear about this again.
- Never describe work that hasn't run with result verbs.

---

## 2. Feature spec (PRD)

Technical and operational. The reader is the team, area or vendor that will execute. They need to know what to build or deliver, why, and what is still open. Executors can be engineering squads, design, operations, marketing, content or external vendors; adapt the labels.

**Extra questions:**
1. Who executes: which teams, squads, areas or vendors?
2. Previous version: is there an earlier version of what is being specified? What changes?
3. Open points: which decisions are still pending and must be explicit instead of assumed?

```
# Feature spec: [Feature or deliverable name]

| Field | Detail |
|---|---|
| Feature | [Name] |
| Type | New / Evolution of existing / Infrastructure |
| Window | [Start date — end date] |
| Owner | [Name] |
| Teams involved | [Teams, areas or vendors] |
| Status | Drafting / In review / Approved |

> [2–3 sentence summary of what this is and what changes.]

---

## Context

[The current problem. What doesn't exist today, what fails, what the team or the user can't do.
Be specific: not "the app doesn't have X", but "the team can't do Y because of Z".]

---

## Goals

[Numbered, measurable goals with action verbs.
E.g. "Increase the completion rate of the weekly review among eligible users."]

---

## Changes from the previous version

[Table: Aspect | Previous version | New version | Owning team | Priority or status.
Omit this section when there is no previous version.]

---

## User flow or process

[Step by step, per scenario.
Use ### for each scenario (e.g. "Scenario A — user already configured X" / "Scenario B — not configured").
Reference design assets by name when available.]

---

## Business rules

[Rules per entity or step (eligibility, limits, deadlines, fallbacks).
Bulleted lists. Precise: numbers, caps, exceptions.]

---

## Requirements by team

[One ### subsection per executing team.
Describe what must be delivered, not how the team should organize its internal work.]

---

## Known dependencies

| Dependency | Description |
|---|---|
| [System or team] | [What depends on it + what must happen first] |

---

## Open points

| # | Item | Owner | Status |
|---|---|---|---|
| 1 | [Pending decision] | [Team] | Pending |
```

Style:
- Context names who feels the problem today and its concrete operational impact.
- Goals are outcomes, not activities: "reduce delivery time", not "implement a new delivery process".
- Flows cover the happy path and the alternative scenarios.
- Business rules carry concrete numbers (caps, deadlines, fallbacks). Without a number, use `[verify: what, with whom]`.
- Open points are never resolved inside the document. They exist to prompt the people who decide.

---

## 3. Task breakdown

An operational breakdown of an initiative into macro tasks and sub-tasks, each with scope, method and deliverable closed enough for someone to pick up and execute without asking back. It supports a schedule but has no calendar dates, only effort in days and a horizon.

Every sub-task is a block with the same fields, without bold or nested lists inside the fields, so the document scans quickly item by item.

**Extra questions:**
1. Organization: by macro task (default, with a horizon table at the end), by horizon, or by sprint? Ask only if the topic suggests something other than the default.
2. Execution window: is there a total deadline (e.g. "4 to 6 weeks"), so you can check whether the total effort fits?

```
# Task breakdown — [initiative name]

[Organization] · [team] · [date] · Owner: [name]

[1–2 sentences on what this document supports, usually an action plan or a schedule.]

Days are working days for one person. Horizon is short, medium or long term.

---

## [Macro task 1]

### [Sub-task 1.1]

Scope: [what this sub-task covers, in one running sentence, no list].

Method: [how it is executed: the criterion, the source, how to compare or calculate].

Deliverable: [what is ready at the end].

Prerequisite: [another sub-task, or "none"].

Days: [number] · Horizon: [short / medium / long term]

### [Sub-task 1.2]

[same fields]

---

## [Macro task 2]

[same structure]

---

## Days per task

| Task | Short term | Medium term | Total |
|---|---|---|---|
| [Macro task 1] | [days] | [days] | [days] |
| Total | [sum] | [sum] | [sum] |

[If there is a window, close with one sentence on whether the total fits. "The plan fits with no slack" is more useful than "the plan is tight".]
```

Style:
- Always the same five fields in the same order: Scope, Method, Deliverable, Prerequisite, Days/Horizon. Don't add a field for one complex sub-task; extra detail goes inside Method.
- Scope and Method are running sentences, not lists.
- Method describes the criterion and the comparison source. It doesn't point out that data is missing; that belongs in Risks and blockers.
- Long-term sub-tasks stay in the document but don't count toward the current window's total. Say so in the final table.
- If an action plan already exists for the same initiative, don't repeat its sprint dates or the justification of each task.

---

## 4. Risks and blockers

Supports an action plan or initiative. It gathers what already blocks execution and what hasn't blocked yet but might. It is the only document in a set that records the state of a data source or dependency (blocked, no arbiter, unconfirmed): the other documents cite the number, this one explains why the number is fragile.

**Extra questions:**
1. Blocked indicators: are there indicators the initiative needs that today have no source, no definition or no single value? If so, they get their own table.
2. Numbers without backing: are there numbers about the topic that appear in some material but don't match any other reliable source? They enter as questions, never as statements.

The fixed definition always opens the document: a blocker is something already blocking: data without a source, denied access, a base whose existence hasn't been confirmed. A risk is something that hasn't blocked yet and might during execution. Every blocker states what it stops in the plan, who unblocks it, and the effect of not unblocking it.

```
# Risks and blockers — [initiative name]

[Organization] · [team] · [date] · Owner: [name]

Supports the [action plan / schedule / initiative]. It gathers what currently prevents or delays execution, and what might.

A blocker is something already blocking: data without a source, denied access, a base whose existence hasn't been confirmed. A risk is something that hasn't blocked yet and might during execution. Every blocker states what it stops in the plan, who unblocks it, and the effect of not unblocking it.

---

## [Blocker group by kind — e.g. "Data without a single source or arbiter"]

| Blocker | What it stops | Who unblocks | Effect if not unblocked |
|---|---|---|---|
| [Blocker] | [Task or step stopped] | [Team or person] | [What stays unanswered] |

[A paragraph on the most complex blocker in the table, if it needs context that doesn't fit in a row.]

### Numbers circulating without backing

[Only if such numbers exist.]

| Number | What other sources record | Question |
|---|---|---|
| [Number] | [What diverges] | [Neutral question, without the answer built in] |

Arbiter: [who settles it].

---

## [Another blocker group — e.g. "Access and bases blocked or unconfirmed"]

[same table structure]

### Indicators with no source, no definition or conflicting values

[Only if applicable.]

| Indicator | Likely source | State |
|---|---|---|
| [Indicator] | [Source] | Conflicting / Missing / Blocked / Partial |

---

## Execution blockers

| Blocker | What it stops | Effect |
|---|---|---|

---

## Risks

What hasn't blocked yet and might during execution.

| Risk | Effect if it happens | What reduces it |
|---|---|---|
```

Style:
- The blocker vs. risk definition always opens the document, even if it feels repetitive. It's what keeps the two kinds of rows apart.
- Data sources are named without inventing an availability state that wasn't confirmed. If the state wasn't checked, `[verify: what, with whom]`.
- "Numbers circulating without backing" never says which number is right. It records the divergence and asks the question that settles it.
- Every blocker ends in an action: who unblocks it. If nobody is known, `[verify: who]`.
- Risks are hypotheses about things that haven't happened. Don't mix them with confirmed blockers.

---

## 5. Initiative context

The opening document of an epic or large initiative. It explains what the initiative is, why it exists now and what it unlocks, without going into operational detail, which lives in the action plan and the task breakdown.

**Extra questions:**
1. Next initiatives: is this work a prerequisite for a named future initiative? That changes "Value created".
2. Known dependencies: are technical dependencies (data access, systems, extracts) and business dependencies (calendar, authorization, third-party availability) already mapped?

```
# Context — [initiative or epic name]

[Organization] · [team] · [date] · Owner: [name]

---

## Overview and goal

### Summary

[What the initiative covers, in one paragraph. Name the workstreams without detailing each.]

### Value created

[Why this matters now. If the initiative is a prerequisite for named future work, say so explicitly:
"the next two epics work on X and need Y, which only exists after this initiative".]

### Problem solved

[What doesn't exist today that this creates, or what is broken that it fixes.
Specific: "there is no single view combining X, Y and Z today" beats "there's a lack of visibility".]

---

## Completion criteria

### What the initiative delivers

[Concrete deliverables. Not the task list: the result each block of work produces.]

### What it unlocks

[What becomes possible afterwards, and for whom: another initiative, another team, another decision cycle.]

---

## Technical and business dependencies

### Technical

[Access to data, systems, extracts, definitions that must exist for the work to move.]

### Business

[Calendar, authorization, third-party availability, alignment between teams.]

[If a Risks and blockers document exists for the same initiative, close by pointing to it instead of repeating each dependency's state.]
```

Style:
- Doesn't list problems, tasks or initiatives in detail. Duplicating creates two versions to maintain.
- "Problem solved" names the concrete gap, not a generic process problem.
- If the initiative is a prerequisite for future work, name that work. That's what gives "Value created" weight without dramatic language.
- Technical and business dependencies stay separate even when they seem to overlap: one is about systems and data, the other about calendars and people.

---

## 6. Action plan

The central document of an initiative: what is being investigated or solved, the initiatives already addressing part of it, the tasks that do the work and the execution window. It is the longest document in a set. The others exist to pull detail out of it so it doesn't bloat.

**Extra questions:**
1. Problems or goals: is the plan organized around problems (pain points to investigate) or around goals of a delivery (such as a launch)? That changes the name and columns of the opening table.
2. Initiatives already in progress: are other teams already addressing part of the problem? They get their own section, without being evaluated or prioritized. The plan records that they exist; it doesn't decide about them.
3. Sample or selection criteria: if the plan involves interviews, visits or a sample of customers, what are the selection criteria and the distribution (in person / remote, regions)?

```
# Action plan — [initiative name]

[Organization] · [team] · [date] · Owner: [name]

[1–2 sentences summarizing what this document contains: problems/goals, initiatives, tasks and window.]

---

## [Problems to investigate / Goals]

| [Problem or goal] | Questions to answer | What to investigate | Tasks |
|---|---|---|---|

---

## Initiatives in progress

| Initiative | State | What it addresses |
|---|---|---|

[Closing sentence: the plan measures the starting point of each problem or goal; it doesn't run these initiatives, which have owners elsewhere.]

---

## Tasks

[One short paragraph per macro task, 1–2 lines, no long justification. Field-by-field detail goes in the task breakdown.]

---

## Sub-tasks

### Short term

| Sub-task | Task |
|---|---|

### Medium term

[same structure]

### Long term

[Sub-tasks that stay in scope but don't consume days in the current window.]

---

## Sequence and window

| Sprint | Period | Active workstreams |
|---|---|---|

| Task | Working days |
|---|---|
| Total | [sum] |

[Closing sentence: whether the total fits the available window, and which levers exist to shorten it if it doesn't.]

---

## Deliverables

| Deliverable | Format |
|---|---|
```

Style:
- Never anticipate the finding. No "expected finding" or "hypothesis" column. The guiding question is neutral and never carries the answer.
- Problems or goals stay at one level, with no sub-list inside the cell. Segment-specific detail goes in "What to investigate".
- In task blocks, write what must be analyzed or done. Don't point out that data is missing or where it might be; that belongs in Risks and blockers.
- Data sources are named only, without availability state or extracted numbers.
- No "out of scope" section and no loose "sources and contacts" section. If needed, those belong in the task breakdown.

---

## 7. Executive summary

For an executive committee, board or budget owner. Institutional tone, the requested decision first, budget and trade-off explicit, alternatives recorded even when discarded. The shortest and most formal of the seven: the reader decides quickly and doesn't follow the reasoning step by step.

**Extra questions:**
1. Decision requested: what exact decision must be made? It has to fit in one sentence.
2. Budget: is money involved? How much, and how certain (estimate, closed, subject to change)?
3. Alternatives: what other options were considered and discarded, and why? The reader needs to see there was a choice.
4. Recommendation: what is the author's position? If they don't have one yet, ask before writing. The skill doesn't decide for them.

```
# Executive summary: [Title]

**Date:** [month/year]
**Owner:** [Name — role]
**Decision requested:** [One objective sentence: what the reader must approve, reject or arbitrate]

---

## Context

[Only what's essential to understand the decision. Two or three paragraphs at most.]

---

## Proposal

[The proposal itself, concretely. Use ### subsections if it has several parts.]

---

## Budget and trade-off

[Amount involved, with its degree of certainty. What is gained and what is given up. Never only the upside.]

---

## Alternatives considered

[Each discarded alternative, with the reason. Include doing nothing when it makes sense.]

---

## Recommendation

[A clear position, with the reason in one sentence.]

---

## Next steps if approved

[What happens right after approval, with dates.]
```

Style:
- The decision requested opens the document, before Context.
- A budget never appears without its degree of certainty. "Estimated" and "closed" lead to different decisions.
- Discarded alternatives appear even when they seem obvious. That shows there was an evaluation, not a single proposal presented as inevitable.
- Institutional tone: passive voice where natural, short sentences, no sales enthusiasm. The document helps someone decide with complete information; it doesn't persuade through tone.
- The recommendation is a position, not a list of pros and cons with no conclusion.
- Frame a problem as an opportunity only if the author already has credibility with that audience. Otherwise give the diagnosis plainly.
