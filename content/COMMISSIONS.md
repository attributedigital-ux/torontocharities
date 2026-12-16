# Commissions — 16 December 2026 (Wednesday)

Written by the editor, commissioning run. Wednesday is not a fixed-track
day per `CLIENT.md`: Monday (events) and Friday (news) are the two fixed
tracks; on every other day the editor commissions one or two evergreen
guides from `content/QUEUE.md`. Replaces yesterday's (15 December) file
in full.

## Connectivity, checked this session

Independently re-verified rather than trusted from the 15 December
entries: `git log` in this repo shows `01d157f` (yesterday's Editor GATE
commit) as the latest commit, working tree clean, nothing to commit
before this run. A presence check (`env | grep -E
'^(DATABASE_URL|ANTHROPIC_API_KEY|RESEND_API_KEY|RESEND_WEBHOOK_SECRET)='`)
found all four absent from this session's environment. `curl -sS -m 10 -o
/dev/null -w "HTTP:%{http_code} exit:%{exitcode}"` to
`https://toronto-charities.ca/` and a neutral control host
(`https://example.com/`) both returned exit 56, `CONNECT tunnel failed,
response 403` (HTTP 000); the agent proxy's own diagnostic reads
`connect_rejected` ("this session's network settings don't allow this
host") for both — the identical blanket block, not a site-specific one,
logged every weekday session since 21 October (R-192). `ls content/drafts
content/approved content/images` — none of the three exist. `ls
research/facts/` still shows exactly the four rows behind the four
published guides, no row for #6, #9 or #10.

Read `research/EVIDENCE.md` and `content/QUEUE.md`: both still carry the
14 December researcher pull (the tenth on this cache) — no newer
researcher run exists yet this week, which is expected on the weekly
cadence, not a gap. No new cluster, no cannibalisation risk, no status
change since 15 December's commission. Checked
`attribute-brain/todo/toronto-charities.md` directly: R-192
(egress/`DATABASE_URL`) and R-170 (category mapping) both still open,
`[ ]` unchecked, no new update entry on either since the dates already on
record (R-192's own ledger last updated 19–20 October; R-170 since 13
October). Checked `attribute-brain/RULINGS.md` through its latest entry
(16 December, a TorontoProperty listing-overviews CTA-disguise finding):
it does not target this site, its researcher brief, its scoring method or
its cannibalisation map.

This is at least the sixty-sixth calendar day with no draft produced
since 13 October, per `research/editlog/EDITLOG.md`'s unbroken run of
"NOTHING DRAFTED"/"NOTHING TO REVIEW" entries through the 15 December gate
run. A commission is a brief, not a draft, and does not itself need live
egress, so today's commission is written in full below regardless; it
cannot clear its facts-needed section until the block lifts.

## Why these guides today

`content/QUEUE.md`'s three `ready`/`commissioned` evergreen clusters (#6,
#9, #10) are all still blocked. #9 (`donate-furniture-toronto`) and #10
(`donate-hair-toronto`) were re-detailed in full only yesterday (15
December) and nothing in `EVIDENCE.md` or `QUEUE.md` has moved on either
since — re-detailing them again today, one day later with zero evidence
change, would be exactly the ceremony `content-engine.md`'s "when the
three stages are the answer" ruling warns against. Both are carried
forward unchanged below. #6
(`volunteer-opportunities-toronto-students`) has not had a full
commission since 26 November (20 days) and was only carried forward in
abbreviated form on 11, 14 and 15 December — it is the one due a genuine
re-verification, not a copy-forward, so it is re-detailed in full below
and is today's "one guide from the queue."

## Commission: Volunteer opportunities in Toronto for students

**Slug:** `volunteer-opportunities-toronto-students`
**Cluster / intent tier:** Evergreen Track 3 (`CLIENT.md`), queue row #6.
Re-verified today: not among today's eight seed keywords (the researcher
pulls only the eight standing seeds each run), so its Ahrefs reading
stands as last ranked — vol 200 / KD 8 / score 22, unchanged since the 13
October all-terms pull. No cannibalisation risk and no new cluster
touches this row.

**The angle, in one sentence:** a dated, specific answer to "which Toronto
charities take student volunteers this week" — age minimums, whether the
placement counts toward a school's community-service-hour requirement,
and how to apply, each claim backed by that charity's own page.

**Who it is for:** a student (or a parent on their behalf) who needs a
placement that counts toward a school's volunteer-hour requirement,
deciding where to apply before a deadline.

**What it must answer:**
1. Which Toronto-area charities take student volunteers?
2. Does each one issue a community-service-hour confirmation letter, and
   under what condition?
3. What is the minimum age for each charity's student placements?
4. How does a student actually apply — online form, email, in person?
5. Where a charity's slug does not resolve on the live site or sitemap,
   is it named without a link rather than guessed?

**Links it must earn:**
- Every charity named → its `/profile/<slug>/`, slug confirmed against
  the live sitemap or database first; an unresolved slug is named
  without a link.
- `/category/social-services/` only where the named charity is actually
  filed there, verified per-charity — no other category page (R-170
  still open).
- The charity's own volunteer or "get involved" page, where it states the
  student stream, age minimum or hour-confirmation policy.
- No sister-site link unless a specific charity's placement is genuinely
  tied to a torontoproperty.ca neighbourhood; do not force one in.

**Facts needed and where they come from:**
- Which charities run a student-specific volunteer stream, and their age
  minimums — each charity's own site, fetched live; no CRA bulk-import
  field states this.
- Hour-confirmation-letter policy — the charity's own page; never
  assumed from a general "we welcome volunteers" line.
- Each named charity's slug, confirmed against the live sitemap or `DB`
  before linking.
Confirmed blocked this session (see Connectivity above): neither
`DATABASE_URL` nor general web egress is reachable. Nothing here can be
drafted until one of the two opens.

**Do not claim:**
- No charity's placement is "ideal for students" without that charity's
  own page naming a youth/student stream.
- No hour-confirmation-letter policy unless sourced to that specific
  charity.
- No invented age minimum.
- No unsourced superlative ("the most student-friendly charity in
  Toronto") — `CLIENT.md` fault.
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

## Carried forward, not re-detailed today

- **#9 `donate-furniture-toronto`** — re-detailed in full 15 December
  (commit `f3c92bc`), unchanged since: nothing in `research/EVIDENCE.md`
  or `content/QUEUE.md` moved this row today. "Where to donate furniture
  toronto" holds KD10/vol90 for a second consecutive pull (7 Dec → 14
  Dec); WINNABLE NOW carried forward on the 2 November SERP-weakness
  evidence. Angle, link rules, facts-needed route and do-not-claim list
  stand exactly as written 15 December. Still blocked on egress/`DATABASE_URL`.
- **#10 `donate-hair-toronto`** — re-detailed in full 15 December, same
  commit, unchanged since: stands at vol 90 / KD 1, not in today's seed
  keywords, nothing moved it. Angle, link rules, facts-needed route and
  do-not-claim list stand exactly as written 15 December. Same block.

Per `EVIDENCE.md`'s 14 December pack (tenth pull, unchanged by today's
check): no new cluster has surfaced, no row's status changed. Do not add a
fourth evergreen commission — a fourth ready-but-blocked cluster would
only extend a backlog that already cannot be drafted.

## What the last ten EDITLOG entries say the writer keeps getting wrong

Checked `research/editlog/EDITLOG.md`'s tail through the 15 December gate
run: Commission/Writer/Designer/Gate entries from 10 December through 15
December, every one "NOTHING DRAFTED"/"NOTHING TO DESIGN"/"NOTHING TO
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

**R-192 (egress/`DATABASE_URL`) — not re-raised in full today; 15
December already carried that point, and the next re-raise point is set
below.** Independently re-confirmed this session (see Connectivity
above): identical blanket `connect_rejected`/HTTP 403 on both the live
site and a neutral control host, all four named credentials still absent,
`content/drafts/` still absent, at least the sixty-sixth calendar day with
zero drafts since 13 October. This is additive evidence, not a new
finding, so no further escalation text or push notification today. 15
December's commission named itself as "the named re-raise point" but did
not set the next one — breaking the weekly cadence every prior cycle used
(1 December → 8 December → 15 December). Setting it now to keep that
cadence: **22 December** is the next re-raise point; a repeat before then
without new evidence is noise.

**Carried, unresolved: `attribute-brain/todo/toronto-charities.md`'s
R-192 ledger itself still has no update entry since 19–20 October**, even
though `EDITLOG.md` records the 1 December, 8 December and 15 December
commission runs each re-raising the item in full and naming a next point.
**[NEEDS RICHARD / FLAG: confirm whether the 15 December re-raise date
was your own decision or an unverified carry-forward between commission
runs, and whether these dates belong on R-192's own ledger entry rather
than only in `COMMISSIONS.md`/`EDITLOG.md`.]**

**Carried from the 25–27 November gate runs, unchanged:**
`origin/static-rebuild` (54 commits, forked and last dated 13 October)
sits unmerged in the repo and appears to be the superseded original build
of the same four guides already live in `content/published/` on `main`.
**[NEEDS RICHARD: confirm it is safe to delete.]**

R-170 (category-page mapping) remains separately open on the same todo
file, unaffected by today's run.
