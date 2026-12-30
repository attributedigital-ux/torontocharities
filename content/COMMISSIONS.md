# Commissions — 30 December 2026 (Wednesday)

Written by the editor, commissioning run. Wednesday is not a fixed-track day
per `CLIENT.md`: neither Track 1 (Monday) nor Track 2 (Friday) applies, so
today's commissions are evergreen Track 3 guides from `QUEUE.md`. All three
`ready`/`commissioned` rows (#6, #9, #10) are carried forward unchanged
below, same convention as every prior day since 16 December — a writer
session that finally gets a working `DATABASE_URL` or open egress has a
complete, actionable brief for all three pieces the moment it opens. No new
row is commissioned: `research/EVIDENCE.md` (28 December, the twelfth pull
on this cache, no newer pull exists — the researcher runs weekly and the
next pull is not due until 4 January) found zero genuine gaps and zero
cannibalisation risks and said plainly "do not commission anything new from
this pull"; nothing has changed since. `content/QUEUE.md` is likewise
unchanged since 28 December. Replaces 29 December's file in full.

## Connectivity, checked this session

Independently re-verified rather than trusted from the 29 December entry:
`git fetch origin` then `git log -3 --oneline` landed on `5e21a97` (29
December's Gate commit), working tree clean (`git status --short` empty)
before this run. `curl -sS -m 10 -o /dev/null -w "HTTP:%{http_code}
exit:%{exitcode}"` to `https://toronto-charities.ca/` and to
`https://example.com/` as a neutral control host both returned exit 56,
`CONNECT tunnel failed, response 403` (HTTP 000); the agent-proxy's own
[agent-proxy] report names both `connect_rejected`, "this session's network
settings don't allow this host" — the identical blanket signature as every
weekday session since 21 October (R-192), confirmed again rather than
assumed, on two unrelated hosts, not a site-specific fault. `/root/.ccr/
README.md`'s own guidance for a 403 from the proxy is not to retry and not
to probe further hosts once a policy denial is confirmed, so this session
stopped at two. `env | grep -E
'^(DATABASE_URL|ANTHROPIC_API_KEY|RESEND_API_KEY|NEXTAUTH)='` found all four
absent (no match, grep exit 1). `ls content/drafts content/approved
content/images` — none of the three exist. `content/EXPERT-INPUT.md` does
not exist either — there is no expert-knowledge gap behind this block, only
an infrastructure one already tracked on `attribute-brain/todo/
toronto-charities.md`.

This is the **seventy-ninth calendar day since 13 October** by the same
inclusive count this ledger has used throughout (13 October = day one),
with zero drafts produced in that span per `research/editlog/EDITLOG.md`'s
unbroken run of "NOTHING DRAFTED"/"NOTHING TO DESIGN"/"NOTHING TO REVIEW"
entries through 29 December's gate run (the latest on file). A commission
is a brief, not a draft, and does not itself need live egress, so today's
three carried commissions are written in full below regardless; none can
clear its facts-needed section until the block lifts.

## What the last ten EDITLOG entries say the writer keeps getting wrong

Checked `research/editlog/EDITLOG.md`'s tail through 29 December (the
second 24 December Gate session through 25, 28 and 29 December's
Writer/Designer/Gate entries — the last ten entries on file; no entries for
26 or 27 December, the weekend). Every one is "NOTHING DRAFTED"/"NOTHING TO
DESIGN"/"NOTHING TO REVIEW," because nothing has drafted since 13 October —
there is no new prose fault specific to this writer's own output this run,
since the writer has produced no output to fault since the block began. The
standing lessons already folded into every "do not claim" list below are
unchanged: the bare-intensifier family ("real"/"genuine(ly)"/"actually"/
"actual") reaching headings as well as body text (RULINGS 2026-12-17), the
five faults named directly in `CLIENT.md` (unsourced superlatives, invented
beliefs about the reader, invented numbers/comparisons, unchecked claims
about our own site, FAQ-restating H2s), the category-link restriction
(R-170), the verb-on-object ban, the no-metaphor ruling (2026-12-06), and
the failed-probe phrasing rule (2026-11-16). Checked `RULINGS.md` from 29
December through its latest entry (30 December, a TorontoProperty
listing-overviews CTA-disguise finding): both entries since the 29 December
check are TorontoProperty-surface findings (the demand/expectation-inference
script build, and today's twelfth CTA disguise); neither targets this site
by name, its researcher brief, scoring method or cannibalisation map. **One
further lesson is worth carrying over on principle, from the same ledger's
29 December entry on a different client (Collingwood Climbing Centre):** "a
fact lands on a page to the extent the reader needs it; the reason a client
gave us for a fact is their explanation to us, not copy for the visitor."
Applied here: none of today's three commissions should ever explain to the
reader *why* a charity's policy is what it is, or *why* this site covers it
— state the policy and the fact, never the reasoning behind either. Also
carried forward on principle (RULINGS, TorontoProperty, 2026-12-28/29): do
not treat a reader- or buyer-demand inference as fact without a source — no
different in shape from an unsourced superlative, already in every
"do not claim" list below.

## Evergreen Track 3 — carried forward unchanged from 29 December

### Commission: Volunteer opportunities in Toronto for students

**Slug:** `volunteer-opportunities-toronto-students`
**Cluster / intent tier:** Evergreen Track 3 (`CLIENT.md`), queue row #6.
Carried forward unchanged: not among the researcher's eight standing seed
keywords this pull either, so its Ahrefs reading stands as last ranked —
vol 200 / KD 8 / score 22, unchanged since the 13 October all-terms pull.
No cannibalisation risk and no new cluster touches this row.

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
  minimums — each charity's own site, fetched live; no CRA bulk-import
  field states this.
- Hour-confirmation-letter policy — the charity's own page; never assumed
  from a general "we welcome volunteers" line.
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
- State each charity's policy and requirement; never the reason behind it
  (RULINGS 2026-12-29, carried on principle).
- No reader-demand inference ("students are drawn to this one") without a
  source (carried on principle, TorontoProperty 2026-12-28/29).

### Commission: Where to donate furniture in Toronto

**Slug:** `donate-furniture-toronto`
**Cluster / intent tier:** Evergreen Track 3, queue row #9. Carried
forward unchanged: this row's question-phrased exact-match term holds
KD10/vol 90 across three consecutive pulls (14, 21, 28 December); still
well under the 2 November SERP check's incumbents — WINNABLE NOW carried
forward on that evidence (lowest incumbent DR35, the real constraint an AI
Overview, a local pack and a PAA box outranking the first organic result,
not a strong competitor).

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
- No sister-site link unless a specific donation route is genuinely tied
  to a torontoproperty.ca neighbourhood.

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
- No charity's pickup service is "free" or "fast" unless its own page
  states it in those terms.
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
- State each charity's pickup/drop-off policy; never the reason a charity
  gave for setting it that way (RULINGS 2026-12-29, carried on principle).
- No reader-demand inference without a source (carried on principle).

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
4. How is the hair meant to be prepared and sent (bundled, braided,
   mailed)?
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
- State each organization's requirement; never the reason it chose that
  requirement (RULINGS 2026-12-29, carried on principle).

## Standing rules for every commission above

Unchanged since 4 November, including rulings through 30 December:
- `CLIENT.md`'s five faults apply directly.
- Bare-intensifier family ("real"/"genuine(ly)"/"actually"/"actual")
  deleted as filler, never reworded, unless the sentence draws an
  explicit contrast — check headings as carefully as body text (RULINGS
  2026-12-17).
- Verb-on-object rule (RULINGS 2026-10-18, 2026-11-03, 2026-11-21,
  restated in Richard's own words 2026-12-06): "find another word first,
  and only use it if it is absolutely the best word" — nothing a page,
  charity, event or table "sits," "holds," "carries," "earns," "decides,"
  "wants," "shows" or "tells." Only a person earns, and rarely. Name the
  person, or use has/is/lists plainly.
- No metaphor at any time unless the piece is meant to be creative
  (RULINGS 2026-12-06) — this surface has no occasion to be.
- The line under a heading moves the reader on; it does not describe the
  thing back to them (RULINGS 2026-12-06) — applies to any dek or lede
  these pieces carry once drafted.
- A title describes the page for the reader or carries a search phrase; it
  never says where the words came from (RULINGS 2026-12-16) — applies to
  any working title once drafted.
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
- Do not treat a buyer- or reader-demand inference as fact without a
  source, same shape as an unsourced superlative — carried over on
  principle from the TorontoProperty demand-inference rulings (2026-12-28,
  2026-12-29), not because they name this site: state the underlying fact,
  never what it supposedly drives.
- A fact lands on a page to the extent the reader needs it; a reason a
  charity gave us for its own policy is their explanation to us, not copy
  for the visitor (RULINGS 2026-12-29, carried on principle) — new this
  run, folded into every "do not claim" list above.

## For Richard

**R-192 (egress/`DATABASE_URL`) — carried, not re-derived in full today.**
29 December was the named re-raise point and wrote the full case in this
file; nothing has moved in the 24 hours since, so repeating it in full
today would be noise rather than evidence, the same reasoning this ledger
applied every time a re-raise point fell a day early. Independently
reconfirmed again this session anyway (see Connectivity above): the agent
proxy still refuses `toronto-charities.ca` and an unrelated control host
identically, `connect_rejected`, not a timeout; `DATABASE_URL` is still
absent. Seventy-nine calendar days since 13 October with zero drafts, zero
designs and zero gate reviews. The decision has not moved since 16 October:
either provision general web egress for this session type, or provision
`DATABASE_URL` to it, or both. Every evergreen row this file commissions
(#6, #9, #10) is a complete, ready-to-write brief the moment either route
opens; nothing about the content is the blocker. **Next named re-raise
point: 6 January 2027** (one week out, since the 16 December→29 December
cadence of reconfirming every few days has not moved the decision and a
longer, evidence-bearing gap is more likely to be read as real escalation
than another daily repeat).

**R-485 (Neon billing), carried, not re-derived.** Added 18 December, due
21 December, now over a week overdue, unresolved — the same recurring
Neon month-end compute-allowance pattern closed and reopened five times
before (R-026/R-193/R-213/R-335). The static rebuild means the four
published guides don't touch Neon per view, but every commission in this
file links charity profile pages, which are rendered on demand and do
touch it — a reader following a profile link during an exhaustion window
could hit a page that fails to render. Richard's click (Neon Launch Plan
upgrade, ~$19/mo, vs. continuing to accept the monthly recurrence) is
still unmade. Not re-deriving the full write-up again today; it already
has its own ledger entry and its own `due:` date on
`attribute-brain/todo/toronto-charities.md`.

**Carried, unresolved [NEEDS RICHARD]:** `origin/static-rebuild` (still
unmerged, last dated 13 October) sits in the repo and appears to be the
superseded original build of the same four guides already live in
`content/published/` on `main`. Confirm it is safe to delete.

R-170 (category-page mapping) remains separately open on the same todo
file, unaffected by today's run.
