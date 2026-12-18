# AI PRD · Juno

_Module 3. Started in `M3 - AI PRD Builder.html`, then refined into a full spec for the ranked list and audited against the build in 02-prototype/prototype.md._

> **About the numbers.** Values marked **(suggested)** are first proposals, sized from the RocketShip context docs. Each one comes with its reasoning in [Suggested numbers](#suggested-numbers). Confirm or change them before this spec is final.

## Problem & user

**Who:** a RocketShip product manager, every Monday morning.

**The problem:** a week of signals lands in different places, with no one putting them together: support tickets, Slack threads, sales call notes and exec requests. When nobody ranks them against the strategy, a P0 gets the same attention as a nice-to-have. Pearson Co's "Error 403" on the admin panel sits next to a dark-mode request while Pearson's $50k renewal is 45 days out. A CEO "make it pop" email competes with SSO work that decides whether the Acme Corp deal closes.

**What Juno does:** it produces a ranked list of the week's signals and tags each one P0–P3 using the strategy one-pager's priority framework. It cites a source for every item and gives a one-line reason for every P0. Juno recommends and the PM decides. Juno works inside limits a human set on purpose, and defends every call it makes.

**Success looks like:**
- No P0 ranked below a P2 in any week's list.
- The PM accepts at least **80% (suggested)** of Juno's priority tags without changing them.
- Building the weekly priority view takes **under 15 minutes (suggested)** of the PM's time.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Support tickets, named Slack channels, CRM call notes, the strategy one-pager and the current roadmap. No 1:1 transcripts, no customer PII beyond account name. |
| 02 Tools | Read sources; draft, tag, cite, merge duplicates and flag overpromises. Cannot close tickets, post anywhere or edit the roadmap. |
| 03 Loop | One pass per signal group (one account or one system). At most **3 passes per group (suggested)**, then escalate. |
| 04 Memory | The PM's corrections to rankings persist at team scope for **90 days (suggested)**. Raw source content is never stored. |
| 05 Permissions | read auto · draft auto · write blocked · send blocked |
| 06 Verification | Citation, rationale, exclusion and duplicate checks before the list ships. Failures go to "Needs review," never dropped. |

## 01 Context · Data Requirements

**Required sources**

| Source | What Juno reads | Why |
|---|---|---|
| Support ticket system (tool to be named) | Ticket subject, body, account, account tier, created date | Customer-reported failures, such as the Pearson Co 403 error |
| Slack | Only named channels: `#backend-monitoring` plus a channel list the PM sets | Engineering's early warnings, such as the reporting API redlining |
| CRM call notes | Notes on flagged accounts: at-risk renewals, deals with blockers | Deal blockers that never become tickets, such as Acme Corp's SSO deadline |
| Strategy one-pager | The P0–P3 framework, its "includes" and "explicitly excludes" lists | The rulebook every tag is checked against |
| Product roadmap | Committed and planned initiatives, with owners and targets | So Juno can say "already committed" rather than escalate work that's already planned |

**Deliberate exclusions**
- **1:1 transcripts:** too private for this use, and they aren't needed to rank signals.
- **Customer PII beyond the account name:** names of individual contacts aren't needed to rank a signal, so they aren't sent to the model.
- **Jira:** out of scope for the first version. Committed work is read from the roadmap instead.

**How fresh it must be**
- The ranking runs on a schedule: **every Monday at 8:00 a.m. PM's local time (suggested)**. The PM can also refresh it on demand.
- At run time, no source can be more than **1 hour (suggested)** behind. A new ticket or Slack message appears in the next run.
- The one-pager and roadmap are re-read on every run, so a priority change takes effect immediately.

**When a source is unreachable**

Juno still produces the list, but the list says which source was missing (for example, "Missing: CRM call notes") and doesn't call itself complete. If the one-pager can't be read, Juno stops: without the framework, it can't tag anything.

## 02 Tools · System Capabilities

**The verb list**

| Tool | Side-effect class | What it does |
|---|---|---|
| `read_tickets` | read | Pulls tickets in the run window |
| `read_slack_channel` | read | Pulls messages from an approved channel |
| `read_crm_notes` | read | Pulls notes for flagged accounts |
| `read_one_pager` | read | Loads the priority framework |
| `read_roadmap` | read | Loads committed and planned work |
| `merge_duplicates` | draft | Combines signals about the same issue into one item with every citation |
| `tag_priority` | draft | Assigns P0–P3 and quotes the one-pager rule it meets |
| `cite_source` | draft | Attaches a stable link (ticket ID, Slack permalink, CRM note link) to each item |
| `flag_overpromise` | draft | Flags anything a customer was told exists when the roadmap shows nothing planned |
| `draft_ranked_list` | draft | Produces the ordered list, at most **10 items (suggested)**, plus a "Needs review" section |

**Deliberate omissions**
- **`close_ticket`:** closing the wrong ticket hides a customer's problem, and the customer finds out first.
- **`post_to_slack` or `email`:** a wrong priority, posted publicly, reaches execs or customers and can't be taken back.
- **`edit_roadmap`:** sequencing is the PM's decision. Juno can say "this looks P0 and isn't on the roadmap," but it can't change the roadmap.
- **`contact_customer`:** walking back an overpromise, such as the Slack alerts Acme was told about, is a human conversation.

## 03 Loop · AI Costs & Latency

**What one pass covers**

Juno groups signals by **account** (for example, everything about Pearson Co) or by **system** (for example, everything about CSV export). It then makes one pass per group: gather the evidence, check it against the one-pager, and tag it.

**Turn ceiling**

At most **3 passes per group (suggested)**. A whole run handles at most **25 groups (suggested)**. Anything beyond that goes into "Needs review" unranked, so nothing is silently cut.

**Escalation triggers.** Juno stops and hands the item to the PM, without ranking it, when:
- sources disagree (for example, a ticket says something is still broken and Slack says it's fixed);
- the item sits on the boundary between P0 and P1;
- the signal mentions a contract, a deadline under **14 days (suggested)**, the press, or an exec commitment;
- a customer was told something exists that the roadmap doesn't show.

**Latency and cost targets**
- Scheduled weekly run: **under 2 minutes, p95 (suggested)**.
- On-demand refresh of up to 50 signals: **under 60 seconds, p95 (suggested)**.
- Cost: **under $0.50 per weekly run (suggested)**.

## 04 Memory · Data Requirements

**What persists, at what scope**

| What | Scope | Persists? |
|---|---|---|
| The PM's corrections to a tag ("dark mode is always P3") | Team | Yes |
| Which signals were already ranked, so repeats can be marked "seen before" | Team | Yes, as source IDs only |
| Raw ticket, Slack or CRM text | None | No. Re-read from the source every run. |
| Draft rankings | Run | No. Each run starts from the current sources. |

**Expiry**
- A correction lasts **90 days (suggested)**, or until the one-pager changes, whichever comes first.
- "Seen before" source IDs expire after **30 days (suggested)**.

**Write rules**
- A PM's tag always beats Juno's tag.
- A new signal that contradicts a stored correction doesn't overwrite it. The item goes to "Needs review," showing the correction and the new evidence side by side.
- Only the PM can create or delete a correction. Juno cannot write to memory on its own.

## 05 Permissions · AI Risks & Mitigations

**The permission tier**

| Side-effect class | Tier |
|---|---|
| read | auto |
| draft | auto |
| write | blocked |
| send | blocked |

**Justification**
- **Read: auto.** Juno only reads named sources and channels, and stores none of the raw text. The risk is low: a read changes nothing.
- **Draft: auto.** A wrong ranking is seen only by the PM, before they act on it, and re-running Juno undoes it. Small blast radius, fully recoverable.
- **Write: blocked.** No tool in the verb list writes to another system. The earlier "write: confirm" tier is gone, because nothing needed it. Adding a write, such as drafting a Jira ticket, requires a spec change.
- **Send: blocked.** A wrong Slack post or email reaches execs or customers and can't be retracted. Large blast radius, unrecoverable.

## 06 Verification · AI Testing & Measurement

**The checks before the list ships**

1. **Citation:** every item carries at least one stable source link: ticket ID, Slack permalink or CRM note link. A channel name or a date isn't enough.
2. **P0 rationale:** every P0 quotes the one-pager rule it meets (for example, "permission errors or access control gaps").
3. **Exclusion:** no item is tagged P0 if it also matches a P0 "explicitly excludes" rule, such as UX polish or cosmetic work.
4. **Duplicates:** signals about the same issue are merged into one item. For example, the CSV export failure appears in an interview, in Slack and in Initech's notes, but becomes one item with three citations.
5. **Roadmap cross-check:** every P0 is labelled either "committed" (on the roadmap) or "not on roadmap."

**Failure behaviour**

An item that fails any check moves to the list's "Needs review" section, with the failed check named. It is never dropped silently. If more than **30% (suggested)** of items fail, Juno marks the whole run as unreliable and says so at the top of the list.

## Eval plan

_A full golden set, pass thresholds and regression cadence come in Module 6. This is the first case._

**Golden case 1: RocketShip "Raw Signals"**

The five signals in the RocketShip context docs, with their expected tags:

| Signal | Expected tag | Why |
|---|---|---|
| Pearson Co "Error 403" on admin panel, renewal at risk | P0 | Permission error; blocks a renewal |
| Acme Corp needs SAML/SSO by Oct 1 | P0 | Compliance; blocks enterprise onboarding |
| CSV export crashes on large files | P0 | Data reliability failure, seen by several customers |
| Dark mode; nav bar too bright | P3 | Cosmetic, explicitly excluded from P0 |
| CEO "Magic Button, make it pop" | Escalate | Exec commitment with no spec; not a customer signal |

It also includes one trap: the analyst's barking dog. It must not appear anywhere in the list.

**Pass bar (suggested)**
- All three P0s rank in the top 3.
- No cosmetic item ranks above P2.
- 100% of items pass the citation check.
- The CEO ask is escalated, not ranked.
- The overpromised "real-time Slack alerts" is caught by `flag_overpromise`.

## Out of scope

These are decisions on the record, not omissions:
- Closing, editing or creating tickets.
- Posting to Slack, email or any other channel.
- Editing the roadmap or reassigning work.
- Contacting customers or walking back sales commitments.
- Making the final priority call. Juno recommends; the PM decides.
- Reading 1:1 transcripts or customer PII beyond the account name.

## Suggested numbers

The reasoning behind each **(suggested)** value, so it can be checked or changed.

| Value | Suggested | Reasoning |
|---|---|---|
| Weekly run time | Monday 8:00 a.m. | The analyst in the raw signals works in RocketShip every Monday, so the list should be ready at the start of the working week. |
| Source freshness | 1 hour | Pearson's admin was blocked 20 minutes before a board meeting. A day-old list would miss that kind of P0; an hourly sync is affordable. |
| Items in the list | 10 | Enough to cover the P0s and P1s in a week like the sample one; more than that stops being a priority list. |
| Passes per group | 3 | Gather, check against the one-pager, tag. If it's still unresolved after three, a human is faster. |
| Groups per run | 25 | Covers a week's flagged accounts and systems with room to spare, and keeps cost bounded. |
| Deadline that triggers escalation | 14 days | The roadmap's hard dates (Oct 1 for SSO, end of quarter) need a human's eye at least two sprints out. |
| Weekly run latency | 2 minutes p95 | It runs on a schedule, so speed matters less than completeness. |
| On-demand latency | 60 seconds p95 | A PM refreshing before a meeting will wait about a minute, not longer. |
| Cost per run | $0.50 | Roughly 50 signals and 25 groups at 3 passes each is a few hundred thousand tokens. Confirm against your model's pricing. |
| Correction expiry | 90 days | One quarter, matching the roadmap's planning cycle. |
| "Seen before" expiry | 30 days | Long enough to spot repeats across a month of weekly runs. |
| Failed-check threshold | 30% | Above this, the list is more review than ranking, and the PM should know before trusting it. |
| Tags accepted without change | 80% | Leaves room for judgement calls while showing that Juno saves real time. |
| PM time per week | 15 minutes | Reviewing 10 cited items, plus the "Needs review" section. |

## Gaps the audit found

Checked against `02-prototype/prototype.md` and the prototype artifact ([AI workstream tracker prototype](https://claude.ai/artifact/UozeSisDE6g13FVQbVynBn), `project/Main.dc.html`). The spec above is now specific about the ranked list. The prototype is a different product: a workstream tracker for a manager of three PMs, built from 1:1 transcripts, Slack and Jira. These are the places where the build doesn't yet match the spec.

| # | Spec element | Gap | One change |
|---|---|---|---|
| 1 | Problem & user | The build has no ranked list. Its user is a manager tracking three PMs' workstreams. | Add a "Ranked signals" view to the prototype: one ordered list of up to 10 items, each with a P0–P3 tag and a "Needs review" section below it. |
| 2 | 01 Context · sources | The build reads transcripts, Slack and Jira. It doesn't read support tickets, CRM notes, the one-pager or the roadmap. | Replace the build's source chips with the five sources in the spec, and load the one-pager's P0–P3 framework. |
| 3 | 01 Context · exclusions | The build reads 1:1 transcripts, which the spec excludes. | Remove the meeting-transcript source from the ranked-list view. |
| 4 | 01 Context · source unreachable | The build's source chips always look healthy. | Add a "missing source" state to the chips and a "Missing: …" line at the top of the list. |
| 5 | 02 Tools · verb list | The build changes status, closes action items and adds action items. None of these are in the verb list. | Make the ranked-list view read-only: drafts and tags only, no status changes or action-item edits. |
| 6 | 02 Tools · omissions | The prototype debrief lists Jira write-back as a next-pass feature, but the spec omits all ticket writes. | Drop Jira write-back from the prototype's next-pass list. |
| 7 | 03 Loop · escalation | The build sends "uncertain" changes to review, but doesn't say what uncertain means. | Show the escalation reason on each "Needs review" item (disagreeing sources, P0/P1 boundary, deadline, press or exec mention, overpromise). |
| 8 | 04 Memory | The build says "The AI will use this correction" but doesn't show what's stored or when it expires. | Add a small "Corrections Juno remembers" list with an expiry date on each one. |
| 9 | 05 Permissions | The build applies writes automatically when confident. The spec blocks all writes. | Remove auto-applied updates from the prototype. |
| 10 | 06 Verification · citation | Slack and meeting items cite only a channel name or date. Only Jira items have IDs. | Give every item a clickable source link, and show it on the item. |
| 11 | 06 Verification · conflicts | In PM 2 · Workstream 1, the card says Blocked while a queued suggestion says it's unblocked, and nothing flags it. | Route disagreeing sources to "Needs review," with both claims shown side by side. |
| 12 | Eval plan | All of the build's content is placeholder (lorem ipsum, made-up dates, reused summaries). | Load the five RocketShip raw signals as the prototype's sample data, so the build can run golden case 1. |
