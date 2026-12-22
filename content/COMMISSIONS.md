# Commissions — 22 December 2026 (Tuesday)

Written by the editor, commissioning run. Tuesday is not a fixed-track day —
Monday (events) and Friday (news) are the only fixed days per `CLIENT.md`,
so today's job is `CLIENT.md`'s "on other days, commission one or two guides
from the queue." All three `ready`/`commissioned` rows on `content/QUEUE.md`
(#6, #9, #10) were re-detailed in full within the last week and nothing in
`research/EVIDENCE.md` or `content/QUEUE.md` has moved since 21 December —
re-deriving any one of them today, with zero evidence change, is exactly the
ceremony `content-engine.md`'s "when the three stages are the answer" ruling
warns against. Carried forward in full below, same convention as every prior
day since 16 December, so a writer session that finally gets a working
`DATABASE_URL` or open egress has a complete, actionable brief the moment it
opens. Replaces 21 December's file in full.

**Today is also the named re-raise point for R-192 (egress/`DATABASE_URL`),
set 16 December and reconfirmed 17 December and 21 December.** Raised in
full below, under "For Richard."

## Connectivity, checked this session

Independently re-verified rather than trusted from the 21 December entry:
`git fetch origin` landed clean, `main` up to date with `origin/main` at
`bab47b9` (21 December's Editor Gate commit), working tree clean, nothing to
commit before this run. An `env | grep -E
'^(DATABASE_URL|ANTHROPIC_API_KEY|RESEND_API_KEY)='` check found all three
absent from this session's environment (no match, grep exit 1). `curl -sS
-m 10 -o /dev/null -w "HTTP:%{http_code} exit:%{exitcode}"` to
`https://toronto-charities.ca/` and a neutral control host
(`https://example.com/`) both returned exit 56, `CONNECT tunnel failed,
response 403` (HTTP 000) — the agent-proxy diagnostic reads
`connect_rejected`, "this session's network settings don't allow this
host," for both alike, the identical blanket signature as every weekday
session since 21 October (R-192). `ls content/drafts content/approved
content/images` — none of the three exist. No `content/EXPERT-INPUT.md`
exists either.

Read `research/EVIDENCE.md` and `content/QUEUE.md` (both the 21 December
researcher pull, the eleventh on this cache): no new cluster, no
cannibalisation risk, no status change on #6/#9/#10 since the 21 December
commission. Checked `attribute-brain/todo/toronto-charities.md` directly:
R-192 (egress/`DATABASE_URL`) and R-170 (category mapping) both still open.
R-192's own ledger entry (line 28, plus its two UPDATE lines) still carries
no text dated past 20 October, even though `EDITLOG.md` has reconfirmed the
identical block on every weekday run since — the bookkeeping gap flagged on
14/21 December is unchanged; raised again below. Checked
`attribute-brain/RULINGS.md` through its latest entry (20 December, the
listing-overviews mid-sentence shingle-reuse finding): nothing added since,
nothing targets this site, its researcher brief, its scoring method or its
cannibalisation map. Checked `attribute-brain/raw/` for anything dated after
16 December naming toronto-charities: nothing found.

This is the seventieth calendar day with no draft produced since 13 October
(`date` diff, 13 Oct → 22 Dec), per `research/editlog/EDITLOG.md`'s unbroken
run of "NOTHING DRAFTED"/"NOTHING TO DESIGN"/"NOTHING TO REVIEW" entries
through 21 December's gate run. A commission is a brief, not a draft, and
does not itself need live egress, so today's queue commissions are carried
forward in full below regardless; none can clear its facts-needed section
until the block lifts.

## What the last ten EDITLOG entries say the writer keeps getting wrong

Checked `research/editlog/EDITLOG.md`'s tail through 21 December (the
latest entries on file): the last ten entries (Writer/Designer/Gate, 16
through 21 December) are every one "NOTHING DRAFTED"/"NOTHING TO DESIGN"/
"NOTHING TO REVIEW," because nothing has drafted since 13 October. There is
no new prose fault specific to this writer's own output this run — the
writer has produced no output to fault since the block began. The standing
lessons already folded into every "do not claim" list below are: the
bare-intensifier family ("real"/"genuine(ly)"/"actually"/"actual") reaching
headings as well as body text (`RULINGS` 2026-12-17), the five faults named
directly in `CLIENT.md` (unsourced superlatives, invented beliefs about the
reader, invented numbers/comparisons, unchecked claims about our own site,
FAQ-restating H2s), the category-link restriction (R-170), the verb-on-object
ban, the no-metaphor ruling (2026-12-06), and the failed-probe phrasing rule
(2026-11-16). Nothing new from `RULINGS.md` since 20 December applies to this
site.

## Evergreen Track 3 — carried forward unchanged from 21 December

### Commission: Volunteer opportunities in Toronto for students

**Slug:** `volunteer-opportunities-toronto-students`
**Cluster / intent tier:** Evergreen Track 3 (`CLIENT.md`), queue row #6.
Carried forward unchanged: not among the researcher's eight standing seed
keywords, so its Ahrefs reading stands as last ranked — vol 200 / KD 8 /
score 22, unchanged since the 13 October all-terms pull. No cannibalisation
risk and no new cluster touches this row.

**The angle, in one sentence:** a dated, specific answer to "which Toronto
charities take student volunteers this week" — age minimums, whether the
placement counts toward a school's community-service-hour requirement, and
how to apply, each claim backed by that charity's own page.

**Who it is for:** a student (or a parent on their behalf) who needs a
placement that counts toward a school's volunteer-hour requirement,
deciding where to apply before a deadline.

**What it must answer:**
1. Which Toronto-area charities take student volunteers?
2. Does each one issue a community-service-hour confirmation letter, and
   under what condition?
3. What is the minimum age for each charity's student placements?
4. How does a student actually apply — online form, email, in person?
5. Where a charity's slug does not resolve on the live site or sitemap, is
   it named without a link rather than guessed?

**Links it must earn:**
- Every charity named → its `/profile/<slug>/`, slug confirmed against the
  live sitemap or database first; an unresolved slug is named without a
  link.
- `/category/social-services/` only where the named charity is actually
  filed there, verified per-charity — no other category page (R-170 still
  open).
- The charity's own volunteer or "get involved" page, where it states the
  student stream, age minimum or hour-confirmation policy.
- No sister-site link unless a specific charity's placement is genuinely
  tied to a torontoproperty.ca neighbourhood; do not force one in.

**Facts needed and where they come from:**
- Which charities run a student-specific volunteer stream, and their age
  minimums — each charity's own site, fetched live; no CRA bulk-import field
  states this.
- Hour-confirmation-letter policy — the charity's own page; never assumed
  from a general "we welcome volunteers" line.
- Each named charity's slug, confirmed against the live sitemap or `DB`
  before linking.
Confirmed blocked this session (see Connectivity above): neither
`DATABASE_URL` nor general web egress is reachable. Nothing here can be
drafted until one of the two opens.

**Do not claim:**
- No charity's placement is "ideal for students" without that charity's own
  page naming a youth/student stream.
- No hour-confirmation-letter policy unless sourced to that specific
  charity.
- No invented age minimum.
- No unsourced superlative ("the most student-friendly charity in Toronto")
  — `CLIENT.md` fault.
- No bare "real"/"genuine(ly)"/"actually"/"actual" as filler, including in
  any heading.
- No verb on an object or process (RULINGS 2026-10-18, 2026-11-03,
  2026-11-21, 2026-12-06): nothing a charity, program or page "sits,"
  "holds," "carries," "decides," "shows" or "tells" — name the person, or
  state the fact plainly.
- No metaphor at any time (RULINGS 2026-12-06).
- A failed probe is "I could not reach it," never "it does not exist"
  (RULINGS 2026-11-16).
- No category-page link beyond `/category/social-services/`, and only
  where verified for that specific charity (R-170).

### Commission: Where to donate furniture in Toronto

**Slug:** `donate-furniture-toronto`
**Cluster / intent tier:** Evergreen Track 3, queue row #9. Carried forward
unchanged: "where to donate furniture toronto" holds KD10/vol90 for a fourth
consecutive pull (7 Dec → 14 Dec → 21 Dec, having cleared the researcher
cache's own settle bar on 21 December); WINNABLE NOW carried forward on the
2 November SERP-weakness evidence (lowest incumbent DR35, the real
constraint being an AI Overview, a local pack and a PAA box outranking the
first organic result, not a strong competitor).

**The angle, in one sentence:** a dated list of which Toronto charities
currently accept furniture donations, what condition they require it in,
and how pickup versus drop-off actually works at each one.

**Who it is for:** someone with furniture to give away this week, deciding
which charity will actually take it and how.

**What it must answer:**
1. Which Toronto-area charities accept furniture donations?
2. Does each one offer pickup, drop-off only, or both?
3. What condition requirements does each charity state (no stains, no
   structural damage, etc.)?
4. Are there items a charity explicitly will not take (mattresses,
   upholstered items, particleboard)?
5. How does someone actually arrange a pickup or drop-off — form, phone,
   email?

**Links it must earn:**
- Every charity named → its `/profile/<slug>/`, slug confirmed against the
  live sitemap or database first; an unresolved slug is named without a
  link.
- `/category/social-services/` only where verified for that specific
  charity (R-170 still open).
- The charity's own donation or pickup-request page, where it states
  condition requirements or pickup availability.
- No sister-site link unless a specific donation route is genuinely tied to
  a torontoproperty.ca neighbourhood.

**Facts needed and where they come from:**
- Which charities run a furniture program, and their condition/pickup
  policy — each charity's own site, fetched live; the CRA bulk-import data
  has no field for this.
- Each named charity's slug, confirmed against the live sitemap or `DB`
  before linking.
Confirmed blocked this session: neither `DATABASE_URL` nor general web
egress is reachable. Nothing here can be drafted until one of the two
opens.

**Do not claim:**
- No charity's pickup service is "free" or "fast" unless its own page states
  it in those terms.
- No invented condition requirement — if a charity's page does not state
  one, say pickup/drop-off policy without inventing a condition rule.
- No unsourced superlative ("Toronto's most generous furniture donation
  program") — `CLIENT.md` fault.
- No bare "real"/"genuine(ly)"/"actually"/"actual" as filler, including in
  any heading.
- No verb on an object or process: nothing a charity, program or page
  "sits," "holds," "carries," "decides," "shows" or "tells."
- No metaphor at any time (RULINGS 2026-12-06).
- A failed probe is "I could not reach it," never "it does not exist"
  (RULINGS 2026-11-16).
- No category-page link beyond `/category/social-services/`, verified
  per-charity (R-170).

### Commission: Where to donate hair in Toronto

**Slug:** `donate-hair-toronto`
**Cluster / intent tier:** Evergreen Track 3, queue row #10. Carried
forward unchanged: vol 90 / KD 1, not in the researcher's seed keywords
this cycle, nothing moved it.

**The angle, in one sentence:** which Toronto-connected or nationally
reachable organizations accept hair donations for wigs, and the exact
length and condition each one requires.

**Who it is for:** someone deciding whether their hair qualifies for
donation and where to send it, likely after a haircut appointment they are
booking or have just had.

**What it must answer:**
1. Which organizations accepting hair donations are relevant to a Toronto
   reader (local drop-off, or a national program accessible from Toronto)?
2. What minimum length does each require?
3. Does each accept chemically treated, coloured or grey hair?
4. How is the hair meant to be prepared and sent (bundled, braided, mailed)?
5. Where a named organization is not itself a CRA-registered Toronto
   charity with a profile on this site, is that stated plainly rather than
   implied?

**Links it must earn:**
- Any named organization that has a profile on this site → its
  `/profile/<slug>/`, slug confirmed against the live sitemap or database
  first.
- `/category/social-services/` only where verified for that specific
  charity (R-170 still open).
- The organization's own donation-instructions page, since length and
  preparation requirements must be sourced there, not assumed.
- No sister-site link unless genuinely tied to a torontoproperty.ca
  neighbourhood.

**Facts needed and where they come from:**
- Which organizations run a hair-donation program reachable from Toronto,
  and each one's length/condition/preparation requirements — each
  organization's own site, fetched live.
- Each named charity's slug, confirmed against the live sitemap or `DB`
  before linking.
Confirmed blocked this session: neither `DATABASE_URL` nor general web
egress is reachable. Nothing here can be drafted until one of the two
opens.

**Do not claim:**
- No invented minimum length or preparation requirement — source every
  figure to that organization's own page.
- No unsourced superlative.
- No bare "real"/"genuine(ly)"/"actually"/"actual" as filler, including in
  any heading.
- No verb on an object or process.
- No metaphor at any time (RULINGS 2026-12-06).
- A failed probe is "I could not reach it," never "it does not exist"
  (RULINGS 2026-11-16).
- No category-page link beyond `/category/social-services/`, verified
  per-charity (R-170).
- Do not imply an organization is a CRA-registered Toronto charity with a
  profile here unless it is.

## Standing rules for every commission above

Unchanged since 4 November, including rulings through 20 December:
- `CLIENT.md`'s five faults apply directly.
- Bare-intensifier family ("real"/"genuine(ly)"/"actually"/"actual") deleted
  as filler, never reworded, unless the sentence draws an explicit contrast
  — check headings as carefully as body text (RULINGS 2026-12-17).
- Verb-on-object rule (RULINGS 2026-10-18, 2026-11-03, 2026-11-21, restated
  in Richard's own words 2026-12-06): "find another word first, and only use
  it if it is absolutely the best word" — nothing a page, charity, event or
  table "sits," "holds," "carries," "earns," "decides," "wants," "shows" or
  "tells." Only a person earns, and rarely. Name the person, or use
  has/is/lists plainly.
- No metaphor at any time unless the piece is meant to be creative (RULINGS
  2026-12-06) — this surface has no occasion to be.
- The line under a heading moves the reader on; it does not describe the
  thing back to them (RULINGS 2026-12-06) — applies to any dek or lede these
  guides carry once drafted.
- A title describes the page for the reader or carries a search phrase; it
  never says where the words came from (RULINGS 2026-12-16) — applies to any
  working title once drafted.
- No adjectives about the cause. Canadian spelling throughout.
- Only `/category/social-services/` among category pages, verified for that
  specific charity, never guessed (R-170 still open).
- Every charity named gets its profile link, checked against the sitemap/DB
  before linking; unresolved slugs are named without a link.
- A category, label or taxonomy is a claim (RULINGS 2026-11-01): no
  eligibility stated without a source that actually defines it.
- A failed probe is "I could not reach it," never "it does not exist"
  (RULINGS 2026-11-16).
- No credit line naming the tooling, per RULINGS 2026-11-21: this is the
  agency's work, written in its own voice.

## For Richard

**R-192 (egress/`DATABASE_URL`) — raised in full today, per the named point
set 16 December and reconfirmed 17 and 21 December. Nothing has moved.**
Independently re-confirmed this session (see Connectivity above): the
identical blanket `connect_rejected`/HTTP 403 on both the live site and a
neutral control host, all three named credentials still absent,
`content/drafts/` still absent. This is **the seventieth calendar day since
13 October with zero drafts, zero designs and zero gate reviews** — every
Commission/Writer/Designer/Gate entry in `research/editlog/EDITLOG.md` since
the block began reads "NOTHING DRAFTED"/"NOTHING TO DESIGN"/"NOTHING TO
REVIEW." Three fully-specified, ready commissions (#6, #9, #10 above) and an
unknown number of unpublished Monday/Friday issues sit waiting on exactly
one of two things: a working `DATABASE_URL` for this session type, or
general web egress to `toronto-charities.ca` and the outlets Track 2 needs.
Asking directly: which of the two should be provisioned, or both, and is
there a reason neither has been in over two months? Re-raising this as a
decision request rather than another log entry, since a seventy-first
identical entry would not add information the ledger does not already hold.

**Carried, still unresolved [NEEDS RICHARD]:**
`attribute-brain/todo/toronto-charities.md`'s R-192 ledger entry itself has
had no text added since 20 October, even though `EDITLOG.md` records a
re-confirmation on every weekday session since. Confirm whether these
commissioning-side dates should also land on R-192's own ledger entry, or
whether a single standing note there ("re-confirmed daily via EDITLOG, see
that file for the running count") is enough and the dated re-raises here
can stop repeating the same fact.

**Carried, unresolved [NEEDS RICHARD]:** `origin/static-rebuild` (still
unmerged, last dated 13 October) sits in the repo and appears to be the
superseded original build of the same four guides already live in
`content/published/` on `main`. Confirm it is safe to delete.

R-170 (category-page mapping) remains separately open on the same todo file,
unaffected by today's run.
