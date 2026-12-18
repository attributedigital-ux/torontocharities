# Commissions — 18 December 2026 (Friday)

Written by the editor, commissioning run. Friday is a fixed-track day per
`CLIENT.md`: "Toronto charity news this week" is due today (Track 2).
Monday (events) is the other fixed day; the queue rotation (#6, #9, #10)
is carried forward unchanged below, not re-detailed, since nothing on any
of the three has changed since 17 December. Replaces yesterday's (17
December) file in full.

## Connectivity, checked this session

Independently re-verified rather than trusted from yesterday's entries:
`git fetch origin && git checkout -B main origin/main` landed clean at
`d0b8d35` (17 Dec Editor GATE commit), working tree clean, nothing to
commit before this run. A presence check
(`env | grep -E '^(DATABASE_URL|ANTHROPIC_API_KEY|RESEND_API_KEY)='`) found
all three absent from this session's environment. `curl -sS -m 10 -o
/dev/null -w "HTTP:%{http_code} exit:%{exitcode}"` to
`https://toronto-charities.ca/` and a neutral control host
(`https://example.com/`) both returned exit 56, `CONNECT tunnel failed,
response 403` (HTTP 000) — the identical blanket `connect_rejected` shape,
not a site-specific one, logged every weekday session since 21 October
(R-192). `ls content/drafts content/approved content/images` — none of the
three exist. No `content/EXPERT-INPUT.md` exists either.

Read `research/EVIDENCE.md` and `content/QUEUE.md`: both still carry the 14
December researcher pull (the tenth on this cache) — no newer researcher
run exists yet; the weekly cadence puts the next one around 21 December,
not a gap. No new cluster, no cannibalisation risk, no status change since
yesterday's commission. Checked `attribute-brain/todo/toronto-charities.md`
directly: R-192 (egress/`DATABASE_URL`) and R-170 (category mapping) both
still open, no new update entry on either. Checked `attribute-brain/
RULINGS.md` through its latest entry (17 December, a TorontoProperty
guide-article filler-word finding): nothing targets this site, its
researcher brief, its scoring method or its cannibalisation map. Checked
`attribute-brain/raw/` for anything dated after 16 December naming this
site: nothing found.

This is at least the sixty-eighth calendar day with no draft produced
since 13 October, per `research/editlog/EDITLOG.md`'s unbroken run of
"NOTHING DRAFTED"/"NOTHING TO DESIGN"/"NOTHING TO REVIEW" entries through
yesterday's gate run. A commission is a brief, not a draft, and does not
itself need live egress, so today's fixed-track commission is written in
full below regardless; it cannot clear its facts-needed section until the
block lifts.

## Commission: Toronto charity news, 18 December 2026

**Slug:** `toronto-charity-news-2026-12-18`
**Cluster / intent tier:** Fixed weekly Track 2 (`CLIENT.md`). Published
Friday; a dated record, not an evergreen page — it supersedes no earlier
issue and is itself superseded by next Friday's. Per `CLIENT.md`'s
dated-record rule, the backlog of unpublished Friday issues since the
block began (16/23/30 October; 6/13/20/27 November; 4/11 December) is not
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
- No bare "real"/"genuine(ly)"/"actually"/"actual" as filler, including in
  any heading — `RULINGS` 2026-12-17 caught this family reaching headings
  on a sister surface specifically because a writer's self-check catches
  the pattern once and stops looking for the second instance; check every
  heading, not just body text.
- No verb on an object or process: nothing a charity, story, page or table
  "sits," "holds," "carries," "decides," "shows" or "tells."
- No metaphor at any time (RULINGS 2026-12-06).
- A failed probe is "I could not reach it," never "it does not exist"
  (RULINGS 2026-11-16).

## Evergreen Track 3 — carried forward unchanged from 17 December

All three `ready`/`commissioned` rows on `content/QUEUE.md` (#6, #9, #10)
were re-detailed in full within the last three days and nothing in
`EVIDENCE.md` or `QUEUE.md` has moved on any of them since. Re-deriving any
one of the three today, with zero evidence change, is exactly the ceremony
`content-engine.md`'s "when the three stages are the answer" ruling warns
against. Carried forward in full so a writer session that finally gets a
working `DATABASE_URL` or open egress has a complete, actionable brief the
moment it opens.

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
placement that counts toward a school's volunteer-hour requirement, deciding
where to apply before a deadline.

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
unchanged: "where to donate furniture toronto" holds KD10/vol90 for a
second consecutive pull (7 Dec → 14 Dec); WINNABLE NOW carried forward on
the 2 November SERP-weakness evidence (lowest incumbent DR35, the real
constraint being an AI Overview, a local pack and a PAA box outranking the
first organic result, not a strong competitor).

**The angle, in one sentence:** a dated list of which Toronto charities
currently accept furniture donations, what condition they require it in, and
how pickup versus drop-off actually works at each one.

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
reachable organizations accept hair donations for wigs, and the exact length
and condition each one requires.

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

## What the last ten EDITLOG entries say the writer keeps getting wrong

Checked `research/editlog/EDITLOG.md`'s tail through yesterday's (17
December) gate run: Commission/Writer/Designer/Gate entries from 11
December through 17 December, every one "NOTHING DRAFTED"/"NOTHING TO
DESIGN"/"NOTHING TO REVIEW," because nothing has drafted since 13 October.
There is no new prose fault specific to this writer's own output this run.
One standing lesson from a sister surface is worth carrying into this
week's "do not claim" lists regardless: `attribute-brain/RULINGS.md`'s 17
December entry found the "actually/actual" filler reaching H2 headings on
TorontoProperty guide drafts specifically because a writer's self-check
catches the pattern once in a title and stops looking for the second
instance one heading level down — added as an explicit check above. The
other standing lessons remain the five faults in `CLIENT.md` (unsourced
superlatives, invented beliefs about the reader, invented numbers/
comparisons, unchecked claims about our own site, FAQ-restating H2s), the
category-link restriction (R-170), and the general-ledger rules folded into
"Standing rules" below.

## Standing rules for every commission above

Unchanged since 4 November, including rulings through 17 December:
- `CLIENT.md`'s five faults apply directly.
- Bare-intensifier family ("real"/"genuine(ly)"/"actually"/"actual") deleted
  as filler, never reworded, unless the sentence draws an explicit contrast
  — check headings as carefully as body text (RULINGS 2026-12-17).
- Verb-on-object rule (RULINGS 2026-10-18, 2026-11-03, 2026-11-21, restated
  in Richard's own words 2026-12-06): "find another word first, and only use
  it if it is absolutely the best word" — nothing a page, charity, program
  or table "sits," "holds," "carries," "earns," "decides," "wants," "shows"
  or "tells." Only a person earns, and rarely. Name the person, or use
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

**R-192 (egress/`DATABASE_URL`) — not re-raised in full today; 16 December
already re-raised it and set the next re-raise point to 22 December.**
Independently re-confirmed this session (see Connectivity above): identical
blanket `connect_rejected`/HTTP 403 on both the live site and a neutral
control host, all named credentials still absent, `content/drafts/` still
absent, at least the sixty-eighth calendar day with zero drafts since 13
October. This is additive evidence, not a new finding, so no further
escalation text or push notification today. Next re-raise point stays **22
December**.

**Carried, still unresolved [NEEDS RICHARD]:**
`attribute-brain/todo/toronto-charities.md`'s R-192 ledger entry itself still
has no update since 19–20 October, even though `EDITLOG.md` records several
December commission runs each re-raising the item in full and naming a next
point. Confirm whether these commissioning-side dates should also land on
R-192's own ledger entry.

**Carried, unresolved [NEEDS RICHARD]:** `origin/static-rebuild` (still
unmerged, last dated 13 October) sits in the repo and appears to be the
superseded original build of the same four guides already live in
`content/published/` on `main`. Confirm it is safe to delete.

R-170 (category-page mapping) remains separately open on the same todo file,
unaffected by today's run.
