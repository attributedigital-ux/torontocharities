# Evidence — toronto-charities.ca, 14 December 2026

Ahrefs matching-terms (country CA, terms=questions) pulled once this run for
the eight standing seed keywords (volunteer toronto, volunteer opportunities
toronto, where to donate clothes/books/furniture toronto, charity events
toronto, charities in toronto, food bank toronto), 990 units, cached to
`research/ahrefs/clusters.json`. Tenth pull on this cache (13 Oct all-terms,
19 Oct, 26 Oct, 2 Nov, 9 Nov, 16 Nov, 23 Nov, 30 Nov, 7 Dec, this one, all
terms=questions). No new `serp-overview` pull this run — nothing moved far
enough this week to earn one under the one-pull-a-week cap. GSC: still no
snapshot — `content/CLIENT.md` names `research/gsc/snapshot.md`/`.json`,
committed by CI, as an input; that CI job remains unbuilt, unchanged since
13 Oct. `raw/` checked for every file dated 7 Dec through 13 Dec: none name
toronto-charities — that window covers Cassar's launch, the Anchor Point
adverts and a client-screen-instructions ruling, all other clients.
`RULINGS.md` checked from 7 Dec through its latest entry (13 Dec, the
Anchor Point brand-source ruling): all general writing-standard and process
rulings, none target this site by name or its researcher brief, scoring
method or cannibalisation map.

## Headline: nothing new to commission; row #4's long KD hold finally broke, two fold-internal readings settled, pipeline block nine weeks old

**No genuine gap, no status change, tenth pull running.** Every
question-phrased term under the eight seed keywords maps to a parent_topic
already on `content/QUEUE.md`. Full numbers: `research/ahrefs/clusters.json`
→ `delta_vs_7_dec_pull`.

**Row #4 (where-to-donate-clothes-toronto, published)'s own head term broke
a five-pull hold.** "Where to donate clothes toronto" read difficulty 4 on
every pull from 9 Nov through 7 Dec — last week's pack called it "the most
settled reading in this cache." This pull reads difficulty 3, the first
move since the drift began, and the direction is easier, not harder. Volume
unchanged at 90. One pull is not this cache's settle bar (three consecutive
matching reads); watch whether 3 holds next week before reading it as the
new resting value.

**Row #9 (donate-furniture-toronto)'s KD10 reading held for a second
consecutive pull, confirming last week's break was not a blip.** "Where to
donate furniture toronto" moved from a five-pull hold at KD0/vol70 to
KD10/vol80 on 7 Dec; this pull reads KD10/vol90 — the difficulty held, the
volume ticked up again. KD10 is still far below every organic incumbent
named in the 2 Nov live SERP check (lowest DR35; the real constraint there
was an AI Overview, a three-pack local pack and a PAA box outranking the
first organic result, not a strong competitor), so the WINNABLE NOW call
stays carried forward. One more matching read would clear this cache's own
three-pull settle bar.

**Two fold-internal KD readings settled this pull.** "How to volunteer in
toronto" (inside row #1/#3's fold, not its own row) held difficulty 24 for
a FOURTH consecutive pull (23 Nov, 30 Nov, 7 Dec, 14 Dec) — well past the
three-pull settle bar, not a live question any more. "Where can i volunteer
in toronto" (same fold) held difficulty 22 for a THIRD consecutive pull (30
Nov, 7 Dec, 14 Dec) — clears the settle bar for the first time on this
keyword. Neither changes a row, status or score; both are already covered
by the published volunteer-toronto guide.

**Row #7's own head term held its new reading.** "Where to donate books
toronto" (the published guide's primary keyword) moved 6→7 last week after
three pulls flat at 6; this pull reads 7 again — a second consecutive read,
one more from settled. The secondary variant "where to donate books in
toronto" stays at 7 too, still converged with the primary term.

Everything else this pull: no material change. "Where to volunteer in
toronto" held difficulty 15 for a second consecutive pull after last week's
one-point move off a five-pull hold at 16. "Where to donate used books
toronto" stays at difficulty 32 / volume 0 — unscored, not actionable.
"Charity events toronto," "charities in toronto" and "food bank toronto"
returned no question-phrased volume for the tenth pull running — both
covered rows (#11, #12) stand unchanged.

## Striking distance / ranking without clicks
Still not assessable. The GSC snapshot job remains unbuilt and no live GSC
read exists; ~0 organic users/week and 61/3,528 indexed (12 Oct manual
check, unchanged) means the site has no pages with real position/impression
data to report on yet. True every pack since 19 Oct — a pipeline gap
(R-161), not something a tenth Ahrefs pull will fix.

## Status check against the live guides (substitute for a direct read)
`WebFetch` to `https://toronto-charities.ca/guides/` failed again this
session — `getaddrinfo ENOTFOUND` — the identical egress fault logged as
R-187 (15 Oct), R-192 (16 Oct onward) and R-193 (18 Oct onward), reproduced
independently rather than assumed. Used `content/published/*.json` as the
record of what is live, same substitute as every prior pack: still exactly
four guides — #1 (volunteer-toronto), #4 (where-to-donate-clothes-toronto),
#5 (soup-kitchen-volunteer-toronto), #7 (where-to-donate-books-toronto) —
nothing has published since the 13 Oct gate. `content/COMMISSIONS.md`'s 11
December run and the matching Writer/Designer/Editor-gate commits through
11 Dec all confirm the same block, and name 15 December — tomorrow — as the
next re-raise point. This researcher pull does not re-raise it today, for
the same reason the 7 Dec pack gave: the named point is one day out, and
this pull's own Ahrefs call succeeded independently of the egress block
(the MCP tool is a separate path from WebFetch/curl to the open web), so it
has nothing new to add to that specific ledger item.

## Genuine gaps
None new. The eight-seed-keyword pull returned no parent_topic outside the
clusters already on `content/QUEUE.md`, the tenth pull in a row with this
result.

## Cannibalisation risks
None triggered. Every cluster this pull touched maps to a row already
marked published/ready/hold/covered on `content/QUEUE.md`; nothing
recommends a page `content/CLIENT.md`'s map excludes.

## Repairs
Not a keyword repair, but the same two structural blockers flagged since 19
Oct are both still open and one day short of a ninth week:
- **Egress fault (R-187/R-192/R-193).** Zero drafts since 13 October, per
  `research/editlog/EDITLOG.md`'s unbroken run of "nothing drafted" entries.
  The three `ready`/`commissioned` evergreen clusters (#6, #9, #10) remain
  undrafted for want of anywhere a writer session can land a draft. 15
  December (tomorrow) is already the named re-raise point on
  `attribute-brain/todo/toronto-charities.md`; not duplicating that raise
  here, one day early. Separately, `content/COMMISSIONS.md`'s own 11
  December entry flags an unresolved bookkeeping gap — the 15 December date
  was set by an 8 December Commission run but never landed as an update on
  R-192's own ledger — which is Richard's to confirm, not this pack's.
- **R-170 (category-page mapping).** Still open per
  `attribute-brain/todo/toronto-charities.md`, still means no guide may
  link any category page but `/category/social-services/`.
Neither is a researcher-side fix; both are already on
`attribute-brain/todo/toronto-charities.md` awaiting Richard's decision.

## What Richard said
Nothing new this week specific to this site. Checked every `raw/` file
dated 7 Dec through 13 Dec; none name toronto-charities. Standing
instructions (13 Oct go-ahead on evergreen #1–10, undecided third evergreen
track on `hold`) are unchanged and already folded into `content/CLIENT.md`/
`content/QUEUE.md`.

## What NOT to write
- **Do not commission anything new from this pull.** It produced zero
  genuine gaps and zero cannibalisation risks — the only movement this week
  was KD drift inside clusters already on the queue, not new keyword
  evidence of unmet demand.
- **Do not read row #4 (where-to-donate-clothes-toronto)'s KD3 as a settled
  new value yet.** One pull broke a five-pull hold at KD4; this cache's own
  bar is three consecutive matching reads, not one. Watch next week.
- **Do not treat row #9 (donate-furniture-toronto)'s KD10 as fully settled
  either.** Two consecutive reads, not yet three. The WINNABLE NOW call
  stands on the SERP evidence (2 Nov check), not on the hold length.
- **Do not read "how to volunteer in toronto" settling at KD24, or "where
  can i volunteer in toronto" clearing the settle bar at KD22, as the
  published volunteer-toronto guide losing or gaining ground.** There is no
  GSC data to check a real position against; this is keyword-tool drift
  inside an already-covered fold, nothing more.
- **Do not un-fold #2, #3 or #8** ("toronto volunteer opportunities,"
  "volunteer opportunities toronto," "food bank volunteer toronto") back
  into standalone pages. Same reader and answer as #1 and #5; nothing this
  pull argues against the fold.
- **Do not chase "where to donate books in toronto," "where to donate used
  furniture in toronto," "where to donate used books toronto" (KD32 on zero
  volume), or "where to volunteer toronto" (no computed difficulty) as their
  own pages.** All read zero volume, no difficulty, or the same
  parent_topic as an existing published guide; a separate page would
  compete with our own content, not add to it.
- **Do not re-raise the egress/`DATABASE_URL` block today.** It is real, it
  is the actual reason this week's "what to write next" answer stays thin,
  and 15 December — tomorrow — is already the named re-raise point on
  `attribute-brain/todo/toronto-charities.md`. Raising it a day early would
  be noise, not evidence.
