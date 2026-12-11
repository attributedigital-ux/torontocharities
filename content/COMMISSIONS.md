# Commissions — 11 December 2026 (Friday)

Written by the editor, commissioning run. Friday is a fixed-track day per
`CLIENT.md`: "Toronto charity news this week" is due today (Track 2).
Monday (events) is the other fixed day; the queue rotation (#6, #9, #10)
is carried forward unchanged below, not re-detailed, since nothing on any
of the three has changed since 25-26 November.

## Connectivity, checked this session

Independently re-verified rather than trusted from the 10 December
entries: `git fetch origin && git checkout -B main origin/main` (routine
startup rule) landed clean at `27bc996` (10 Dec editor gate) in this repo
and `9441e33` in `attribute-brain`, working tree clean in both, no stale
local `main`. A presence check (`[ -n "${!v}" ]` per variable) found
`DATABASE_URL`, `ANTHROPIC_API_KEY` and `RESEND_API_KEY` all absent from
this session's environment. `curl -sS -m 10 -o /dev/null -w
"HTTP:%{http_code} exit:%{exitcode}"` to `https://toronto-charities.ca/`
returned exit 56, `CONNECT tunnel failed, response 403` (HTTP 000); the
identical probe against `https://example.com/` returned the same exit 56 /
403 — a blanket proxy block, not a site-specific one, the same
`connect_rejected` shape logged every weekday session since 21 October
(R-192). `ls content/drafts content/approved content/images` — none of the
three exist anywhere in the repo.

Checked `attribute-brain/todo/toronto-charities.md` directly: R-192
(egress/`DATABASE_URL`) and R-170 (category mapping) both still open. The
most recent update on R-192's own ledger is 7 December (the Monday-events
block); the 8 December entries on `research/editlog/EDITLOG.md` state that
day's Commission run moved the next re-raise point to 15 December, but — as
the 10 December Commission run already flagged — no matching update entry
exists on this todo item itself for 8 December. That gap is unchanged
today; not re-flagging it a second time, see "For Richard" below. R-335
(Neon monthly compute) was closed by check 10 December, unrelated to this
fault. `attribute-brain/raw/` has nothing dated after 6 December naming
this site. `attribute-brain/RULINGS.md`'s tail (through 10 December — the
Anchor Point client-words ruling) carries nothing bearing on this site's
brief, scoring method or cannibalisation map. `research/EVIDENCE.md` (7
December pull, ninth on this cache) and `content/QUEUE.md` (re-ranked the
same day) are both unchanged since yesterday's read: no new cluster, no
status change, rows #6, #9, #10 still read blocked.

This is at least the sixtieth calendar day since the last live publish (13
October 2026 to 11 December 2026), per `research/editlog/EDITLOG.md`'s
unbroken run of "NOTHING DRAFTED"/"NOTHING TO REVIEW" entries. A commission
is a brief, not a draft, and does not itself need live egress, so today's
fixed-track commission is written in full below regardless; it cannot
clear its facts-needed section until the block lifts.

## Commission: Toronto charity news, 11 December 2026

**Slug:** `toronto-charity-news-2026-12-11`
**Cluster / intent tier:** Fixed weekly Track 2 (`CLIENT.md`). Published
Friday; a dated record, not an evergreen page — it supersedes no earlier
issue and is itself superseded by next Friday's. Per `CLIENT.md`'s
dated-record rule, the backlog of unpublished Friday issues since the
block began (16/23/30 October; 6/13/20/27 November; 4 December) is not
reissued; whichever issue drafts first once the block lifts is the live
one.

**The angle, in one sentence:** what actually happened this week at a GTA
charity, nonprofit, food bank, fundraiser or foundation, each item a fact
with a named outlet behind it, five to twelve items, no commentary between
them.

**Who it is for:** someone in Toronto — a donor, a charity's own staff
checking whether their organisation got covered, a reporter or researcher
scanning the week — who wants a dated list of what happened, not an essay
about the sector.

**What it must answer:**
1. What concrete thing happened this week — an announcement, a funding
   award, a closure, a leadership change, a campaign result, a controversy
   — at a specific GTA charity, nonprofit, food bank, fundraiser or
   foundation?
2. Which outlet reported it, and on what date, so the item can carry a
   working outbound link to the actual story (Toronto Star, CBC Toronto,
   CP24, Globe and Mail, BlogTO, Toronto Life, The Philanthropist, Future
   of Good, CharityVillage, or Google News RSS for the named search terms
   per `CLIENT.md`)?
3. Is the charity named one with a profile on this site, and does its slug
   resolve against the sitemap/`DATABASE_URL` before it is linked?
4. Is this genuinely new this week, not a story this issue or an earlier
   week's issue already carried?
5. Does the item belong here at all, or is it actually an event listing
   (which goes to the events source list for the Monday track and never
   into this issue, per `CLIENT.md`)?

**Links it must earn:**
- The reporting outlet, on every item, no exceptions — `CLIENT.md`'s
  outbound-link rule is not optional here.
- `/profile/<slug>/` for the charity named in every item, checked against
  the sitemap/`DATABASE_URL` first; a charity whose slug does not resolve
  is named without a link.
- `/category/social-services/` only where the specific charity named is
  verified in that category; no other category page (R-170 still open).
- No sister-site link unless an item is genuinely tied to a
  torontoproperty.ca neighbourhood (`CLIENT.md`'s sister-sites row) — do
  not force one in.

**Facts needed and where they come from:**
- Every item's substance: a live read of Google News RSS for "Toronto
  charity", "Toronto nonprofit", "Toronto food bank", "Toronto fundraiser",
  "Toronto foundation", plus the nine named outlets' own feeds. Nothing
  here is in the CRA bulk-import data or the database; it is this week's
  news, full stop.
- Every charity's slug and category: a `DATABASE_URL` query or a live
  sitemap check, never assumed from a familiar name.
Both routes are confirmed blocked this session (see Connectivity above).
Nothing here can be drafted until the block lifts.

**Do not claim:**
- No item without a story a researcher can cite to a named outlet —
  `CLIENT.md`'s first rule: "Nothing a researcher cannot cite to an
  outlet. No outlet, no item."
- No event description inside this issue. An event belongs in the Monday
  events track's source list, never here, even if it is the only thing
  found this week about a given charity.
- No invented reaction, quote, or motive attributed to a charity beyond
  what the outlet actually reported.
- No charity profile link not checked live against the sitemap/DB first;
  an unresolved slug is named, never linked to a guess.
- No unsourced superlative about any charity or story ("the biggest story
  this week," "the most generous donor") — `CLIENT.md` fault.
- No invented count, dollar figure, or comparison not stated by the outlet
  itself — `CLIENT.md` fault.
- No category-page link besides `/category/social-services/`, and only
  once verified for the specific charity named (R-170).
- No claim about this site's own pages not checked live first —
  `CLIENT.md` fault.
- No bare "real"/"genuine(ly)"/"actually"/"actual" as filler.
- No verb on an object or process (RULINGS 2026-10-18, 2026-11-03,
  2026-11-21, restated 2026-12-06): nothing a page, story or charity
  "sits," "holds," "carries," "decides," "shows" or "tells" — name the
  person, or state the fact plainly.
- No metaphor at any time (RULINGS 2026-12-06) — this surface has no
  occasion to be creative.
- A failed probe is "I could not reach it," never "it does not exist"
  (RULINGS 2026-11-16) — a story not yet checked is unconfirmed, not
  nonexistent.
- No adjectives about the cause. Canadian spelling throughout. Dates in
  full, with the year.

## Carried forward, not re-detailed today (standing evergreen commissions, still blocked)

All three unchanged since their last full detail; re-verified blocked
above, nothing new to add.

- **#9 `donate-furniture-toronto`** — fully re-detailed 25 November
  (commit `2decfd6`). WINNABLE NOW carried forward per the 7 December
  researcher pull (its exact-match question keyword moved to KD10/vol80
  after five pulls flat at KD0/vol70 — still well under the 2 Nov SERP
  check's incumbents, lowest DR35, but no longer a fresh KD0 confirmation).
  If the writer's block lifts and only one of the three queued evergreen
  clusters can be drafted first, prioritise this one; expect a lower
  click-through than the raw numbers alone imply (an AI Overview, a local
  pack and a PAA box all sit above position 1 organic).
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

Per `EVIDENCE.md`'s 7 December pack and `QUEUE.md`'s 7 December re-rank:
no new cluster has surfaced since, the ninth pull running with this
result. Do not add a fourth evergreen commission — a fourth
ready-but-blocked cluster would only extend a backlog that already cannot
be drafted.

## What the last ten EDITLOG entries say the writer keeps getting wrong

Checked `research/editlog/EDITLOG.md`'s tail through yesterday's (10
December) gate run: WRITER/DESIGNER/GATE 2 Dec, WRITER/DESIGNER/GATE 3
Dec, WRITER/DESIGNER/GATE 4 Dec, WRITER/DESIGNER/GATE 7 Dec,
COMMISSION/DESIGNER/GATE 8 Dec, DESIGNER/GATE 9 Dec, COMMISSION/DESIGNER/
GATE 10 Dec — every one "NOTHING DRAFTED"/"NOTHING TO DESIGN"/"NOTHING TO
REVIEW," because nothing has drafted since 13 October. There is no new
prose fault to add this run. The standing lessons remain the five faults
in `CLIENT.md` (unsourced superlatives, invented beliefs about the reader,
invented numbers/comparisons, unchecked claims about our own site,
FAQ-restating H2s), the category-link restriction (R-170), and the
general-ledger rules folded into "Standing rules" below. One further note,
not content-related, carried unchanged since late November: `main` still
holds an unmerged `origin/static-rebuild` branch (54 commits, last dated
13 October, superseded by the same four guides already live on `main`),
flagged for Richard to confirm safe to delete.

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

No new `[NEEDS RICHARD]` item on the content itself from this run — the
only open gap is the same operational blocker, not a judgement call.

**Not re-raising R-192 (egress/`DATABASE_URL`) today.** The 8 December
commission named 15 December as the next re-raise point, four days out;
nothing has changed since (same destination refusal on `curl`, same three
absent credentials, same empty `content/drafts/`). The already-flagged
gap stands too: `research/editlog/EDITLOG.md`'s 8 December entries say
that day's Commission run re-raised R-192 in full and moved the point to
15 December, but no matching update entry exists on `attribute-brain/
todo/toronto-charities.md` itself. **[NEEDS RICHARD / FLAG, carried from
10 December: confirm whether the 15 December re-raise date was his
decision or an unverified carry-forward, and whether it belongs on
R-192's own ledger.]** The decision itself is unchanged since 16 October:
either this session type gets general web egress, or `DATABASE_URL` is
provisioned to it, or both.

R-170 (category-page mapping) remains separately open on the same todo
file, unaffected by today's run. The unmerged `origin/static-rebuild`
branch (noted above) still awaits his confirmation to delete.
