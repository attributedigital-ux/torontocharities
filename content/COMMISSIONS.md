# Commissions — 30 November 2026 (Monday)

Written by the editor, commissioning run. Monday is a fixed-track day per
`CLIENT.md`: "This week's charity events in Toronto" is due today (Track 1).
Friday (news) is the other fixed day. The queue rotation (#6, #9, #10) is
carried forward unchanged below, not re-detailed, since nothing on any of
the three has changed since 25-26 November.

## Connectivity, checked this session

Independently re-verified rather than trusted from the 27 November entry:
`git fetch origin && git checkout -B main origin/main` (routine startup
rule) landed clean at `afbbf70` (30 Nov researcher pull), working tree
clean, nothing to commit. `curl -sS -m 10 https://toronto-charities.ca/`
and `/charity-events-toronto/` both returned `CONNECT tunnel failed,
response 403` (exit 56, HTTP 000) — a destination-not-allowed refusal, not
a timeout or a non-200, the identical blanket block logged every weekday
session since 21 October (R-192). A presence-only check (no value printed)
found `DATABASE_URL`, `ANTHROPIC_API_KEY` and `RESEND_API_KEY` all absent
from this session's environment — the events-table/DB route is equally
closed, not only the live-fetch route. `ls content/drafts content/approved
content/images` — none of the three exist. `ls research/facts/` still
shows exactly the four rows behind the four published guides, no row for
#6, #9, #10, or for today's events issue.

Checked `attribute-brain/todo/toronto-charities.md` directly: R-192
(egress/`DATABASE_URL`) and R-170 (category mapping) both still open,
unchanged. R-335 (Neon monthly compute) remains a separate, already-open
account-level item this run does not touch; its own entry notes it is
currently masked by a cross-repo GitHub Actions billing outage (R-326,
open since 17 November) that stops this repo's `tc-backup.yml` from ever
reaching its probe step. R-326 is a different fault from R-192 — it is
about scheduled GitHub Actions runs, not about this session's own
WebFetch/curl/DATABASE_URL access — and nothing this run found connects
the two beyond both being open account-level items. Checked
`attribute-brain/raw/`
for anything dated after 27 November naming this site: nothing does — the
newest files (26-27 Nov) are Pierce, Collingwood, Anchor Point, Lucie Mé
and Shaikh Law, all unrelated clients. `attribute-brain/RULINGS.md`'s tail
is unchanged since 25 November — nothing in it bears on this site's
brief, scoring method or cannibalisation map. `research/EVIDENCE.md` was
refreshed today (30 Nov pull, eighth on this cache): no new cluster, no
status change, two small KD drifts inside the already-folded
volunteer-toronto cluster, neither actionable. `content/QUEUE.md` is
unchanged in Status/Score and already reflects today's pull.

This is day 48 since the last live publish (13 October 2026 to 30 November
2026), per `research/editlog/EDITLOG.md`'s unbroken run of "NOTHING
DRAFTED"/"NOTHING TO REVIEW" entries. A commission is a brief, not a
draft, and does not itself need live egress, so today's fixed-track
commission is written in full below regardless; it cannot clear its
facts-needed section until the block lifts.

## Commission: This week's charity events in Toronto, week of 30 November 2026

**Slug:** `charity-events-toronto-week-of-2026-11-30`
**Cluster / intent tier:** Fixed weekly Track 1 (`CLIENT.md`). Published
Monday; a dated record, not an evergreen page — it supersedes no earlier
issue and is itself superseded by next Monday's. Per `CLIENT.md`'s
dated-record rule, the backlog of unpublished Monday issues since the
block began (weeks of 19/26 October, 2/9/16/23 November) is not reissued;
whichever issue drafts first once the block lifts is the live one.

**The angle, in one sentence:** every approved event starting in the next
seven days, grouped by day, each one a fact — date, time, place, what it
is, cost, who runs it — with no commentary and no filler between entries.

**Who it is for:** someone in Toronto deciding what to do or attend this
week, and the charity's own staff checking whether their event is listed
correctly and will share a page that names them.

**What it must answer:**
1. What is happening in the next seven days from 30 November 2026 — every
   row the live events table lists as approved, nothing added or inferred?
2. When and where exactly — date, start time, venue/address, as the source
   states it, never rounded or approximated?
3. What does it cost — free, a fixed price, or "see Eventbrite," never
   guessed?
4. Which charity runs it, and does that charity have a resolvable profile
   slug on this site? An event whose organiser has no matching profile is
   named exactly as given, without a profile link.
5. Does the Eventbrite listing for the event actually exist and return 200
   before its link ships?

**Links it must earn:**
- The event's own Eventbrite page, on every event, no exceptions —
  `CLIENT.md`'s outbound-link rule.
- `/profile/<slug>/` for the organising charity, checked against the
  sitemap/`DATABASE_URL` first; an organiser whose slug does not resolve
  is named without a link.
- `/listing/<slug>/` for the event's own page on this site, where one
  exists.
- `/charity-events-toronto/`, the evergreen hub this dated issue supports
  — `CLIENT.md`'s cannibalisation map: the hub owns the term, the weekly
  issue is dated and feeds it, never the reverse.
- `/category/social-services/` only where the specific organising charity
  is verified in that category; no other category page (R-170 still
  open).

**Facts needed and where they come from:**
- Every event's full detail (date, time, place, cost, organiser, what it
  is): the live `events` table — a `DATABASE_URL` query — or, as the
  commission's named fallback, a live read of
  `https://toronto-charities.ca/charity-events-toronto/`. Nothing here is
  invented or carried over from a prior week; an event not on the live
  table this week is not in this issue even if it ran last week.
- Each organiser's slug: a `DATABASE_URL` query or a live sitemap check,
  never assumed from a familiar charity name.
- The lead event's Eventbrite image, for the issue's own hero (`CLIENT.md`
  imagery rule: Track 1 uses the Eventbrite image, no generated hero).
Both routes are confirmed blocked this session (see Connectivity above).
Nothing here can be drafted until the block lifts.

**Do not claim:**
- No event not currently on the live `events` table as approved — nothing
  carried over from an earlier week's cached list, nothing invented to
  fill a thin week.
- No cost, time or address rounded, estimated or assumed where the source
  gives an exact figure.
- No charity profile link not checked live against the sitemap/DB first;
  an unresolved slug is named, never linked to a guess.
- No Eventbrite link that has not been confirmed live (200) before it
  ships — a dead or guessed link fails the commission outright.
- No category-page link besides `/category/social-services/`, and only
  once verified for the specific charity named (R-170).
- No unsourced superlative about any event or charity ("the city's biggest
  food drive," "the most popular run") — `CLIENT.md` fault #2.
- No invented belief about the reader, no commentary or filler between
  entries — `CLIENT.md`'s voice rule: "a local reporter listing what is
  on."
- No bare "real"/"genuine(ly)"/"actually"/"actual" as filler.
- No verb on an object or process (RULINGS 2026-10-18, 2026-11-03,
  2026-11-21): nothing a page, event or charity "sits," "holds,"
  "carries," "decides," "shows" or "tells" — name the person, or state the
  fact plainly.
- A failed probe is "I could not reach it," never "it does not exist"
  (RULINGS 2026-11-16).
- No credit line naming the tooling, per RULINGS 2026-11-21: this is the
  agency's work, written in its own voice.
- Canadian spelling throughout. Dates in full, with the year.

## Carried forward, not re-detailed today (standing evergreen commissions, still blocked)

All three unchanged since their last full detail; re-verified blocked
above, nothing new to add.

- **#9 `donate-furniture-toronto`** — fully re-detailed 25 November
  (commit `2decfd6`). `QUEUE.md`'s 30 Nov pull independently confirms its
  question-phrased exact-match term holding difficulty 0 / volume 70 for a
  fifth consecutive pull, the strongest-confirmed WINNABLE NOW call on the
  board — but still expect a lower click-through than KD0 alone implies
  (an AI Overview, a local pack and a PAA box all sit above position 1
  organic). If the writer's block lifts and only one of the three queued
  evergreen clusters can be drafted first, prioritise this one.
- **#10 `donate-hair-toronto`** — fully re-detailed 25 November (commit
  `2decfd6`), unchanged since.
- **#6 `volunteer-opportunities-toronto-students`** — fully re-detailed 26
  November (commit `b8f267f`), unchanged since.

Per `EVIDENCE.md`'s 30 Nov pull: no new cluster has surfaced, the eighth
pull running with this result. Do not add a fourth evergreen commission —
a fourth ready-but-blocked cluster would only extend a backlog that
already cannot be drafted.

## What the last ten EDITLOG entries say the writer keeps getting wrong

Checked `research/editlog/EDITLOG.md`'s tail through the 27 November gate
run. Every entry since 2 November is a WRITER/DESIGNER/GATE run finding
nothing to review, because nothing has drafted since 13 October — there is
no new prose fault to add this run. The standing lessons remain the five
faults in `CLIENT.md`, the category-link restriction (R-170), and the
general-ledger rules folded into "Standing rules" below, carried from the
four 13 October gate passes (soup-kitchen, books, clothes,
volunteer-toronto): unsourced superlatives, invented beliefs about the
reader, invented numbers/comparisons, a 200 response treated as proof an
anchor is right, and FAQ-restating H2s. One further note from the 25-26
November gate runs worth carrying, not content-related: `main` still holds
an unmerged `origin/static-rebuild` branch (54 commits, last dated 13
October, superseded by the same four guides already live on `main`),
flagged for Richard to confirm safe to delete — see "For Richard" below.

## Standing rules for every commission above

Unchanged since 4-27 November, restated once rather than per brief:
- `CLIENT.md`'s five faults (invented reader beliefs, unsourced
  superlatives, invented numbers/comparisons, FAQ-restating H2s, unchecked
  claims about our own site) apply directly.
- Bare-intensifier family ("real"/"genuine(ly)"/"actually"/"actual")
  deleted as filler, never reworded, unless the sentence draws an explicit
  contrast.
- GRAMMAR.md's verb-on-object rule (RULINGS 2026-10-18, 2026-11-03,
  2026-11-21): nothing a page, event, charity, story or table "sits,"
  "holds," "carries," "earns," "decides," "wants," "shows" or "tells" —
  only a person earns, and rarely. Name the person, or use has/is/lists
  plainly.
- No adjectives about the cause. Canadian spelling throughout.
- Only `/category/social-services/` among category pages, verified for
  that specific charity, never guessed (R-170 still open).
- Every charity named gets its profile link, checked against the
  sitemap/DB before linking; unresolved slugs are named without a link.
- A category, label or taxonomy is a claim (RULINGS 2026-11-01): no
  eligibility stated without a source that actually defines it.
- A failed probe is "I could not reach it," never "it does not exist"
  (RULINGS 2026-11-16).
- No credit line naming the tooling, per RULINGS 2026-11-21: this is the
  agency's work, written in its own voice.

## For Richard

No new `[NEEDS RICHARD]` item on the content itself from this run — this
week's gap is the same operational blocker, not a judgement call.

The operational blocker (R-192, egress/`DATABASE_URL`) is unchanged since
24 November's six-calendar-week re-raise. 25, 26 and 27 November's runs
all declined to repeat it, correctly; today (30 November) is one day short
of the seven-week mark the 27 November commission itself named as the next
natural re-raise point, so this run does not re-raise it either — same
`curl` refusal, same absent environment variables, same absent
`content/drafts/`. The decision remains his alone: either this session
type gets general web egress, or `DATABASE_URL` is provisioned to it, or
both.

One separate item worth his eye, carried from the 25-27 November gate
runs, not an escalation: `origin/static-rebuild` (54 commits, forked and
last dated 13 October) sits unmerged in the repo and appears to be the
superseded original build of the same four guides already live in
`content/published/` on `main`. Confirm it is safe to delete.

R-170 (category-page mapping) and R-335 (Neon monthly compute) remain
separately open on the same todo file, both unaffected by today's run.
