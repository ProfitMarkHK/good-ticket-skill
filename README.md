# good-ticket

Standards for well-formed, startable tickets — packaged as a Claude Code skill.

Sibling to `good-pr`: that skill governs
the diff that closes a ticket, this one governs the ticket that opens the work.

## What this is

A skill that makes a ticket possible to pick up without a follow-up question, and possible to
close against criteria written before the work started. It applies to bugs, features, chores,
spikes, and tickets written for an agent to implement.

## Guiding principles

1. **The implementer should never have to ask a question to start.** Every clarification the ticket would trigger in a standup is one the body should already contain.
2. **Done is defined before the work starts, not claimed after it.** Acceptance criteria are falsifiable — a criterion nobody can fail is decoration.
3. **One ticket, one deliverable.** A ticket that delivers two things gets half-done twice.
4. **A ticket is a durable, searchable, widely-readable record.** Unlike a diff, nothing reviews it before it lands.

## What the skill enforces

- **Summary** that states an outcome and is specific enough to be found by search
- **Body sections** (in order): `## Problem`, `## Proposed change`, `## Acceptance criteria`, `## Out of scope`, `## Dependencies`
- **Falsifiable acceptance criteria** — each names a trigger, an observable, and an expected result, and each must survive *"could someone claim this is done while the problem persists?"*
- **Variants walked** — other environments, starting states, each step failing, the end state, and neighbouring work
- **Evidence** that separates what was observed from what was inferred
- **Unhappy-path coverage**, so failure behaviour is defined rather than discovered
- **Sizing** as one tracer bullet — a complete vertical slice, demoable alone, fitting one context window
- **Dependencies** — blockers, external gates, and foreseen breaking changes
- **Pre-flight duplicate search** across open *and* resolved tickets
- **Classification gate** — body and attachments checked before publishing, because a ticket lands with no review step and wide read access
- **A safe Jira write path** — strict schema first, bridge formatting rules applied, raw stored wiki text verified after the write

## Relationship to other skills

| Skill | Role |
|---|---|
| `to-spec` | conversation → spec, upstream of tickets |
| `to-tickets` | spec → a set of vertical slices with blocking edges |
| **`good-ticket`** | the quality bar for each individual ticket |
| `triage` | routing existing tickets through label states |
| `good-pr` | the quality bar for the diff that closes the ticket |

`to-tickets` decomposes; `good-ticket` grades what it produces. The two compose — but none of the
others are required. `good-ticket` states every rule it relies on in full and runs standalone; this
table is where it sits in a workflow, not a dependency list.

## Tooling assumptions

None. The standards are tracker-neutral, and the publishing section works over an MCP Jira server,
a CLI, or raw REST — it names transports as examples and tells you to read the field contract from
whichever one you have rather than hard-coding field names.

Formatting is handled the same way. Instead of depending on a rules document for one particular
bridge, the skill defines a **safe subset** that survives Jira Data Center wiki markup, Jira Cloud
ADF, and any Markdown-to-Jira converter in between — plus a one-off probe to confirm the subset
against your own instance.

### Optional companion

Where a Markdown-to-Jira converter is in the path, its exact quirks are worth capturing once rather
than rediscovering. Where such a ruleset exists it takes precedence over the safe subset, which is
deliberately conservative.

This is an enhancement, not a requirement — nothing in the skill fails without it.

## Usage

Trigger this skill whenever you're drafting, refining, or publishing a ticket. It will:

1. Search for duplicate or overlapping tickets, open and resolved
2. Audit the draft against the self-review checklist
3. Rewrite unfalsifiable acceptance criteria into observable ones
4. Flag sizing problems and propose a split
5. Run the classification gate before anything is published
6. Publish via the correct Jira write path and verify the stored text

See [`SKILL.md`](SKILL.md) for the full definition, examples, and checklist.

## License

[MIT](LICENSE)
