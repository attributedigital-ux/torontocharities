# Commissions — 14 December 2026 (Monday)

Written by the editor, commissioning run. Monday is a fixed-track day per
`CLIENT.md`: "This week's charity events in Toronto" is due today (Track
1). Friday (news) is the other fixed day; the queue rotation (#6, #9, #10)
is carried forward unchanged below, not re-detailed, since nothing on any
of the three has changed since 25-26 November.

## Connectivity, checked this session

Independently re-verified rather than trusted from the 11 December
entries: `git fetch origin && git checkout -B main origin/main` (routine
startup rule) landed clean at `34566ec` (today's Researcher commit, tenth
Ahrefs pull) in this repo and `bb55741` in `attribute-brain`, working tree
clean in both, no stale local `main`. A presence check (`[ -n "${!v}" ]`
per variable) found `DATABASE_URL`, `ANTHROPIC_API_KEY` and
`RESEND_API_KEY` all absent from this session's environment. `curl -sS -m
10 -o /dev/null -w "HTTP:%{http_code} exit:%{exitcode}"` to
`https://toronto-charities.ca/charity-events-toronto/` returned exit 56,
`CONNECT tunnel failed, response 403` (HTTP 000); the identical probe
against `https://example.com/` returned the same exit 56 / 403 — a
blanket proxy block, not a site-specific one, the same `connect_rejected`
shape logged every weekday session since 21 October (R-192). `ls
content/drafts content/approved content/images` — none of the three exist
anywhere in the repo. `ls research/facts/` still shows exactly the four
rows behind the four published guides, no row for #6, #9, #10, or for
today's events issue.

Checked `attribute-brain/todo/toronto-charities.md` directly: R-192
(egress/`DATABASE_URL`) and R-170 (category mapping) both still open. The
most recent update entry on R-192's own ledger remains 7 December, naming
8 December as the next re-raise point; as the 10 and 11 December
Commission runs both flagged, no matching update entry exists for 8
December itself even though `research/editlog/EDITLOG.md` records that
day's Commission run as having re-raised it in full and moved the point to
15 December — tomorrow. That record-keeping gap is unchanged today; not
re-flagging it a third time in its own right, see "For Richard" below, but
carrying it forward since it is still open. `research/EVIDENCE.md` (this
morning's researcher pull, tenth on the cache) and `content/QUEUE.md`
(re-ranked the same run) are both read: no new cluster, no cannibalisation
risk, no status change — rows #6, #9, #10 still read blocked. Row #4's
KD3 reading and row #9's second consecutive KD10 reading are keyword-tool
drift inside already-covered/already-commissioned rows, per `EVIDENCE.md`'s
own "what not to write" section; neither changes a commission below.

This is at least the sixty-third calendar day with no draft produced since
13 October, per `research/editlog/EDITLOG.md`'s unbroken run of "NOTHING
DRAFTED"/"NOTHING TO REVIEW" entries through the 11 December gate run. A
commission is a brief, not a draft, and does not itself need live egress,
so today's fixed-track commission is written in full below regardless; it
cannot clear its facts-needed section until the block lifts.

## Commission: Toronto charity events, week of 14 December 2026

**Slug:** `charity-events-toronto-week-of-2026-12-14`
**Cluster / intent tier:** Fixed weekly Track 1 (`CLIENT.md`). Published
Monday morning; a dated record, not an evergreen page — it supersedes no
earlier issue and is itself superseded by next Monday's. Per `CLIENT.md`'s
dated-record rule, the backlog of unpublished Monday issues since the
block began (weeks of 19/26 October; 2/9/16/23/30 November; 7 December)
is not reissued; whichever issue drafts first once the block lifts is the
live one.

**The angle, in one sentence:** every approved charity event the live
`/charity-events-toronto/` page lists as starting in the next seven days,
grouped by day, each entry stating date, time, place, what it is and the
cost, with no commentary between entries.

**Who it is for:** someone in Toronto deciding what to go to this week —
a donor, a volunteer, a charity's own staff checking whether their event
made the list — who wants a dated schedule, not a write-up of the sector.

**What it must answer:**
1. What events does `https://toronto-charities.ca/charity-events-toronto/`
   list as starting within the next seven days (14-21 December 2026), in
   date order?
2. For each, what is the date, time, place, what it is, and the cost?
3. Does the event link to its own Eventbrite page?
4. Is the event matched to a charity profile on this site, and does that
   slug resolve against the live site before it is linked — or, where it
   is not matched, is the organiser named as given rather than linked to
   a guess?
5. Which event is the lead event, so its Eventbrite image can be used as
   the issue's own image, per `CLIENT.md`'s imagery rule for this track?

**Links it must earn:**
- Eventbrite, on every event, no exceptions — `CLIENT.md`'s outbound-link
  rule is not optional here.
- `/profile/<slug>/` for every event matched to a charity, checked against
  the live site first; an event not matched to a charity names the
  organiser as given, without a link.
- `/charity-events-toronto/` itself, as the hub this issue supports — the
  evergreen page owns "charity events toronto" as the term; this dated
  issue does not compete with it.
- No category-page link; this track does not name a cause category.
- No sister-site link unless a specific event is genuinely tied to a
  torontoproperty.ca neighbourhood (`CLIENT.md`'s sister-sites row) — do
  not force one in.

**Facts needed and where they come from:**
- Every event's date, time, place, description, cost, Eventbrite URL and
  charity match: a live read of
  `https://toronto-charities.ca/charity-events-toronto/` (the source this
  task names) or, as `CLIENT.md`'s figures rule prefers, a direct `events`
  table query via `DATABASE_URL` — never an estimate or a remembered list.
- The lead event's Eventbrite image, from the same source.
- Each matched charity's slug, confirmed against the live site before
  linking.
Confirmed blocked this session (see Connectivity above): `DATABASE_URL` is
absent and the live site itself is unreachable by any route this session
has. Nothing here can be drafted until one of the two opens up.

**Do not claim:**
- No event not currently live on `/charity-events-toronto/` or in the
  `events` table — `CLIENT.md`'s first rule applies here as much as to the
  news track: nothing a researcher (here, the live page or the database)
  cannot cite.
- No charity profile link not checked live against the site first; an
  unresolved match is named with the organiser's own name, never linked to
  a guess.
- No category-page link of any kind on this track.
- No invented cost, time or place where the source is missing one — say
  the source does not give it, never fill the gap with a plausible guess.
- No unsourced superlative about any event or charity ("the city's biggest
  fundraiser this week") — `CLIENT.md` fault.
- No claim about `/charity-events-toronto/` or any other of this site's own
  pages not checked live first — `CLIENT.md` fault.
- No bare "real"/"genuine(ly)"/"actually"/"actual" as filler.
- No verb on an object or process (RULINGS 2026-10-18, 2026-11-03,
  2026-11-21, restated 2026-12-06): nothing a page, event, charity or table
  "sits," "holds," "carries," "decides," "shows" or "tells" — name the
  person, or state the fact plainly.
- No metaphor at any time (RULINGS 2026-12-06) — this track has no
  occasion to be creative.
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
  (commit `2decfd6`). WINNABLE NOW carried forward: today's researcher
  pull (`EVIDENCE.md`, tenth pull) found its question-phrased exact-match
  term holding KD10/vol90 for a second consecutive pull, confirming the
  7 December break from a five-pull KD0 hold was not a blip — still well
  under the 2 Nov SERP check's incumbents (lowest DR35). If the writer's
  block lifts and only one of the three queued evergreen clusters can be
  drafted first, prioritise this one; expect a lower click-through than
  the raw numbers alone imply (an AI Overview, a local pack and a PAA box
  all sit above position 1 organic).
  - Angle: a dated, specific answer to "where to donate furniture in
    Toronto" — which charities take it, in what condition, pickup vs.
    drop-off.
  - Reader: someone with furniture to get rid of this week, deciding
    between a charity pickup and a landfill run.
  - Must answer: which charities accept furniture donations; pickup or
    drop-off, and the difference; what condition is required; whether a
    tax receipt is issued.
  - Links it must earn: every charity named → its `/profile/<slug>/`
    (slug confirmed against the live sitemap/DB first — unconfirmed means
    named without a link); `/category/social-services/` only if the
    named charity is actually filed there; no other category page
    (R-170).
  - Facts needed, and source: which charities take furniture and their
    pickup/drop-off terms — from each charity's own site, fetched live, or
    the `charities`/`events` tables; no CRA bulk-import field states this.
  - Do NOT claim: no charity's furniture program runs faster or more often
    than a competitor's (no source ranks them); no promise of same-day or
    free pickup unless that charity's own page states it; no tax-receipt
    minimum dollar figure unless sourced to that charity.
- **#10 `donate-hair-toronto`** — fully re-detailed 25 November (commit
  `2decfd6`), unchanged since.
  - Angle: which Toronto-area charities accept hair donations for wigs,
    the length and condition they require, and how to send or drop it off.
  - Reader: someone about to get a haircut who wants to donate the cut
    length rather than throw it out.
  - Must answer: which charities accept hair donations; minimum length and
    any treatment restrictions (colour, grey, chemically treated); mail-in
    vs. in-person; whether the hair becomes a wig for a specific group
    (e.g., cancer patients, alopecia).
  - Links it must earn: every charity named → its `/profile/<slug>/`
    (slug confirmed first); no category page beyond social-services if
    verified.
  - Facts needed, and source: each named charity's own donation page for
    its length/condition rules — live fetch required; no database field
    covers this.
  - Do NOT claim: no charity's wig turnaround time or recipient count
    unless that charity states it; no claim that one program is "the"
    main Toronto option without a source ranking them.
- **#6 `volunteer-opportunities-toronto-students`** — fully re-detailed
  26 November (commit `b8f267f`), unchanged since.
  - Angle: Toronto volunteer opportunities aimed at or open to students
    (community-service-hour eligible where stated), dated and specific.
  - Reader: a student (or a parent) looking for a placement that counts
    toward a school's volunteer-hour requirement.
  - Must answer: which charities take student volunteers; whether they
    issue community-service-hour confirmation letters; age minimums;
    how to apply.
  - Links it must earn: every charity named → its `/profile/<slug>/`
    (slug confirmed first); `/category/social-services/` only where
    verified.
  - Facts needed, and source: each charity's own volunteer page for
    age minimum and hour-confirmation policy — live fetch required.
  - Do NOT claim: no charity's hour-confirmation policy stated unless
    sourced to that charity directly; no claim a program is "ideal for
    students" without the charity's own page naming a youth/student
    stream; no invented age minimum.

Per `EVIDENCE.md`'s 14 December pack (tenth pull) and `QUEUE.md`'s same-day
re-rank: no new cluster has surfaced, no row's status changed. Do not add
a fourth evergreen commission — a fourth ready-but-blocked cluster would
only extend a backlog that already cannot be drafted.

## What the last ten EDITLOG entries say the writer keeps getting wrong

Checked `research/editlog/EDITLOG.md`'s tail through the 11 December gate
run: WRITER/DESIGNER/GATE 2 Dec, WRITER/DESIGNER/GATE 3 Dec,
WRITER/DESIGNER/GATE 4 Dec, WRITER/DESIGNER/GATE 7 Dec,
COMMISSION/DESIGNER/GATE 8 Dec, DESIGNER/GATE 9 Dec,
COMMISSION/DESIGNER/GATE 10 Dec, COMMISSION/WRITER/DESIGNER/GATE 11 Dec —
every one "NOTHING DRAFTED"/"NOTHING TO DESIGN"/"NOTHING TO REVIEW,"
because nothing has drafted since 13 October. There is no new prose fault
to add this run. The standing lessons remain the five faults in
`CLIENT.md` (unsourced superlatives, invented beliefs about the reader,
invented numbers/comparisons, unchecked claims about our own site,
FAQ-restating H2s), the category-link restriction (R-170), and the
general-ledger rules folded into "Standing rules" below. One further note,
not content-related, carried unchanged since late November:
`origin/static-rebuild` (54 commits, last dated 13 October) remains
unmerged in the repo, still appearing to be the superseded original build
of the same four guides already live on `main` — flagged for Richard to
confirm safe to delete, see "For Richard" below.

## Standing rules for every commission above

Unchanged since 4 November, including the 6 December general rulings:
- `CLIENT.md`'s five faults apply directly.
- Bare-intensifier family ("real"/"genuine(ly)"/"actually"/"actual")
  deleted as filler, never reworded, unless the sentence draws an
  explicit contrast.
- Verb-on-object rule (RULINGS 2026-10-18, 2026-11-03, 2026-11-21,
  restated in Richard's own words 2026-12-06): "find another word first,
  and only use it if it is absolutely the best word" — nothing a page,
  event, charity, story or table "sits," "holds," "carries," "earns,"
  "decides," "wants," "shows" or "tells." Only a person earns, and
  rarely. Name the person, or use has/is/lists plainly.
- No metaphor at any time unless the piece is meant to be creative
  (RULINGS 2026-12-06) — this surface has no occasion to be.
- The line under a heading moves the reader on; it does not describe the
  thing back to them (RULINGS 2026-12-06) — applies to any dek or lede
  these guides carry once drafted.
- No adjectives about the cause. Canadian spelling throughout.
- Only `/category/social-services/` among category pages, verified for
  that specific charity, never guessed (R-170 still open) — moot for
  today's events issue, which names no category.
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

**Not re-raising R-192 (egress/`DATABASE_URL`) today.** 15 December —
tomorrow — is already the named re-raise point (per the 8 December
commission's own account; see the record-keeping gap below). Nothing has
changed in the three days since the 11 December commission: same
destination refusal on `curl`, same three absent credentials, same empty
`content/drafts/`. If tomorrow's run finds the same state, that is the
point to re-raise in full, not today.

**Carried, not re-raised a third time: `attribute-brain/todo/
toronto-charities.md`'s R-192 ledger itself has no update entry for 8
December**, even though `EDITLOG.md` records that day's Commission run as
having re-raised the item in full and set 15 December as the next point.
10 and 11 December both flagged this same gap. **[NEEDS RICHARD / FLAG,
carried from 10/11 December: confirm whether the 15 December re-raise date
was his decision or an unverified carry-forward, and whether it belongs on
R-192's own ledger.]** The underlying decision is unchanged since 16
October: either this session type gets general web egress, or
`DATABASE_URL` is provisioned to it, or both.

One item carried from the 25-27 November gate runs, not an escalation:
`origin/static-rebuild` (54 commits, forked and last dated 13 October)
sits unmerged in the repo and appears to be the superseded original build
of the same four guides already live in `content/published/` on `main`.
**[NEEDS RICHARD: confirm it is safe to delete.]**

R-170 (category-page mapping) remains separately open on the same todo
file, unaffected by today's run.
