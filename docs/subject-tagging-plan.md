# Subject tagging plan

A plan for tagging the chat logs by subject, so that conversations, disagreements,
decisions, and undocumented know-how can be found later. The goal is to surface the
things that never made it into documentation or GitHub issues — a design argument
settled in chat, a bug diagnosis nobody wrote up, a practice everyone follows because
someone explained it well once in 2022.

Nothing here is built yet. This is the design.

## Scope

Start with `selenium-tlc/` from 2021-08 onward, and expand only once the pipeline is
proven.

| | |
| --- | --- |
| Day files | 1,605 |
| Messages | 63,018 |
| Tokens | ~2.7M |
| Distinct speakers | 185 |

For comparison, the whole repo is 6,927 day files, ~1,000,000 messages, ~33.6M tokens.
The plan is designed so widening the scope is a config change and a bigger bill, not a
redesign.

## Two constraints that shape everything

**Tags cannot live in the log files.** `scripts/build_slack.py` opens each day file with
`"w"` and the README documents re-running over a newer export as safe. Anything written
inline is destroyed on the next export. Tags go in sidecar files, and the logs stay a
clean primary record.

**Segment addressing has to survive regeneration.** Line numbers shift if a corrected
export changes a day. Segments are addressed by the timestamp of their first message,
which is stable; line ranges are stored too, but treated as regenerable and only used
for building permalinks.

## Segmentation

The unit of tagging is a conversation segment, not a day. A day file is many unrelated
conversations; a whole-day tag is useless for navigation.

Boundaries, in order of authority:

1. **Slack thread structure.** `build_slack.py` already renders thread replies indented
   four spaces. 39% of in-scope messages are indented, so a large share of segmentation
   is already done and correct. A non-indented line following indented lines closes the
   segment.
2. **Silence gap.** 45 minutes with no message closes the segment.
3. **Minimum size.** Fewer than 3 messages is dropped.

The 39% covered by rule 1 is segmented exactly, with no heuristic. Rule 2 is the fallback
for unthreaded channel chatter and is the part that can cut a conversation in the wrong
place.

The corpus also carries 9,109 cross-day pointer lines, written by `build_slack.py` when a
thread reply lands on a later day than its parent:

```
[2023-03-29 14:06:21] -> simonstewart replied in thread started 2023-03-27 17:26:01 (see 2023/03/27.txt)
```

These are navigation aids, not content, and are dropped. They already fail the message
regex — there is no `nick: ` after the timestamp — so this needs no special-casing, and
the parser should not be "fixed" to catch them.

A consequence worth knowing: a thread is rendered in full under its parent, so a
conversation running 2023-01-01 through 01-05 is one segment dated 01-01, and the later
days contribute nothing. Dates are the start of a conversation, not its span.

Measured against the in-scope corpus this yields **4,509 segments, ~1.5M tokens**, median
6 messages, p90 27.

Speaker distribution matters for what we *don't* filter:

| Distinct human speakers | Segments | |
| --- | --- | --- |
| 1 | 639 | 14% |
| 2 | 2,345 | 52% |
| 3 | 896 | 20% |
| 4+ | 622 | 14% |

**No participant filter.** An earlier draft of this plan required two or more core
committers per segment, which would have discarded two-thirds of the corpus. One person
explaining something properly to one other person is a primary genre here, and often the
clearest statement of a rationale that exists anywhere. Single-speaker segments —
announcements, post-mortems, design rationale posts — are kept for the same reason.

## Preprocessing: extract, do not strip

A deterministic pass runs before stage 1, but it **adds structure rather than removing
text**. Measured against the in-scope corpus, there is nothing worth stripping:

| | share of body text | tokens |
| --- | --- | --- |
| URLs | 8.7% | ~157K |
| — repeated within one message | 0.8% | ~14K |
| Reaction lines | 2.2% | ~40K |
| Slackbot messages | 217 (0.3% of messages) | — |

Removing every URL in the corpus would save about $0.16 of Haiku time against a stage 1
run of ~$5 that is dominated by the prompt prefix. The savings do not exist, so the only
question is quality — and there the case runs the other way:

- **Links stay.** A URL is often the most informative thing in a segment, and GitHub refs
  are the signal for down-ranking conversations that already became issues.
- **Reactions stay.** Three maintainers adding `:+1:` to a proposal is among the better
  decision signals in this corpus, and exactly what stage 2 needs to judge whether
  something was settled.
- **Filler is not removed deterministically.** Identifying filler is stage 1's job. A
  regex for it is a weaker classifier applied irreversibly, upstream of the model that is
  better at it, and it fails silently — nothing downstream can tell that a segment was
  degraded before it was scored.

The asymmetry that settles it: later stages can always re-read the raw log by
`segment_id`, so giving stage 2 or 3 full context is free — but that only rescues a
segment stage 1 **kept**. One that stage 1 wrongly drops leaves the pipeline entirely.
Stage 1 errors are the unrecoverable ones, so stage 1 gets the best input available rather
than the cheapest.

What the pass does produce, as fields alongside each segment: GitHub issue and PR refs,
participants, reaction counts, first and last timestamps, line range, content hash. Two
removals are safe and trivial — Slackbot messages, and a URL repeated verbatim within one
message (an artifact of how `<url|label>` is rendered).

### Links are resolved here, and nowhere else

No stage follows links with a model. The corpus holds 9,251 URLs, 6,180 of them on
github.com, resolving to **1,663 unique issue/PR references** — overwhelmingly against
`seleniumhq/selenium`. Those are resolved once through the GitHub API during
preprocessing (title, state, merged, closed date), cached permanently, and carried as
fields.

Everything else stays as plain text. The non-GitHub tail is largely unfetchable already:
390 CI-run links whose logs expired years ago, 132 Google Docs behind permissions, 108
Slack file links behind auth, 91 against an internal EngFlow cluster, and Twitter links
of varying survival. A general link follower would be mostly failure handling.

The deeper reason is that following links partly inverts the goal. **A GitHub link is
evidence the thing got written down**, and this project exists to surface reasoning that
never made it into issues. Pulling issue bodies into the pipeline would enrich exactly the
conversations that matter least, and invites stage 2 to summarize the documented version
instead of the chat rationale. The resolved refs are most useful as a down-ranking signal,
not as content.

Where the resolved state earns its keep is stage 3, answering the one question the logs
cannot: whether a decision landed. "Agreed to X in March 2022" reads differently beside
`PR #10432 merged` than beside `PR #10432 closed unmerged`. That needs a field, not a
fetching agent.

Keeping fetches to the GitHub API also keeps arbitrary web content out of a pipeline whose
output gets published — a small risk here, since the links are mostly maintainer-posted,
but one the structured path avoids entirely.

## The cascade

Three passes, each narrowing the set and raising the model.

The reason there is no cheap deterministic pre-filter: a keyword/participant heuristic has
to guess what is interesting from surface features, and it guesses badly. At 1.5M tokens,
a small model that actually reads every segment is both a better filter and affordable
(~$3). Triage by reading beats triage by regex.

### Stage 1 — triage (Haiku 4.5, all 4,509 segments)

Reads every segment. Its only job is deciding what stage 2 reads — it does not tag, and
anything else it emitted would be re-derived by stage 2 anyway.

The unit is the **segment**, not the day file. There are ~2.8 segments per file, and a
file is several unrelated conversations, so file-level flagging would send stage 2 mostly
noise and leave the index pointing at a date rather than a conversation.

Output per segment:

```json
{
  "segment_id": "selenium-tlc:2023-04-11:14:02:37",
  "score": 2,
  "topics": ["grid", "session-management"],
  "kind": "disagreement",
  "why": "Argument about whether the Grid should own session queueing."
}
```

`score` is a 0–2 ordinal with written anchors:

| | |
| --- | --- |
| 0 | no substantive content — logistics, greetings, chit-chat |
| 1 | routine: a question answered, nothing generalizable |
| 2 | a claim, rationale, diagnosis, decision, or disagreement worth reviewing |

Three levels, with exactly one hard boundary — 1 vs 2 — which is the only one that
carries weight. An earlier draft used 0–3, splitting "worth checking" from "clearly
valuable"; since stage 2 took everything at 2 and above, that asked the cheapest model in
the pipeline to make the finest distinction on the scale and then discarded the answer.

Not a confidence float, because across thousands of independent calls a model clusters
floats at round values and they are not comparable between segments; each level here is a
described category being matched against. Not a boolean, because that bakes the cut point
into the prompt — with an ordinal the threshold can slide to 1 without re-running.

Stage 2 takes `score >= 2`. Expected survival: 20–25%.

**Topics are proposed here, free-form, on the segments being passed forward** — there is
no vocabulary yet at this point. Stage 1 has each segment in context anyway, so asking it
for two or three descriptive labels costs ~10–15 output tokens per segment and produces
the raw material for the vocabulary.

This is what solves the chicken-and-egg problem: a good topic list cannot be written
without knowing what is in the corpus, and stage 1 is already reading all of it. Its
proposals get curated into the closed vocabulary before stage 2 runs, so stage 2 works
from a list derived from this channel rather than a guess at Selenium's subsystems — and
the inconsistency does not get pushed downstream for stage 3 to reconcile.

`kind` and `why` are advisory — used to batch stage 2 work and to debug the triage prompt
against a sample. Stage 2 re-decides `kind` from scratch.

### Curation — between stages 1 and 2 (human, once)

Stage 1's free-form proposals are clustered and curated into `vocabulary.json`. This is
the one step in the pipeline that needs a maintainer rather than a model, and it is
cheap — a few hundred proposed labels collapsing into perhaps thirty topics.

Re-running it later is also cheap: a vocabulary change means re-running stage 2 only.

### Stage 2 — review and tag (Sonnet 5, ~1,000 survivors)

Reads each surviving segment in full and does three things:

1. **Confirms or rejects** stage 1's call. Rejecting is the important half — this is what
   keeps the index honest, and a stage that never rejects is not doing its job.
2. **Assigns topic tags** from the controlled vocabulary (below).
3. **Writes the conclusion** — one or two sentences on what was actually settled, or an
   explicit statement that nothing was.

Output per segment:

```json
{
  "segment_id": "selenium-tlc:2023-04-11:14:02:37",
  "confirmed": true,
  "kind": "disagreement",
  "topics": ["grid", "session-management"],
  "conclusion": "Rejected moving queueing into the Distributor; keeps the Session Queue a separate component so it can be replaced independently.",
  "quote": "if the queue is inside the distributor you can never swap it out without rewriting both",
  "resolved": true,
  "participants": ["diemol", "simonstewart"]
}
```

`quote` is a verbatim line from the segment supporting the conclusion. It costs a few
output tokens and makes every claim checkable against the log in one click, which is what
a reviewer needs before any of this becomes an artifact someone reads.

Stage 2 assigns topics **without being shown stage 1's**. Anchoring a stronger model on a
weaker one's answer turns review into agreement, and deriving independently makes the
disagreements informative: where the two stages pick different topics, either the
vocabulary is ambiguous or the segment genuinely spans both. Stage 2's tags win for the
segments it reviews; stage 1's stand everywhere else.

### Stage 3 — synthesis (Opus 5, per topic cluster)

Reads one topic's worth of stage 2 output across the whole date range and writes the
artifact.

**Input is stage 2's distillate, not the raw segments.** Stage 2 already produced a
conclusion, a supporting quote, participants and a date for every keeper — about 90 tokens
per segment against ~1,700 for the underlying text. Feeding raw segments would put an
average topic at ~130K tokens and a dominant one near 500K, half of Opus 5's window on a
single call; the distillate puts a dominant topic around 25K and every topic comfortably
in one call.

The cost is that stage 3 sees only what stage 2 chose to record. That is what makes this
the one place in the pipeline where an agent fits: read the distillate, and fetch raw
segment text on demand for the few cases where the summary is not enough.

Fixed structure, so the useful part is never buried in narrative:

1. **Decisions** — enumerated, each with a date, what was decided, and a link. Only where
   a decision was actually reached.
2. **Narrative** — how the thinking evolved, what reversed and when.
3. **Open** — what was argued and never settled.

The empty state matters more than the full one. A model asked for a decisions section
will manufacture one, and plenty of topics here were discussed for years without
resolving. Where nothing was decided, section 1 must say so plainly — that is a real
finding about the project, not a gap in the artifact.

This is the stage that produces something worth reading, and it is the only stage doing
cross-document reasoning — noticing that a 2023 decision quietly undid a 2021 one is
exactly the thing a smaller model flattens into a list of summaries.

It is also the *smallest* stage by token volume (a few dozen clusters, not thousands of
segments), so downgrading it saves the least money of the three while giving up the most.
Economize at stage 2 if the bill matters; keep stage 3 on the top model.

## Execution

None of stages 1–2 is an agent problem. They are thousands of independent classifications
with a fixed prompt and a structured output — no tool use, no exploration, no adaptive
control flow. Agent delegation would add orchestration and give up the Batch API discount
in exchange for nothing.

**One segment per request.** Packing twenty segments into a call to amortize the prompt is
the obvious optimization and the wrong one: models calibrate across items in a list, so
the fifteenth segment gets scored against the previous fourteen rather than against the
written anchors. That defeats the reason the scale exists. Per-request isolation also
gives clean retry granularity and trivial parsing.

**Batch API for real runs, plain concurrency while iterating.** All 4,509 requests fit in
one batch (the limit is 100,000), results return keyed by `custom_id`, and it is half
price. For prompt iteration an async loop at 10–20 concurrent finishes Haiku over the
whole corpus in minutes, which is the tighter feedback loop.

**Resumability** is the same in both paths: write each result keyed by `segment_id` as it
arrives, and skip ids already present on restart.

**Nothing accumulates across calls.** The Messages API is stateless, so each stage 1
request is its prompt plus one segment and the 4,509th is the same size as the first:

| | tokens per request | of Haiku 4.5's 200K window |
| --- | --- | --- |
| median | 985 | 0.5% |
| p90 | 1,529 | 0.8% |
| p99 | 3,237 | 1.6% |
| max | 6,834 | 3.4% |

Aggregate token figures in this document are billing sums over independent calls, not
context sizes. Context pressure only appears at stage 3, where one call covers a whole
topic — see that stage for how it is kept small.

Note for stage 1 specifically: Haiku 4.5's minimum cacheable prompt prefix is 4,096
tokens, so a short triage prompt does not cache and its instructions are paid on all
4,509 calls. At ~800 tokens that is ~3.6M input tokens, more than the 1.5M of segment
content. It still only comes to a few dollars, but **prompt length, not segment length, is
the dominant cost lever at this stage**.

Stage 3 is the one place an agent may be justified. Reading stage 2's distillate keeps a
topic to roughly 25K tokens, but it also means the stage sees only what stage 2 recorded;
a fetch-raw-segment tool closes that gap without giving up the small context. Whether it
is needed is a question for after the first two or three artifacts — the flat version is
worth trying first.

## Controlled vocabulary

`kind` and `topic` are both closed sets. The model picks from the list; it may propose at
most one new topic per segment, which lands in a review queue rather than the vocabulary.

Free-form tags are the failure mode to avoid: thousands of independent calls will produce
`w3c-compliance`, `W3C spec`, and `webdriver-spec` as three separate tags, and the index
becomes unnavigable within one run.

The vocabulary is **not written up front** — it is curated from stage 1's free-form
proposals, so it reflects what the channel actually discussed. The list below is a sketch
of the expected shape, useful for sanity-checking stage 1's output, not an input to it:

```
w3c-spec  grid  bidi  cdp  actions-api  shadow-dom  waits  timeouts
chromedriver  geckodriver  edge  safari  ie-driver
page-objects  selenium-manager  logging  releases  ci  build-system
bindings-java  bindings-python  bindings-ruby  bindings-dotnet  bindings-js
docs  governance  deprecation  testing  performance
```

Topic drift over five years is expected and fine. Vocabulary changes mean re-running
stage 2 only, which is the cheapest way to absorb that.

## Storage and output

This repo is a record of what was said. Interpretation of that record is a different kind
of artifact and mostly does not belong here. Three tiers:

**Committed — the topic index.** Which segments touch which topic, and nothing else.

```
tags/
  vocabulary.json                    # the closed sets
  index/
    grid.md                          # generated: date + permalink per segment
    w3c-spec.md
```

Entries carry topic, date, and a GitHub permalink to the line range — enough to navigate,
so browsing on github.com is the whole interface with no tooling to install. **No
conclusions, no `kind`, no participant lists.** "These 40 segments touch the Grid" is a
factual pointer; "X rejected Y because Z" is a claim about a person written by a model,
and that does not go in the log archive.

The index covers the segments that cleared triage — roughly a quarter of the corpus. That
is arguably the right scope for it: an index of every mention of the Grid, support noise
included, is less useful than an index of the substantive ones.

If it turns out to feel thin, completing it is a cheap deferred option rather than a
redesign: once the vocabulary is curated, run a tagging-only pass over the ~3,500
non-keepers with the closed list. Score nothing, review nothing, about $0.50. Worth
deciding after seeing the real index, not before.

**Not committed — the working layer.** Per-day sidecars with stage 1 scores, stage 2
conclusions, quotes, and the proposed-topic queue. Kept locally or wherever the pipeline
runs. Gitignored the same way `source/` already is:

```gitignore
# Tagging intermediates are working files; only the generated index is tracked.
tags/*
!tags/index/
!tags/vocabulary.json
```

**Not in this repo at all — stage 3 synthesis.** The per-topic narratives are the most
useful output and the most interpretive, which is exactly why they belong somewhere with
its own editorial context — a doc site, a separate repo, or nowhere public. Keeping them
out also means the repo never asserts a position on anyone's behalf.

Because the committed tier makes no claims about people, the attribution risk sits almost
entirely in tiers two and three, where a human is in the loop before anything is
published.

## Incremental runs

Each segment gets a content hash. A new Slack export re-segments the affected days;
segments whose hash is unchanged keep their existing stage 1 and 2 results. Only new or
changed segments are sent to a model.

Steady-state cost after the first run is a few cents per export. Stage 3 re-runs for any
topic whose confirmed set changed.

## Cost

Estimates at current pricing, for the full in-scope corpus:

| Stage | Model | Volume | Est. |
| --- | --- | --- | --- |
| 1 — triage | Haiku 4.5 | 4,509 segments, ~1.5M in | ~$3 |
| 2 — review + tag | Sonnet 5 | ~1,000 segments | ~$4 |
| 3 — synthesis | Opus 5 | ~40 topic clusters | ~$8 |
| | | **Total** | **~$15** |

These are the figures for full runs, which happen only after the corresponding validation
gate passes — the sampled gates that precede them come to under $1 in total.

All three stages are offline batch work with no latency requirement, so the Batch API
applies and roughly halves that. Widening to the full 33.6M-token archive scales stage 1
by ~20x and the later stages by less; it stays in the low hundreds of dollars.

Cost is not the binding constraint on this project. Tag consistency is, which is why the
vocabulary is closed and why stage 2 exists.

## Build order and validation gates

**No stage runs at full scale before a sample from it has been read and judged.** Nothing
in this document has been tested against a model — every quality claim in it is a
hypothesis, including the 20–25% survival estimate, which is a guess with no basis. The
build order exists to find out where those guesses are wrong while it is still cheap.

Each gate below names its sample size, what is being checked, and what to do when it
fails. All three model gates together cost **under $1**, which is the point: a failed gate
costs the sample, not the run.

**Gate 0 — segmenter** (`scripts/segment.py`, no model calls)
Emit all 4,509 segments and reproduce the stats in this document as a self-check. Then
read ~30 boundaries by hand, weighted toward unthreaded stretches, since the 39% covered
by thread structure is exact and the 45-minute gap on the rest is a guess.
*Fails if* boundaries cut through conversations → tune the gap, re-run, it is free.

**Gate 1 — stage 3, out of order, before anything upstream exists** (~$0.20)
Pick one topic you know well. Hand-write 20–30 stage 2 records for it from memory or by
skimming the logs directly, and run the stage 3 prompt over them. An hour of work.
*Fails if* the artifact reads like a dated list with connectives rather than something
that tells you anything — which is the characteristic failure of this task, and easy to
mistake for success. If it fails, stage 3 is dropped and the project becomes "build a
good topic index," which steps through gate 4 already deliver. Doing this first means
finding that out before building anything for it.

**Gate 2 — stage 1 on ~200 segments** (~$0.30)
Read every one of the 200. Check the score distribution, and specifically whether the
1-vs-2 boundary is applied consistently — it is the only hard judgment on the scale and
it is untested.
*Fails if* scores are inconsistent or the distribution is degenerate → prompt work, re-run
the 200. Only then run the full 4,509.

**Gate 3 — curate the vocabulary** from stage 1's proposed topics. Human, once.

**Gate 4 — stage 2 on ~50 survivors** (~$0.40)
Check the rejection rate, verify conclusions against their quotes, and compare topics
against stage 1's independent assignment.
*Fails if* rejection is near-zero (rubber-stamping) or conclusions do not match their
quotes → harder prompt, re-run the 50. Only then run the rest.

**Gate 5 — index generation.** Deterministic, no model. First point at which the output
is browsable, and the first honest test of whether any of this is useful to a person.

**Gate 6 — stage 3 on two or three real topics**, before running all of them.

**Gate 7 — incremental mode**, wired into the export refresh.

Gates 0–5 deliver a working, navigable index. Stage 3 is separable throughout and can be
dropped at gate 1 or gate 6 without wasting anything upstream.

## Open questions

- **Where the interesting era actually is.** The 5-year TLC window is a starting scope,
  not a finding. Much of the W3C-spec argument and the early Grid design work predates
  it, and sits in `selenium/` in the IRC years.
- **Bridge-era double-counting**, if scope later widens past 2021-08 into the years when
  IRC and Slack recorded the same conversation twice. Deduplication would be needed;
  it is not a problem inside the current scope.
- **Whether `resolved` is reliably inferable.** Chat frequently trails off without
  resolution, and a confident "resolved: true" on a conversation that just stopped is
  worse than no field. Worth checking against stage 2 output early.
