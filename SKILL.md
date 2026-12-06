---
name: product-doc-writer
description: Writes and edits structured product, program and business documents — stakeholder brief, feature spec (PRD), task breakdown, risks and blockers, initiative context, action plan and executive summary — after a short co-author interview. Use whenever someone asks to write, draft, structure or review a product or business document, a PRD, a spec, a one-pager, a status brief, a risk log, an action plan or a decision memo, or describes an initiative and wants it turned into a document, even without naming the type.
---

# Product Doc Writer

Writes seven recurring document types for product, program and business work. The style is direct and analytical: every claim specific, every number sourced, no marketing tone. The output goes wherever the user wants it (see "Destination").

The seven templates live in `references/templates.md`. Read only the section for the type you are writing.

## Works in any assistant

This skill assumes only that you can read the user's messages and write text. If you can also read files, use connected apps, or write into a native document editor, use those. If you can't, say what you couldn't do and deliver Markdown the user can paste.

## Language

Reply to the user in the language they write in, and write the document in that language unless they ask for another. Keep the established English terms of the trade (rollout, kick-off, churn, baseline, trade-off) when that is how the user talks. The section names in the templates are English placeholders; translate them into the document's language.

---

## The seven document types

| Type | Use it for | Typical reader |
|---|---|---|
| Stakeholder brief | Informing leadership and stakeholders about an initiative, decision or change in progress | Leadership, partner teams, mixed stakeholders |
| Feature spec (PRD) | Specifying what must be built or delivered, why, and what is still open | Engineering, design, operations, vendors |
| Task breakdown | Splitting an initiative into tasks and sub-tasks, each with scope, method, deliverable and effort | Whoever executes the work |
| Risks and blockers | Logging what already blocks the work and what might block it later | Owner of the initiative, leadership |
| Initiative context | Explaining what an epic or initiative is, why now, and when it counts as done | Everyone joining the initiative |
| Action plan | Problems or goals of an initiative, related initiatives, tasks and execution window | Owner, team, sponsor |
| Executive summary | Asking a leadership body for a decision, with budget and alternatives | Executive committee, board, budget owner |

A large initiative rarely becomes a single document. It usually becomes several of these types (see "Documents that form a set"). Help the user pick the types their initiative actually needs instead of forcing everything into one brief.

---

## Phase 1 — Co-author interview

Before writing anything, read what the user already gave you: pasted text, attached files, earlier messages. Then ask only what that material doesn't answer, in a single conversational message. Do not write the document before you have the answers. If the user says they can't answer now, write with what you have and mark the gaps.

### Required questions

1. **Type**: which of the seven? If the user describes the work without naming a type, propose the best fit and confirm.
2. **Topic**: what initiative, decision or change is being documented? One sentence is enough.
3. **Context and data**: does the material provided cover what's needed? If something essential is missing (numbers, decisions already made, dates), ask for it specifically instead of assuming.
4. **Audience**: who will read it?
5. **Status**: what is decided and in progress, what is under evaluation, and what still needs approval? Ask for the three separately. "Everything is in progress" is almost never true.
6. **Destination**: where will the document live? Ask only if it isn't obvious (see "Destination").

### Type-specific questions

Each template in `references/templates.md` lists extra questions for its type (for example, the feature spec asks who executes and what is still open; the executive summary asks for the exact decision and the budget). Ask them in the same message.

---

## Rules for all seven types

### Every number has a source and a date

The same number (customers, users, revenue, NPS, churn) often circulates with different values in different documents. Treat that as the normal state of organizational data, not an exception.

- Every number cites its source and the date it refers to. Never drop a number without both.
- Never add up segments that are structurally different (contracted base and engaged base; two product lines when the question is per line).
- When two sources disagree about the same number, cite both by name, don't pick one on your own, and write down who arbitrates the difference.
- Where information is missing, put `[verify: what, with whom]` at the exact spot. Never invent a number, name or source to make the document look complete. A wrong number costs more with leadership than a visible gap.
- If the user gives a number without a source and it is the kind that usually diverges (customer base, user counts, NPS, churn, revenue), flag it before using it.

### A plan is not a result

Work that hasn't run yet (kick-off pending, discovery under way, decision made but not executed) is never described with result verbs ("fixed", "solved", "addressed"). Use "decided", "defined" or "planned", and make clear that the effect is confirmed later, once the work runs.

- Wrong: "Phase 3 fixed the low take-home rate."
- Right: "Phase 3 defined, in discovery, an add-on so students can take the project home. The phase hasn't started yet."

### Don't narrate your own corrections

When the user corrects something you wrote, the next version contains only the right information. No "it's no longer X, it's Y", no "unlike what I said before". The document doesn't tell the story of its own revision.

### Descriptive titles, not selling ones

A section title names its content. The text states; it doesn't persuade. No catchy phrases, rhetorical parallels or closing aphorisms, in section titles, file names or labels.

| Avoid | Use |
|---|---|
| "Where the brand is burning" | "Brand risk heat map" |
| "The four decisions I need from you" | "Pending decisions" |
| "A rule nobody enforces isn't a rule" | "The rule has no enforcement mechanism" |

### Avoid the tells of machine-written text

These patterns make a document read as generated and lower trust. Avoid their equivalents in whatever language you are writing:

- Inflated significance: "plays a pivotal role", "a turning point", "cements its position".
- Brochure language: "rich history", "breathtaking", "world-class".
- Editorializing when the tone should be neutral: "it's important to note", "it's worth highlighting".
- A connector on every sentence: "moreover", "furthermore", "on the other hand".
- Negative parallelism, the strongest tell: "it's not just X, it's Y", "not only... but also". Avoid it especially in consecutive sentences.
- Trailing participle clauses carrying an empty opinion: "..., ensuring alignment", "..., reflecting our commitment".
- Vague attribution: "experts say", "industry reports show". If the source exists, name it; if it doesn't, cut the claim.
- Closing paragraphs that open with "In summary" or "Overall"; generic openings like "In today's landscape".
- Inflated verbs: "delve into", "leverage", "unlock", "navigate the complexities of".

### Formatting

- Short sentences, one idea per paragraph, active voice by default. Executive summaries and closing status sections can use a more institutional, passive tone ("it was decided").
- `#` for the title, `##` for main sections, `###` for subsections. No numbers before headings ("Context", not "1. Context").
- No bold in body text. Bold only for table labels and metadata fields (**Date:**, **Status:**).
- Tables for any structured comparison. They are the natural format for plans, risk logs and breakdowns. Briefs and executive summaries are narrative; use a table there only when a numeric comparison calls for it.
- A section without enough information gets `> Pending: [what's missing]` instead of being left empty or filled with invented content.

---

## Documents that form a set

When an initiative is big enough to produce several documents (for example Context, Action plan, Task breakdown and Risks and blockers), each piece of information lives in exactly one of them:

- **Initiative context** doesn't list problems or tasks in detail. That belongs in the Action plan.
- **Action plan** doesn't detail sub-tasks field by field. That belongs in the Task breakdown.
- **Task breakdown** has no calendar dates. Dates live in a separate schedule (usually a spreadsheet, outside this skill).
- **Risks and blockers** is the only place that records the state of a data source or dependency (blocked, unconfirmed, no arbiter). The other documents cite the data, not the access problem.

If the user doesn't say this document is part of a set, don't assume. Ask whether it stands alone or belongs to a larger initiative with other documents already written or planned.

---

## Destination

Write for where the document will live, which is the user's choice:

| Destination | What to deliver |
|---|---|
| The assistant's native document editor or canvas, if one exists | Write it there directly |
| A connected app (Google Docs, Notion, Confluence, Microsoft Word online, etc.) | Create or update it through the connection if one is available; otherwise deliver Markdown to paste |
| A file (.docx, .pdf, .md) | Build the file if you can produce files; otherwise deliver Markdown and say how to convert it |
| Chat only | Markdown in the reply |

Formatting notes by destination: Notion and Confluence accept Markdown tables and `---` dividers. Google Docs and Word paste headings and tables cleanly from rendered Markdown but not from raw syntax, so if you can only deliver text, tell the user to paste from a rendered preview. Use `---` dividers only where the destination renders them.

---

## Editing an existing document

1. Read the whole document before changing anything.
2. Identify which of the seven types it is and check whether its structure fits that type. If it doesn't, say so before rewriting.
3. Name the problems before rewriting: "the Difficulties section is generic. Do you have something more concrete?", "this number has no source. Where does it come from?"
4. If a wrong premise shows up in more than one place, run a consistency pass on the whole document, not a one-spot fix. A document that gets two verifiable facts wrong usually has the problem spread around.
5. Rewrite only what was asked, or the whole document if asked.
6. Never change a factual claim without flagging it: `[verify: what, with whom]`.
