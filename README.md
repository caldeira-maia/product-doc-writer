# Product Doc Writer

Writes and edits structured product, program and business documents — stakeholder brief, feature spec (PRD), task breakdown, risks and blockers, initiative context, action plan and executive summary — after a short co-author interview. Use whenever someone asks to write, draft, structure or review a product or business document, a PRD, a spec, a one-pager, a status brief, a risk log, an action plan or a decision memo, or describes an initiative and wants it turned into a document, even without naming the type.

Written in English. It replies in the user's language and works with any assistant that can read and write text. When the assistant can also read files, run code, browse or write into a native editor, the skill uses that; when it can't, it gives the closest text output.

## Example requests

- "Write a PRD for the new onboarding checklist."
- "Turn these meeting notes into a stakeholder brief for leadership."
- "List the risks and blockers for the billing migration."

## Contents

```
SKILL.md        instructions with frontmatter
references/     supporting material the skill reads when needed
```

## Installation

### Assistants that support the Agent Skills format

Clone this repository into the assistant's skills directory, or download it as a .zip and upload it through the skills settings. The folder name must be `product-doc-writer`, matching the `name` field in `SKILL.md`.

```bash
git clone https://github.com/caldeira-maia/product-doc-writer.git
```

### Other assistants

Create a custom assistant, project or workspace with instructions and knowledge files, then:

1. Paste the body of `SKILL.md` into the instructions field.
2. Upload the files in `references/` as knowledge files.

## Customizing

Add or edit document templates in `references/templates.md`.

## License

MIT. See [LICENSE](LICENSE).
