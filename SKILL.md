---
name: good-ticket
description: Standards for well-formed, startable tickets. Use when creating, drafting, or refining a ticket, issue, user story, or acceptance criteria — or before publishing one to an issue tracker. Ensures falsifiable acceptance criteria, one deliverable per ticket, and a safe tracker write path.
version: "1.2"
license: MIT
---

# Good Ticket — Standards for Well-Formed, Startable Tickets

This skill ensures every ticket opened can be picked up without a follow-up question and closed
against criteria written before the work started. It applies to every ticket — bugs, features,
chores, spikes, and tickets written for an agent to implement.

Sibling to `good-pr`: that skill governs the diff that closes a ticket, this one governs the
ticket that opens the work. The comparisons drawn to it throughout are for lineage — each rule is
stated in full here, so nothing depends on `good-pr` being installed.

**No specific tooling is assumed.** The standards are tracker-neutral; the publishing section names
transports as examples and works over an MCP server, a CLI, or raw REST.

## Guiding Principles

1. **The implementer should never have to ask a question to start.**
   Every clarification the ticket would trigger in a standup is a clarification the body should
   already contain.
2. **Done is defined before the work starts, not claimed after it.** Acceptance criteria are
   **falsifiable** — each one can be shown to fail. A criterion nobody can fail is decoration.
3. **One ticket, one deliverable.** A ticket that delivers two things gets half-done twice.
4. **A ticket is a durable, searchable, widely-readable record.** Unlike a diff, nothing reviews
   it before it lands, and project-level read access is usually far wider than repo access.

---

## The Ticket Checklist

### 1. Summary — One Outcome, Searchable

```
<area>: <the change, as an outcome>
```

- States what will be **different afterwards**, not which area is involved
- Reads as a specific claim, so a duplicate search can actually find it
- Fits a board card — roughly ≤80 characters
- Bug summaries name the **wrong behaviour**, not the component

| Instead of | Write |
|---|---|
| `Proxy token issue` | `proxy: token renewal fails silently after 401, leaving stale session` |
| `Improve groups page` | `groups: split application and security groups into separate views` |
| `Investigate slowness` | `m365: membership list takes over 40s for tenants above 5k users` |

The area prefix mirrors `good-pr`'s conventional-commit `scope`, so a ticket and the PR that
closes it are searchable by the same word.

### 2. Body Sections — Every Ticket

Five sections, in order: `## Problem`, `## Proposed change`, `## Acceptance criteria`,
`## Out of scope`, `## Dependencies`. The first four map onto `good-pr`'s four, one rung earlier in
the lifecycle; the fifth is specified in §5 below.

#### `## Problem`

What is broken, missing, or slower than it should be — in observable terms:

- What behaviour is wrong, and what was expected instead?
- **Who** hits it, how often, and what they do about it today.
- Evidence: error text, a reproduction sequence, timings, affected versions.
- For a regression: when it last worked, and what changed.

**Minimum bar:** a reader who has never seen the system can restate the problem.

**Report the cause's whole effect, not only the symptom you noticed.** Once you know the cause, ask
what else it holds up or breaks, and check. "The folder list shows no progress while it downloads"
is a true report of a missing indicator; the same blocking read was also stalling every other
account, which was the more serious bug and needed its own ticket. If the wider effect is a separate
deliverable, file it as a sibling.

**Separate what you observed from what you inferred.** Say which behaviour you reproduced, on which
version, and which parts come from reading code. A code reference is useful evidence for a cause:
name the function and pin it to a commit so it still resolves later.

For a feature rather than a defect, the problem is the unmet need. `As an <actor> I want <x> so
that <y>` is a fine shape when the actor is genuinely load-bearing — but the `so that` clause is
the part that earns its place. Drop the ceremony and write plain prose if the actor is obvious.

#### `## Proposed change`

The intended approach, and why this one:

- The mechanism, at the level of behaviour and data flow — not a file-by-file plan.
- Alternatives considered and rejected, with the reason.
- Any constraint or invariant the implementer must preserve.

**When the approach is genuinely open**, say so explicitly:
`Approach open — implementer's call. Constraints: must not change the public API.` An empty
section reads as an oversight; a stated open question reads as a decision.

**When someone else owns the code** — an upstream project, a vendor, another team — the approach is
theirs. Default to `Approach open`, plus the constraints a fix must respect. Leave out offers of a
patch, a prototype, or a pull request, and descriptions of how your own version works, unless the
user asks for them. What you learned from building one still belongs in the ticket, as constraints
and criteria: "a retry must not send the message again", not "my patch keeps a separate table".

**Never leave file paths or line numbers here** as the primary description — they go stale before
the ticket is picked up. Name the behaviour; let the implementer find the code. A path as a
*starting hint* is fine, marked as such.

#### `## Acceptance criteria`

See the falsifiability rules below — this is the section that makes or breaks the ticket.

#### `## Out of scope`

State explicitly what this ticket does **not** cover. Direct port of `good-pr`'s
`What Does Not Change`, doing the same job one stage earlier: it stops scope creep before code
exists, and it stops reviewers rejecting the PR for something that was never asked for.

- Adjacent bugs deliberately left alone? Say so, and link their tickets.
- Refactoring the implementer will be tempted by? Rule it in or out now.
- Follow-on work this enables but does not do? Name it.

For a narrow ticket: `N/A — single behaviour change, no adjacent work.` is acceptable.

### 3. Falsifiable Acceptance Criteria

The heir to `good-pr`'s regression-test rule. There, evidence is a test that **fails before the
fix and passes after**. A ticket predates the code, so the criterion carries that burden: it must
describe an observation that would **fail today** and **pass when the work is done**.

Apply this test to every criterion:

> **Could a reasonable implementer claim this is done while the problem still exists?**

If yes, it is not falsifiable. Rewrite it.

| Not falsifiable | Falsifiable |
|---|---|
| Login works | Submitting a valid credential pair returns 200 and sets a session cookie; an invalid pair returns 401 and sets no cookie |
| Sync is reliable | A sync interrupted mid-batch resumes from the last committed record, with no duplicate rows |
| Performance is improved | Membership list for a 5k-user tenant renders in under 5s, measured from request to first paint |
| Errors are handled | A 401 from the token endpoint triggers exactly one renewal attempt; a second 401 surfaces a visible error and stops |
| The UI looks better | Group rows show name, type, and member count; the type column filters to Application or Security |

Each criterion names three things: **the trigger**, **the observable**, and **the expected
result**. Missing any one of the three is what makes a criterion unfalsifiable.

Then apply a second test to the set as a whole:

> **If every criterion here went green, could the problem still be present?**

A set of individually sharp criteria can still miss the problem — most often when the criteria
describe only the path named in the original report while sibling call sites stay broken. This is
`good-pr`'s root-cause rule seen from the ticket side: find every path that routes through the
defect and make at least one criterion bind each. Under-coverage is the more expensive failure,
because everything passes and the ticket closes.

**Walk the variants before settling the set.** The reported case is one point in a wider space. Go
through this list and give each variant that applies a criterion, or a line in `## Out of scope`:

- **Environments:** other providers, platforms, or configurations that reach the same code, and
  mixed setups that combine two of them. State an exemption by the condition that makes it true, not
  by a name: "skip when the sending service files its own copy *in this same mailbox*" survives a
  mixed setup, "skip for host X" does not.
- **Starting states:** empty, already done, already partly done, missing or renamed target,
  read-only or permission withheld, and data left behind by the old behaviour.
- **Each step failing:** a lookup that fails is not a lookup that found nothing. Cover refused for
  good, refused for now (rate limits), unreachable, and an answer that was lost after the work was done.
- **The end state:** when the recorded status changes, what clears when the work stops, fails, or the
  user moves on, and what the user is told.
- **Neighbours:** what must keep working, and at what pace, while this runs or retries.

Don't pad: a variant that cannot occur needs no line, and a variant asks for correct behaviour, not for
new features nobody requested. Merge criteria that one check would settle. If you have not checked
whether a variant occurs, say so in the ticket instead of guessing.

**Leave no loose ends.** A "known limits" note or a list of questions hands undecided behaviour to the
implementer. Turn each one into a criterion, an `## Out of scope` line, or a sibling ticket. Put a
question under `## Dependencies` only when work cannot start without the answer, and name who owes it.

`Given / When / Then` is a useful shape when a criterion needs precondition, action, and outcome
spelled apart. Use it where it helps and plain sentences where it does not — the falsifiability
test is the requirement, the format is not.

**Cover the unhappy path.** Criteria that only describe success leave the failure behaviour
undefined, and undefined failure behaviour is where the next ticket comes from. Include at least
one criterion for what happens when the input is invalid, the dependency is down, or the state is
already what the change would set it to.

**Non-functional criteria count too** when they are the point of the ticket: a latency budget, a
permission boundary, a rollback path. Give them numbers.

**When a criterion genuinely cannot be observed** — a race condition, a rare production-only
condition — state that plainly and name the manual verification that substitutes for it. `good-pr`
allows the same escape hatch for untestable regressions; use the same discipline: explain why, and
say what will be done instead.

**When the number is merely unmeasured rather than unmeasurable** — "it's slow", with no timing,
no scale, no baseline — that escape hatch does not apply. Do not invent a target to make the
ticket pass, and do not publish the adjective: that just moves the measurement onto the
implementer and guarantees the standup question this skill exists to prevent. Hold the ticket and
name the measurement it needs — a timing at a stated scale, plus the same measurement on a
known-good baseline. With those two numbers the ticket writes itself.

**For a spike, the deliverable is a finding, so the criteria bind the investigation instead of the
outcome:** the question it must answer, the artefact it produces, and the time budget after which
it stops and reports what it has. `Decide whether X is viable` is not a criterion;
`a written recommendation on X with the measurements behind it, or a statement of what blocked
measurement, within two days` is.

### 4. Sizing — One Tracer Bullet

A good ticket is a **tracer bullet**: one narrow but complete **vertical slice** through every
layer it touches, demoable on its own, sized to fit a single fresh context window.

Split when any of these appear:

- The summary needs an "and" to be accurate
- Criteria span subsystems with no shared reason to change together
- Criteria cannot all go green in one pass — some depend on others landing first
- The work is a **wide refactor** whose blast radius fans across the codebase

Wide refactors are the standing exception: sequence them expand → migrate in batches → contract,
one ticket per stage, rather than forcing them into a single slice.

**When you split, give each child its own Problem and evidence** rather than one ticket owning the
context and the others pointing at it — a sibling that cannot be read alone is not startable, which
was the point of splitting. Reserve `Blocked by` for genuine ordering; two independent slices of one
report are siblings, not a chain, so cross-reference them as related and say in each `## Out of
scope` which sibling covers the rest.

Where a fuller decomposition is wanted — a whole plan into a dependency-ordered set — that is a
separate job, handled by a decomposition skill such as `to-tickets` where one is installed. This
skill grades individual tickets, however they were arrived at.

### 5. `## Dependencies`

List what gates this ticket:

- **Blocked by** — tickets that must land first. Use the tracker's native link type where it has
  one, so the board reflects it.
- **External gates** — an access request, a vendor change, a decision someone owes you. Name the
  person or team, or the gate will be discovered on the day the ticket is picked up.
- **Breaking change** — if closing this ticket changes a public API, config schema, or CLI
  surface, flag it here so it can be sequenced and communicated. The PR will need a
  `## Breaking Changes` section; this is where that is foreseen.

`None — can start immediately.` is a valid and valuable answer. It marks the ticket grabbable.

---

## Pre-Flight — Duplicate and Overlap Search

Duplicate tickets split discussion across two records and waste the second implementer's time.
Search before creating.

Search **both open and resolved** — a resolved ticket may hold the reason the behaviour is
deliberate, which is the fastest possible close. Search by symptom vocabulary rather than by your
own summary wording; the existing ticket will not be phrased the way you would phrase it.

On Jira, run a JQL text search across the project, scoped by area rather than by status:

```
project = <KEY> AND text ~ "token renewal" ORDER BY updated DESC
```

**Search the code and the log too, not only the tracker.** The cheapest possible outcome is
discovering the behaviour was deliberately changed, or already half-fixed, in a recent commit — and
no tracker query will surface that. Grep the area and skim `git log` for the subsystem named in the
summary. A ticket that lands citing the commit that caused it starts several hours ahead.

**On a hit:**

- Genuinely the same → comment on the existing ticket with the new evidence instead of creating.
- Overlapping but distinct → create, and link the relation explicitly so neither gets worked twice.
- Resolved but the behaviour is back → create a new ticket linked to the old one, and name what
  regressed. Reopening loses the original resolution history.

---

## Classification Gate — Before Publishing

Tickets attract exactly the material that must not be pasted into them: stack traces carrying
hostnames, config dumps carrying secrets, screenshots carrying live data, repro steps naming a
real participant. A ticket is durable, full-text searchable, and readable by everyone with project
access — a wider audience than the repo, with no review step before it lands.

Before publishing, check the body **and every attachment** against whatever data classification
policy governs the work. If the project or organisation has one, it is authoritative and overrides
the generic list below; if it does not, treat the list as the floor. Watch for:

- IP addresses, hostnames, internal URLs, or topology detail
- Credentials, tokens, API keys, connection strings — including inside a pasted log
- Named participants or clients, PII, KYC or payment detail
- Screenshots showing live data rather than a test tenant
- Aggregate figures that identify a single participant by combination

Replace with a placeholder that keeps the ticket useful — `<internal-host>`, `<participant-A>`,
a documentation-range address — rather than deleting the evidence and leaving the problem
unreproducible.

If the material cannot be sanitised without destroying the ticket, stop and escalate by whatever
route the governing policy specifies rather than publishing a redacted-but-still-sensitive version.
This gate has three outcomes, not two: clear, sanitised-and-clear, or **held**.

**Sanitise at intake, not only at publish.** A pasted log carries its hostnames into the drafting
conversation, any handoff note, and any summary written from it — publish-time redaction is the last
chance, not the first. Substitute placeholders as soon as the evidence arrives. If the raw draft was
already pasted into a live ticket before this ran, say so: the description needs editing, and the
values need routing per the protocol rather than treating the edit as sufficient.

---

## Publishing to Jira

Two hazards, whatever you connect with: the field contract is stricter than it looks, and the text
may be rewritten on the way in.

### Know your transport before you compose

Publishing happens over whatever is available — an MCP Jira server, a CLI, or raw REST. The
requirements below are the same for all three; only the mechanics differ, and so do the failure
modes:

| Transport | Field contract from | Text handling |
|---|---|---|
| MCP Jira server | the tool's declared input schema | often a Markdown-to-Jira converter in the path — the risky case |
| CLI (`jira`, Atlassian `acli`, …) | `--help` and the tool's field flags | usually passes text through; check whether it converts |
| REST (`curl`) | `GET /rest/api/2/issue/createmeta` | passes exactly what you send — you own the markup |

**Establish which one you are on before composing the body**, because the formatting rules below
depend on whether a converter sits between you and Jira. Do not assume a tool exists — if no MCP
server is configured, REST with a token is always available.

### The write path

1. **Get the field contract; do not guess it.** Ask the transport what it accepts — a tool's input
   schema, `createmeta`, or `--help`. Strict validators reject an unknown key even when it is set
   to null, so a guessed field name fails the whole call rather than being ignored.
2. **Expect non-core fields to live somewhere unobvious.** Priority, labels, components, and custom
   fields are routinely not top-level arguments. On some MCP servers they go through a single
   nested or JSON-string parameter; over REST they sit inside `fields`, with custom fields as
   opaque `customfield_NNNNN` keys. When a call is rejected, diff the named field against the
   contract from step 1 rather than trying variations.
3. **Build up.** Make a minimal valid call first — project, issue type, summary — then add fields
   one at a time. This localises a rejection to the field that caused it.
4. **Write to the safe subset** (below), and if a converter is in the path, to its documented rules.
5. **Verify what the reader gets, not what you sent.** Read the issue back on both the stored and
   the rendered surface — see the three-surface table below, which also says which responses to
   distrust. Confirm no heading appeared where a numbered list was meant, no stray brace escaped a
   monospace span, and no paired `+` or `??` marker was swallowed. A storage check alone passes on
   two of those three faults.

### Formatting: write to the safe subset

**Which syntax is safe depends on the transport, and the two answers are nearly opposite.** Measured
against Jira Data Center: an MCP bridge with a Markdown-to-Jira converter expects **Markdown** and
rewrites it; raw REST stores **byte-exact** and expects **Jira wiki markup**. So the same input
succeeds on one path and fails on the other:

| Sent | Via converting bridge | Via raw REST |
|---|---|---|
| `1. alpha` | real ordered list ✓ | literal "1. alpha" ✗ |
| `# alpha` | becomes an `h1.` heading ✗ | real ordered list ✓ |
| `**bold**` | real Jira bold ✓ | literal asterisks ✗ |
| `*bold*` | italic — meaning silently changed ✗ | real Jira bold ✓ |
| ` ```fence``` ` | real `{code}` block ✓ | literal backticks ✗ |

Guessing the transport is therefore worse than useless. If you know it, write that dialect. If you
do not, or the body may be reused across both, write the intersection — the constructs that mean the
same thing either way, because Jira wiki **block** syntax passes through a Markdown converter
untouched while Markdown does not survive REST:

- **Headings as `h2.` / `h3.`** — native to Jira, passes through a converter unchanged.
- **Tables as `||Col A||Col B||`** — same, and the reliable substitute for an ordered list.
- **Code blocks as `{code}`…`{code}`** — the total safe harbour; contents arrive byte-exact on
  every path, and the escape hatch for anything that must not be touched.
- **Monospace as `{{identifier}}`** — works on both. Use it for every identifier containing `_`:
  bare underscores render correctly on the paths measured here, but wrapping removes the question and
  documents intent. Expect a converter to insert a backslash inside the span — `{{exclude_commands}}`
  stored as `{{exclude\_commands}}` — which the renderer consumes, so the reader sees the identifier
  unchanged. Harmless, but it means the stored bytes are not byte-identical to what you sent.
- **Bullets as `*`** — Jira's native marker, unchanged by a converter.
- **Ordered steps as a table, not a list.** There is no ordered-list marker that is correct on both
  paths: `1.` needs the converter, `#` needs REST, and each is silently wrong on the other. Where
  sequence carries meaning, a two-column table sidesteps the only trap with no safe form.
- **No inline emphasis.** Not because it fails loudly — it does not. `*text*` is bold in wiki markup
  and italic in Markdown, so it is the one construct that silently *changes meaning* rather than
  visibly breaking. A criterion whose correctness rests on which words are bold is fragile anyway.

### Three render-level faults a storage check cannot see

These pass every stored-bytes comparison and still reach the reader wrong, because Jira's renderer
transforms the stored markup a second time. They are the reason a clean read-back is not proof.

- **Never let `}` end an inline monospace span.** `` `${VAR}` `` is stored as `{{${VAR}}}`, and the
  renderer takes the first `}}` as the terminator, pushing the final brace outside — the reader sees
  `` `${VAR` `` then a stray `}`. A backslash makes it worse, not better. Brace-terminated values
  belong in a code block.
- **Never use paired `+text+`.** Stored intact, so storage looks clean, but the renderer reads the
  pair as inserted text and consumes both markers. Anyone who meant a literal `+` loses it. An
  *unpaired* `+` is safe — `+602 -11` survives — so the hazard is specifically two in one paragraph.
- **Never use paired `??text??`.** Same mechanism: stored intact, rendered as a citation with the
  markers consumed.

Both paired-marker rules were once "disproved" by checking stored bytes and finding them untouched.
That is the trap in miniature: intact storage is not intact output.

Apply the same care to this skill's own checklist and receipt: `- [ ]` has no Jira equivalent and
arrives as a literal bracket pair. Both are working output for the chat, not ticket content — do
not paste them into the ticket body.

**Verify the subset against your own instance once.** Send each trap deliberately — an identifier
with underscores, an unpaired and a paired `+`, a `??cite??`, a `${VAR}` placeholder, a `#` list and a
`1.` list — then read back **both** the stored and the rendered surface. Checking only storage is how
the paired-marker rules got wrongly discarded. Run it once per **transport** you use, since that is
what changes the answer; a description and a comment through the same transport were measured here
and behaved identically.

Label every result with the transport and the surface it came from. An unlabelled result cannot be
compared against anything later, and comparing two unlabelled results from different surfaces is the
documented cause of every wrong rule in this area. Worth redoing after a Jira or bridge upgrade.

**Prefer asserting to reading.** These have all been *interpretation* errors rather than measurement
errors — the bytes were right there and were read wrong. A tiny script that fetches both surfaces and
asserts each rule turns a careful-reading exercise into a pass/fail, and is worth writing once.

**Three surfaces exist and each answers exactly one question. Conflating them is the single largest
source of wrong formatting rules.**

| Surface | Answers | Never use it for |
|---|---|---|
| The writing tool's own echo of what it stored | what was stored — *if* the tool echoes raw stored text | rendering |
| A stored-fields read: `GET /rest/api/2/issue/<KEY>?fields=description,comment` | what was stored, byte-exact | rendering |
| A rendered read: the same call plus `&expand=renderedFields` | what the reader actually sees | storage — escapes are resolved away |

**A read tool's response is a fourth thing, and it is never trustworthy.** A converting bridge is
lossy in *both* directions, so a read-back re-renders stored markup into Markdown and invents
corruption. Measured on `mcp-atlassian`, a comment stored correctly as `delete\_memory`, `+602 -11`
and `*md bold*` was reported back as `delete\*memory`, `602 -11` and `\*\*md bold\*\*` — three
corruptions that existed only in the response. Rules written from that surface describe a display
layer, not your data. Note that a *write* tool's echo may still be raw and trustworthy even when the
same bridge's *read* path is not; establish which you have before relying on it.

**You do not need a browser for render truth.** Jira Data Center returns its own HTML alongside the
raw field, comments included under `renderedFields.comment.comments[].body`:

```
GET /rest/api/2/issue/<KEY>?fields=description,comment&expand=renderedFields
```

Use the stored read to answer "did the converter mangle my markup" — `# alpha` arriving as
`h1. alpha` is obvious there. Use the rendered read to answer "does the reader see what I meant",
which is the only question that ultimately matters and the only one that catches the paired-marker
and brace-termination faults above.

A healthy field can also look damaged when it is not. A converter may escape underscores
defensively, storing `delete\_memory` for the `delete_memory` you sent — that renders as the original
and is protection, not damage. Backslashes in a stored field are usually the converter defending
your text; leave them alone. Real corruption replaces a character rather than escaping it:
`delete*memory`, with the underscore gone and an asterisk in its place.

### Companion reference — converter rules

Where a Markdown-to-Jira converter sits in the path, its exact behaviour is worth capturing once
and sharing, rather than each person rediscovering it. If a maintained ruleset for your bridge is
available in context — installed into your agent instructions, or a document you can point at —
read it alongside the subset above.

**Check which transport and which surface a ruleset was measured on before believing it — and before
deciding it is wrong.** A rule derived from a bridge's own read-back describes that bridge's display
layer, not what Jira holds; a rule derived from one transport says nothing about another. Both
mistakes are easy: rules written from a lossy read-back will report corruption that never reached
Jira, and a fresh probe on a different surface will then look like a contradiction when neither
measurement was comparable in the first place. Establish that you measured the same thing before
concluding anything, and settle any genuine dispute on the two trustworthy surfaces — stored bytes
for markup questions, rendered output for what the reader gets.

**This is an enhancement, not a requirement.** The safe subset plus the probe above is
self-sufficient: nothing in this skill fails if no such ruleset exists.

### Other trackers

Post the body as-is. Sections, criteria, sizing, duplicate search, and the classification gate are
all tracker-neutral. Only two things above are Jira-specific: the markup dialect and the
`createmeta`/field-contract mechanics. On a tracker that takes plain Markdown, the safe subset costs
nothing to keep — and step 5 still applies, because "verify what was stored, not what you sent"
outlives any particular tracker.

---

## Self-Review Checklist

- [ ] Summary states an outcome and is specific enough to be found by search
- [ ] `## Problem` gives observable behaviour, who is affected, and evidence
- [ ] `## Proposed change` gives the approach and rejected alternatives, or states the approach is open
- [ ] `## Acceptance criteria` — every criterion survives "could someone claim this is done while the problem persists?"
- [ ] The set as a whole survives "if all of these went green, could the problem still be present?" — every affected call site bound
- [ ] At least one criterion covers the unhappy path
- [ ] Variants walked — environments, starting states, each step failing, end state, neighbours — each one bound, ruled out, or marked unchecked
- [ ] The cause's wider effects checked; separate deliverables filed as siblings
- [ ] Observed and inferred evidence told apart, with versions
- [ ] No loose ends — no "known limits" or open questions outside criteria, scope, or dependencies
- [ ] Code owned by others: approach left open, with no offer of a patch, prototype, or PR unless asked for
- [ ] Non-functional criteria carry numbers, not adjectives
- [ ] `## Out of scope` names adjacent work explicitly
- [ ] One deliverable — no "and" in the summary, criteria can all go green in one pass
- [ ] Blockers and external gates listed, or `None — can start immediately`
- [ ] Breaking changes to a public API, config schema, or CLI flagged
- [ ] Searched for duplicates and overlaps, open **and** resolved — tracker, code, and `git log`
- [ ] Classification gate cleared or sanitised — body and attachments carry no sensitive data
- [ ] Every non-functional claim carries a measurement, or the ticket is held for one
- [ ] Markup written for the actual transport, or to the both-ways intersection if it is unknown — no inline emphasis, no paired `+…+` or `??…??`, sequence as a table rather than an ordered list
- [ ] Field contract read from the transport rather than guessed
- [ ] Verified on both surfaces — stored bytes *and* rendered output — never from a read tool's response

---

## Wrapup — After the Ticket Is Created

Output a receipt: the ticket URL and one row per checklist item, ✅ satisfied, ❌ for a gap
accepted as-is with the reason inline.

Three runs end without a URL — a dry-run audit, a ticket held at the classification gate, and a
ticket held for a measurement it does not have. Still produce the receipt; replace the URL line
with what is blocking and what would unblock it. A held ticket is a completed run of this skill,
not a failed one.

```
Ticket: https://<tracker>/browse/KEY-123

| Check | Status |
|---|---|
| Summary states an outcome | ✅ |
| `## Problem` with evidence and repro | ✅ |
| `## Proposed change` | ✅ approach open, constraints stated |
| Falsifiable criteria (4, incl. 1 unhappy path) | ✅ |
| Variants walked | ✅ 2 bound, 1 out of scope |
| Wider effects of the cause | ✅ 1 sibling filed |
| Observed vs inferred | ✅ |
| No loose ends | ✅ |
| Approach left to the owner | ✅ upstream project, no patch offered |
| `## Out of scope` | ✅ |
| One deliverable | ✅ |
| Dependencies | ✅ none — grabbable |
| Duplicate search (open + resolved) | ✅ 1 related, linked |
| Classification gate | ✅ hostnames replaced with placeholders |
| Raw stored wiki text verified | ✅ |
```

The table is a receipt, not a re-explanation. Keep a row even when it was skipped for a good
reason — mark it ✅ with the reason in the Status cell rather than omitting it.
