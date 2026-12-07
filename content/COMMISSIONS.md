# Commissions — 7 December 2026 (Monday)

Written by the editor, commissioning run. Monday is a fixed-track day per
`CLIENT.md`: "This week's charity events in Toronto" is due today (Track
1). Friday (news) is the other fixed day; the queue rotation (#6, #9, #10)
is carried forward unchanged below, not re-detailed, since nothing on any
of the three has changed since 25-26 November.

## Connectivity, checked this session

Independently re-verified rather than trusted from the 4 December entry:
`git fetch origin && git checkout -B main origin/main` (routine startup
rule) landed clean at `8a12304` in this repo and `8e5bfd9` in
`attribute-brain`, working tree clean in both, no stale local `main`.
`curl -sS -m 10 -o /dev/null -w "%{http_code}"` to
`https://toronto-charities.ca/charity-events-toronto/` returned exit 56,
`CONNECT tunnel failed, response 403` (HTTP 000); the same refusal
reproduced against `example.com`, confirming a blanket proxy block, not a
site-specific one — the identical `connect_rejected` shape logged every
weekday session since 21 October (R-192). A presence check found
`DATABASE_URL`, `ANTHROPIC_API_KEY` and `RESEND_API_KEY` all absent from
this session's environment. `ls content/drafts content/approved
content/images` — none of the three exist anywhere in the repo.
`ls research/facts/` still shows exactly the four rows behind the four
published guides, no row for #6, #9, #10, or for today's events issue.

Checked `attribute-brain/todo/toronto-charities.md` directly: R-192
(egress/`DATABASE_URL`) and R-170 (category mapping) both still open, both
P1, unchanged since 1 December. R-335 (Neon monthly compute) remains a
separate account-level item this run does not touch. `research/EVIDENCE.md`
(this morning's researcher pull, ninth on the cache) and `content/QUEUE.md`
(re-ranked the same run) are both read; no new cluster, no status change —
rows #6, #9, #10 still read blocked.

This is at least the fifty-fifth calendar day with no draft produced since
13 October, per `research/editlog/EDITLOG.md`'s unbroken run of "NOTHING
DRAFTED"/"NOTHING TO REVIEW" entries through the 4 December gate run. A
commission is a brief, not a draft, and does not itself need live egress,
so today's fixed-track commission is written in full below regardless; it
cannot clear its facts-needed section until the block lifts.

## Commission: Toronto charity events, week of 7 December 2026

**Slug:** `charity-events-toronto-week-of-2026-12-07`
**Cluster / intent tier:** Fixed weekly Track 1 (`CLIENT.md`). Published
Monday morning; a dated record, not an evergreen page — it supersedes no
earlier issue and is itself superseded by next Monday's. Per `CLIENT.md`'s
dated-record rule, the backlog of unpublished Monday issues since the
block began (weeks of 19/26 October, 2/9/16/23/30 November) is not
reissued; whichever issue drafts first once the block lifts is the live
one.

**The angle, in one sentence:** every approved charity event starting in
the next seven days, grouped by day, each entry stating date, time, place,
what it is and the cost, with no commentary between entries.

**Who it is for:** someone in Toronto deciding what to go to this week —
a donor, a volunteer, a charity's own staff checking whether their event
made the list — who wants a dated schedule, not a write-up of the sector.

**What it must answer:**
1. What events does the `events` table list as approved and starting
   within the next seven days (7-14 December 2026), in date order?
2. For each, what is the date, time, place, what it is, and the cost?
3. Does the event link to its own Eventbrite page?
4. Is the event matched to a charity profile on this site, and does that
   slug resolve against the sitemap/`DATABASE_URL` before it is linked —
   or, where it is not matched, is the organiser named as given rather
   than linked to a guess?
5. Which event is the lead event, so its Eventbrite image can be used as
   the issue's own image, per `CLIENT.md`'s imagery rule for this track?

**Links it must earn:**
- Eventbrite, on every event, no exceptions — `CLIENT.md`'s outbound-link
  rule is not optional here.
- `/profile/<slug>/` for every event matched to a charity, checked against
  the sitemap/`DATABASE_URL` first; an event not matched to a charity names
  the organiser as given, without a link.
- `/charity-events-toronto/` itself, as the hub this issue supports — the
  evergreen page owns "charity events toronto" as the term; this dated
  issue does not compete with it.
- No category-page link; this track does not name a cause category.
- No sister-site link unless a specific event is genuinely tied to a
  torontoproperty.ca neighbourhood (`CLIENT.md`'s sister-sites row) — do
  not force one in.

**Facts needed and where they come from:**
- Every event's date, time, place, description, cost, Eventbrite URL and
  charity match: a direct `events` table query (`DATABASE_URL`), per
  `CLIENT.md`'s figures rule — the database is the only source for this
  track, never an estimate or a remembered list.
- The lead event's Eventbrite image, from the same row.
- Each matched charity's slug, confirmed against the sitemap/DB before
  linking.
Confirmed blocked this session (see Connectivity above): `DATABASE_URL` is
absent and the live site itself is unreachable by any route this session
has. Nothing here can be drafted until one of the two opens up.

**Do not claim:**
- No event not currently in the `events` table as approved — `CLIENT.md`'s
  first rule applies here as much as to the news track: nothing a
  researcher (here, the database) cannot cite.
- No charity profile link not checked live against the sitemap/DB first;
  an unresolved match is named with the organiser's own name, never linked
  to a guess.
- No category-page link of any kind on this track.
- No invented cost, time or place where the row is missing one — say the
  row does not give it, never fill the gap with a plausible guess.
- No unsourced superlative about any event or charity ("the city's biggest
  fundraiser this week") — `CLIENT.md` fault #2.
- No claim about `/charity-events-toronto/` or any other of this site's own
  pages not checked live first — fault #5.
- No bare "real"/"genuine(ly)"/"actually"/"actual" as filler.
- No verb on an object or process (RULINGS 2026-10-18, 2026-11-03,
  2026-11-21, restated 2026-12-06): nothing a page, event, charity or table
  "sits," "holds," "carries," "decides," "shows" or "tells" — name the
  person, or state the fact plainly.
- A failed probe is "I could not reach it," never "it does not exist"
  (RULINGS 2026-11-16) — an event not yet confirmed is unconfirmed, not
  cancelled.
- No commentary or filler between entries — `CLIENT.md`'s own shape rule
  for this track, distinct from the prose faults above.
- No adjectives about the cause. Canadian spelling throughout. Dates in
  full, with the year.

## Carried forward, not re-detailed today (standing evergreen commissions, still blocked)

All three unchanged since their last full detail; re-verified blocked
above, nothing new to add.

- **#9 `donate-furniture-toronto`** — fully re-detailed 25 November
  (commit `2decfd6`). This morning's researcher pull (`EVIDENCE.md`, 7
  Dec) found its question-phrased exact-match term breaking a five-pull
  hold at difficulty 0 (now difficulty 10, volume 70 → 80) — still well
  under the 2 Nov SERP check's incumbents (lowest DR35), so WINNABLE NOW
  is carried forward, not withdrawn, but this is no longer a fresh
  confirmation at KD0. If the writer's block lifts and only one of the
  three queued evergreen clusters can be drafted first, prioritise this
  one; expect a lower click-through than the raw numbers alone imply (an
  AI Overview, a local pack and a PAA box all sit above position 1
  organic).
- **#10 `donate-hair-toronto`** — fully re-detailed 25 November (commit
  `2decfd6`), unchanged since.
- **#6 `volunteer-opportunities-toronto-students`** — fully re-detailed 26
  November (commit `b8f267f`), unchanged since.

Per `EVIDENCE.md`'s 7 Dec pack (ninth pull) and `QUEUE.md`'s same-day
re-rank: no new cluster has surfaced, no row's status changed. Do not add
a fourth evergreen commission — a fourth ready-but-blocked cluster would
only extend a backlog that already cannot be drafted.

## What the last ten EDITLOG entries say the writer keeps getting wrong

Checked `research/editlog/EDITLOG.md`'s tail through the 4 December gate
run: DESIGNER/EDITOR 30 Nov, DESIGNER/EDITOR 1 Dec, WRITER/DESIGNER/EDITOR
2 Dec, WRITER/DESIGNER/GATE 3 Dec, WRITER/DESIGNER/GATE 4 Dec — ten
entries, every one "NOTHING DRAFTED"/"NOTHING TO DESIGN"/"NOTHING TO
REVIEW," because nothing has drafted since 13 October. There is no new
prose fault to add this run. The standing lessons remain the five faults
in `CLIENT.md`, the category-link restriction (R-170), and the
general-ledger rules folded into "Standing rules" below, carried from the
four 13 October gate passes: unsourced superlatives, invented beliefs
about the reader, invented numbers/comparisons, a 200 response treated as
proof an anchor is right, and FAQ-restating H2s. One further note, not
content-related: `main` still holds an unmerged `origin/static-rebuild`
branch (54 commits, last dated 13 October, superseded by the same four
guides already live on `main`), flagged for Richard to confirm safe to
delete — see "For Richard" below, carried unchanged since the 25-27
November gate runs.

## Standing rules for every commission above

Unchanged since 4 November, restated once rather than per brief, and now
including the 6 December general ruling:
- `CLIENT.md`'s five faults (invented reader beliefs, unsourced
  superlatives, invented numbers/comparisons, FAQ-restating H2s, unchecked
  claims about our own site) apply directly.
- Bare-intensifier family ("real"/"genuine(ly)"/"actually"/"actual")
  deleted as filler, never reworded, unless the sentence draws an explicit
  contrast.
- Verb-on-object rule (RULINGS 2026-10-18, 2026-11-03, 2026-11-21,
  restated in Richard's own words 2026-12-06): "find another word first,
  and only use it if it is absolutely the best word" — nothing a page,
  event, charity, story or table "sits," "holds," "carries," "earns,"
  "decides," "wants," "shows" or "tells." Only a person earns, and rarely.
  Name the person, or use has/is/lists plainly.
- No metaphor at any time unless the piece is meant to be creative
  (RULINGS 2026-12-06) — this track has no occasion to be.
- No adjectives about the cause. Canadian spelling throughout.
- Only `/category/social-services/` among category pages, verified for
  that specific charity, never guessed (R-170 still open) — moot for this
  issue, which names no category.
- Every charity named gets its profile link, checked against the
  sitemap/DB before linking; unresolved slugs are named without a link.
- A category, label or taxonomy is a claim (RULINGS 2026-11-01): no
  eligibility stated without a source that actually defines it.
- A failed probe is "I could not reach it," never "it does not exist"
  (RULINGS 2026-11-16).
- No credit line naming the tooling, per RULINGS 2026-11-21: this is the
  agency's work, written in its own voice.

## For Richard

No new `[NEEDS RICHARD]` item on the content itself from this run — the
only open gap is the same operational blocker, not a judgement call.

**Not re-raising R-192 (egress/`DATABASE_URL`) today.** The 1 December
commission re-raised it in full at the seven-week mark and named **8
December — tomorrow** as the next natural re-raise point. Nothing has
changed in the one day since the 4 December commission: same destination
refusal on `curl`, same three absent credentials, same empty
`content/drafts/`. If tomorrow's run finds the same state, that is the
point to re-raise in full, not today.

One item carried from the 25-27 November gate runs, not an escalation:
`origin/static-rebuild` (54 commits, forked and last dated 13 October)
sits unmerged in the repo and appears to be the superseded original build
of the same four guides already live in `content/published/` on `main`.
Confirm it is safe to delete.

R-170 (category-page mapping) and R-335 (Neon monthly compute) remain
separately open on the same todo file, both unaffected by today's run.
