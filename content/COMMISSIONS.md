# Commissions — 15 December 2026 (Tuesday)

Written by the editor, commissioning run. Tuesday is not a fixed-track day
per `CLIENT.md`: Monday (events) and Friday (news) are the two fixed
tracks; on every other day the editor commissions one or two evergreen
guides from `content/QUEUE.md`. Replaces yesterday's (14 December) file in
full.

## Connectivity, checked this session

Independently re-verified rather than trusted from the 14 December
entries: `git fetch origin && git checkout -B main origin/main` landed
clean at `da77224` (yesterday's Editor GATE commit) in this repo and at
`ab386b9` (this morning's fleet log) in `attribute-brain`, working tree
clean in both, no stale local `main`. A presence check (`[ -n "${!v}" ]`
per variable) found `DATABASE_URL`, `ANTHROPIC_API_KEY`,
`RESEND_API_KEY` and `RESEND_WEBHOOK_SECRET` all absent from this
session's environment. `curl -sS -m 10 -o /dev/null -w
"HTTP:%{http_code} exit:%{exitcode}"` to
`https://toronto-charities.ca/charity-events-toronto/` returned exit 56,
`CONNECT tunnel failed, response 403` (HTTP 000); the identical probe
against `https://example.com/` returned the same exit 56 / 403 — the
agent proxy's own diagnostic reads `connect_rejected` ("this session's
network settings don't allow this host") for both, a blanket block, not
a site-specific one, the same signature logged every weekday session
since 21 October (R-192). `ls content/drafts content/approved
content/images` — none of the three exist anywhere in the repo. `ls
research/facts/` still shows exactly the four rows behind the four
published guides, no row for #6, #9 or #10.

Read `research/EVIDENCE.md` (this morning's researcher pull, tenth on the
cache) and `content/QUEUE.md` (re-ranked the same run): no new cluster, no
cannibalisation risk, no status change since 14 December. Checked
`attribute-brain/todo/toronto-charities.md` directly: R-192
(egress/`DATABASE_URL`) and R-170 (category mapping) both still open, no
new update entry on either since the dates already on record. Checked
`attribute-brain/RULINGS.md` through its latest entry (14 December, the
client-editor rulings): none target this site by name, its researcher
brief, its scoring method or its cannibalisation map.

This is at least the sixty-fourth calendar day with no draft produced
since 13 October, per `research/editlog/EDITLOG.md`'s unbroken run of
"NOTHING DRAFTED"/"NOTHING TO REVIEW" entries through the 14 December
gate run. A commission is a brief, not a draft, and does not itself need
live egress, so today's two guide commissions are written in full below
regardless; neither can clear its facts-needed section until the block
lifts.

## Why these two, today

`content/QUEUE.md`'s three `ready`/`commissioned` evergreen clusters (#6,
#9, #10) are all still blocked and all already fully detailed in a prior
commission (#9 and #10 on 25 November, #6 on 26 November). Per
`content-editor.md`'s commissioning role, today's job is to decide what
gets written, not to re-litigate rows nothing has moved on. Of the three,
#9 (`donate-furniture-toronto`) carries the WINNABLE NOW call on today's
SERP-weakness evidence and is named by `EVIDENCE.md` as the one to
prioritise if only one of the three can be drafted first; #10
(`donate-hair-toronto`) is next by raw score (45 vs. #6's 22) and has sat
blocked exactly as long. Both are re-detailed below, re-verified against
today's `QUEUE.md`/`EVIDENCE.md`, not copied unread. #6 is carried forward
one paragraph down, unchanged, not re-detailed — not because it is lower
priority to write, but because nothing about it has changed since 26
November and a third full block today would be the ceremony
`content-engine.md`'s "when the three stages are the answer" ruling warns
against: re-detailing a brief nothing has moved on earns nothing.

## Commission: Where to donate furniture in Toronto

**Slug:** `donate-furniture-toronto`
**Cluster / intent tier:** Evergreen Track 3 (`CLIENT.md`), queue row #9.
Re-verified today: "where to donate furniture toronto" holds KD10/vol90
for a second consecutive Ahrefs pull (7 Dec → 14 Dec), confirming the 7
December break from a five-pull KD0 hold was not a blip. KD10 stays far
below every organic incumbent named in the 2 Nov live SERP check (lowest
DR35; the real constraint there is an AI Overview, a three-pack local
pack and a PAA box outranking the first organic result, not a strong
competitor). WINNABLE NOW carried forward; one more matching read would
clear this cache's own three-pull settle bar, but that is a researcher
question, not a reason to hold the commission.

**The angle, in one sentence:** a dated, specific answer to "where can I
donate furniture in Toronto this week" — which charities take it, pickup
versus drop-off, and what condition they require, each claim backed by
that charity's own page.

**Who it is for:** someone with furniture to get rid of this week,
deciding between a charity pickup and a landfill run, who wants a
specific answer before they move anything.

**What it must answer:**
1. Which Toronto-area charities accept furniture donations?
2. For each: pickup or drop-off, and what the difference costs the donor
   (time, a scheduled visit, driving it in themselves)?
3. What condition does each charity require (clean, working, no stains,
   specific items excluded)?
4. Does the charity issue a tax receipt, and under what condition?
5. Where a charity's slug does not resolve on the live site or sitemap,
   is it named without a link rather than guessed?

**Links it must earn:**
- Every charity named → its `/profile/<slug>/`, slug confirmed against
  the live sitemap or database first; an unresolved slug is named
  without a link.
- `/category/social-services/` only where the named charity is actually
  filed there, verified per-charity — no other category page (R-170
  still open).
- The charity's own donation page, where it states pickup/drop-off terms
  or condition requirements — `CLIENT.md`'s outbound-link rule.
- No sister-site link unless a specific charity's furniture program is
  genuinely tied to a torontoproperty.ca neighbourhood; do not force one
  in.

**Facts needed and where they come from:**
- Which charities take furniture and their pickup/drop-off terms — each
  charity's own site, fetched live; no CRA bulk-import field states this.
- Tax-receipt terms — the charity's own page; never assumed.
- Each named charity's slug, confirmed against the live sitemap or `DB`
  before linking.
Confirmed blocked this session (see Connectivity above): neither
`DATABASE_URL` nor general web egress is reachable. Nothing here can be
drafted until one of the two opens.

**Do not claim:**
- No charity's furniture program runs faster, more often, or more
  reliably than another's — no source ranks them against each other.
- No promise of same-day or free pickup unless that specific charity's
  own page states it.
- No tax-receipt minimum dollar figure unless sourced to that charity.
- No unsourced superlative ("the city's biggest furniture bank") —
  `CLIENT.md` fault.
- No bare "real"/"genuine(ly)"/"actually"/"actual" as filler.
- No verb on an object or process (RULINGS 2026-10-18, 2026-11-03,
  2026-11-21, 2026-12-06): nothing a charity, program or page "sits,"
  "holds," "carries," "decides," "shows" or "tells" — name the person, or
  state the fact plainly.
- No metaphor at any time (RULINGS 2026-12-06).
- A failed probe is "I could not reach it," never "it does not exist"
  (RULINGS 2026-11-16).
- No category-page link beyond `/category/social-services/`, and only
  where verified for that specific charity (R-170).

## Commission: Where to donate hair in Toronto

**Slug:** `donate-hair-toronto`
**Cluster / intent tier:** Evergreen Track 3 (`CLIENT.md`), queue row #10.
Re-verified today: "donate hair toronto" stands at vol 90 / KD 1 on
`content/QUEUE.md`, unchanged since the 13 October all-terms pull and not
in today's eight question-phrased seed keywords, so nothing moved it this
run — the row's score (45) is the second-highest of the three blocked
clusters, after #6 (22) and ahead of #9 (9), though #9 carries the
stronger SERP-weakness case per `EVIDENCE.md`.

**The angle, in one sentence:** which Toronto-area charities accept hair
donations for wigs, the length and condition they require, and whether to
mail it in or drop it off.

**Who it is for:** someone about to get a haircut who wants to donate the
cut length rather than throw it out, and needs the rules before the
appointment, not after.

**What it must answer:**
1. Which charities accept hair donations in or serving Toronto?
2. What is the minimum length each requires, and does each one accept
   grey or chemically treated hair?
3. Mail-in or in-person — what does each charity actually ask for?
4. Does the donated hair become a wig for a specific group (e.g., cancer
   patients, people with alopecia), per that charity's own page?
5. Where a charity's slug does not resolve on the live site, is it named
   without a link rather than guessed?

**Links it must earn:**
- Every charity named → its `/profile/<slug>/`, slug confirmed first.
- `/category/social-services/` only where verified for that specific
  charity (R-170).
- The charity's own donation page, where it states length/condition
  rules or mail-in instructions.
- No sister-site link unless a genuine torontoproperty.ca tie exists; do
  not force one in.

**Facts needed and where they come from:**
- Each named charity's own donation page for its length, condition and
  mail-in/in-person rules — live fetch required; no database field
  covers this.
- Which specific group the hair becomes a wig for, per that charity's own
  page — never assumed from the charity's general mission.
- Each named charity's slug, confirmed against the live sitemap or `DB`
  before linking.
Confirmed blocked this session (see Connectivity above): same block as
above. Nothing here can be drafted until `DATABASE_URL` or general web
egress opens.

**Do not claim:**
- No charity's wig turnaround time or recipient count unless that
  charity states it.
- No claim that one program is "the" main Toronto option without a
  source ranking them against each other.
- No unsourced superlative about any program.
- No bare "real"/"genuine(ly)"/"actually"/"actual" as filler.
- No verb on an object or process (same rule as above) — nothing a
  charity, program or page "sits," "holds," "carries," "decides,"
  "shows" or "tells."
- No metaphor at any time (RULINGS 2026-12-06).
- A failed probe is "I could not reach it," never "it does not exist"
  (RULINGS 2026-11-16).
- No category-page link beyond `/category/social-services/`, verified
  per-charity (R-170).

## Carried forward, not re-detailed today

- **#6 `volunteer-opportunities-toronto-students`** — fully re-detailed 26
  November (commit `b8f267f`), unchanged since: nothing in
  `research/EVIDENCE.md` or `content/QUEUE.md` moved this row this run.
  Angle: Toronto volunteer opportunities aimed at or open to students
  (community-service-hour eligible where stated), dated and specific.
  Reader: a student or parent looking for a placement that counts toward
  a school's volunteer-hour requirement. Must answer: which charities
  take student volunteers; whether they issue community-service-hour
  confirmation letters; age minimums; how to apply. Same link rules,
  facts-needed route (each charity's own volunteer page, live fetch
  required) and do-not-claim list (no hour-confirmation policy unless
  sourced to that charity; no "ideal for students" without the charity's
  own page naming a youth/student stream; no invented age minimum) as
  its last full detail. Still blocked on the same egress/`DATABASE_URL`
  fault.

Per `EVIDENCE.md`'s 14 December pack (tenth pull, unchanged by today's
`QUEUE.md` re-rank): no new cluster has surfaced, no row's status
changed. Do not add a fourth evergreen commission — a fourth
ready-but-blocked cluster would only extend a backlog that already
cannot be drafted.

## What the last ten EDITLOG entries say the writer keeps getting wrong

Checked `research/editlog/EDITLOG.md`'s tail through the 14 December gate
run: WRITER/DESIGNER/GATE 8 Dec through 11 Dec, WRITER/DESIGNER/GATE 14
Dec — every one "NOTHING DRAFTED"/"NOTHING TO DESIGN"/"NOTHING TO
REVIEW," because nothing has drafted since 13 October. There is no new
prose fault to add this run. The standing lessons remain the five faults
in `CLIENT.md` (unsourced superlatives, invented beliefs about the
reader, invented numbers/comparisons, unchecked claims about our own
site, FAQ-restating H2s), the category-link restriction (R-170), and the
general-ledger rules folded into "Standing rules" below.

## Standing rules for every commission above

Unchanged since 4 November, including the 6 December general rulings:
- `CLIENT.md`'s five faults apply directly.
- Bare-intensifier family ("real"/"genuine(ly)"/"actually"/"actual")
  deleted as filler, never reworded, unless the sentence draws an
  explicit contrast.
- Verb-on-object rule (RULINGS 2026-10-18, 2026-11-03, 2026-11-21,
  restated in Richard's own words 2026-12-06): "find another word first,
  and only use it if it is absolutely the best word" — nothing a page,
  charity, program or table "sits," "holds," "carries," "earns,"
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

**R-192 (egress/`DATABASE_URL`), re-raised in full — today is the named
re-raise point.** The 11 and 14 December commission runs both named 15
December as the point to re-raise this in full rather than log it a
further time in passing; today is that date, and nothing has changed in
the intervening days to answer it. The state, confirmed independently
this session: `DATABASE_URL`, `ANTHROPIC_API_KEY`, `RESEND_API_KEY` and
`RESEND_WEBHOOK_SECRET` are all absent from this session's environment;
every destination this session tried over `curl` — the live site and a
neutral control host alike — gets a blanket `connect_rejected` / HTTP 403
from the agent proxy, not a site-specific or DNS failure; `content/drafts/`
has not existed since before 13 October; this is at least the
sixty-fourth calendar day running with zero drafts produced. The
decision has been the same since it was first raised 16 October: either
this session type gets general web egress, or `DATABASE_URL` is
provisioned to it, or both. Nothing this editor, the researcher, the
writer, the designer or the gate can do resolves it from inside a
session — it is a network-policy or credential-provisioning setting on
the account running these cloud sessions. **[NEEDS RICHARD: decide
whether to provision general web egress to this session type, provision
`DATABASE_URL`, or both — three evergreen clusters (#6, #9, #10) and
every weekly Track 1/2 issue since 13 October stay undrafted until one
of the three happens.]**

**Carried, not re-raised a third time in its own right:
`attribute-brain/todo/toronto-charities.md`'s R-192 ledger itself still
has no update entry for 8 December**, even though `EDITLOG.md` records
that day's Commission run as having re-raised the item in full and set
15 December as the next point — the date this entry now acts on. 10, 11
and 14 December all flagged the same gap without it closing. **[NEEDS
RICHARD / FLAG: confirm whether the 15 December re-raise date was your
own decision or an unverified carry-forward, and whether it belongs on
R-192's own ledger.]**

**Carried from the 25-27 November gate runs, unchanged:**
`origin/static-rebuild` (54 commits, forked and last dated 13 October,
confirmed still present on `origin` this session) sits unmerged in the
repo and appears to be the superseded original build of the same four
guides already live in `content/published/` on `main`. **[NEEDS RICHARD:
confirm it is safe to delete.]**

R-170 (category-page mapping) remains separately open on the same todo
file, unaffected by today's run.
