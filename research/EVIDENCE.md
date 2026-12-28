# Evidence — toronto-charities.ca, 28 December 2026

Ahrefs matching-terms (country CA, terms=questions) pulled once this run for
the eight standing seed keywords (volunteer toronto, volunteer opportunities
toronto, where to donate clothes/books/furniture toronto, charity events
toronto, charities in toronto, food bank toronto), 990 units, cached to
`research/ahrefs/clusters.json`. Twelfth pull on this cache (13 Oct
all-terms, 19 Oct, 26 Oct, 2 Nov, 9 Nov, 16 Nov, 23 Nov, 30 Nov, 7 Dec, 14
Dec, 21 Dec, this one, all terms=questions). No new `serp-overview` pull
this run — nothing moved far enough this week to earn one under the
one-pull-a-week cap. GSC: still no snapshot — `content/CLIENT.md` names
`research/gsc/snapshot.md`/`.json`, committed by CI, as an input; that CI
job remains unbuilt, unchanged since 13 Oct. `raw/` checked for every file
dated 22 Dec through 28 Dec: none name toronto-charities (three files this
week, all Richard's own Mac/calendar notes, unrelated). `RULINGS.md`
checked from 21 Dec through its latest entry (28 Dec, the TorontoProperty
demand/expectation-inference finding): all five entries this window are
general writing-standard and process rulings on the TorontoProperty
listing-overviews surface, none target this site by name or its researcher
brief, scoring method or cannibalisation map.

## Headline: nothing new to commission; row #4 finally settles, two readings break long holds, pipeline block eleven weeks old

**No genuine gap, no status change, twelfth pull running.** Every
question-phrased term under the eight seed keywords maps to a parent_topic
already on `content/QUEUE.md`. Full numbers: `research/ahrefs/clusters.json`
→ `delta_vs_21_dec_pull`.

**Row #4's own head term cleared this cache's three-pull settle bar.**
"Where to donate clothes toronto" (the published guide's primary keyword)
read difficulty 3 on 14 Dec, 21 Dec and now 28 Dec — three consecutive
matching reads. Last week's pack flagged this one explicitly as "two
consecutive reads, not yet three... watch next week"; this is that watch
resolved. The resting value is no longer in question. Volume unchanged at
90.

**Two readings broke long-held values this pull, neither changing a row.**
"How to volunteer in toronto" (inside row #1/#3's fold, covered by the
published volunteer-toronto guide) held difficulty 24 for five consecutive
pulls (23 Nov through 21 Dec) and reads 22 this pull — the same keyword the
23 Nov pack flagged when it first jumped 0 → 24, now moving again after
five stable reads. "Where to donate clothes in toronto" (row #4's secondary
variant) held difficulty 1 for several prior pulls and reads 5 this pull.
Both are single readings, not three-pull patterns; neither is its own row,
and neither changes row #4's score or status. Worth a second look next
pull, same reasoning the 23 Nov pack applied to the first jump — watching,
not acting.

**Everything previously settled held further.** Row #7's head term (KD7)
and row #9's head term (KD10), both cleared 21 Dec, each held a fourth
consecutive matching read (7/14/21/28 Dec). "Where to volunteer in toronto"
(row #1/#3 fold) held its settled difficulty-15 reading a fourth
consecutive pull. "Where can i volunteer in toronto" (same fold) held
difficulty 22 a fifth. Row #9's "furniture bank" parent_topic label
(Ahrefs's own relabel, first seen 21 Dec) held stable under the new label
this pull — confirmed, not a further change.

Everything else this pull: no material change. "Where to donate used books
toronto" stays at difficulty 32 / volume 0 — unscored, not actionable.
"Where to donate used furniture in toronto" and last week's seasonal
"where to volunteer this christmas in toronto" both dropped out of this
pull's results entirely — both were zero-volume rows, and the seasonal
term's disappearance confirms last week's read of it as noise rather than
a standing search pattern. "Charity events toronto," "charities in toronto"
and "food bank toronto" returned no question-phrased volume for the
twelfth pull running — both covered rows (#11, #12) stand unchanged.

## Striking distance / ranking without clicks
Still not assessable. The GSC snapshot job remains unbuilt and no live GSC
read exists; ~0 organic users/week and 61/3,528 indexed (12 Oct manual
check, unchanged) means the site has no pages with real position/impression
data to report on yet. True every pack since 19 Oct — a pipeline gap
(R-161), not something a twelfth Ahrefs pull will fix.

## Status check against the live guides (substitute for a direct read)
`WebFetch` to `https://toronto-charities.ca/guides/` failed again this
session — `getaddrinfo ENOTFOUND` — the identical egress fault logged as
R-187 (15 Oct), R-192 (16 Oct onward) and R-193 (18 Oct onward), reproduced
independently rather than assumed. Used `content/published/*.json` as the
record of what is live, same substitute as every prior pack: still exactly
four guides — #1 (volunteer-toronto), #4 (where-to-donate-clothes-toronto),
#5 (soup-kitchen-volunteer-toronto), #7 (where-to-donate-books-toronto) —
nothing has published since the 13 Oct gate. `research/editlog/EDITLOG.md`'s
entries through 25 December (no entries 26–28 December; the newsroom
routines did not run or have not yet reported for those three days) all
confirm the same block, "NOTHING DRAFTED"/"NOTHING TO DESIGN"/"NOTHING TO
REVIEW" every run since 13 October, 75 consecutive blocked days as of the
25 December gate. `content/COMMISSIONS.md` (25 December run) names 29
December as the next re-raise point (moved there 23 December from the
prior 22 December point). This researcher pull does not re-raise it today — the named
point is tomorrow, and this pull's own Ahrefs call succeeded independently
of the egress block (the MCP tool is a separate path from WebFetch/curl to
the open web), so it has nothing new to add to that specific ledger item.

## Genuine gaps
None new. The eight-seed-keyword pull returned no parent_topic outside the
clusters already on `content/QUEUE.md`, the twelfth pull in a row with
this result.

## Cannibalisation risks
None triggered. Every cluster this pull touched maps to a row already
marked published/ready/hold/covered on `content/QUEUE.md`; nothing
recommends a page `content/CLIENT.md`'s map excludes.

## Repairs
Not a keyword repair, but the same two structural blockers flagged since 19
Oct are both still open and now past eleven weeks:
- **Egress fault (R-187/R-192/R-193).** Zero drafts since 13 October, per
  `research/editlog/EDITLOG.md`'s unbroken run of "nothing drafted" entries
  through 25 December. The three `ready`/`commissioned` evergreen clusters
  (#6, #9, #10) remain undrafted for want of anywhere a writer session can
  land a draft. 29 December is already the named re-raise point on
  `attribute-brain/todo/toronto-charities.md` and `content/COMMISSIONS.md`;
  not duplicating that raise here, one day early.
- **R-170 (category-page mapping).** Still open per
  `attribute-brain/todo/toronto-charities.md`, still means no guide may
  link any category page but `/category/social-services/`.
- **R-485 (Neon billing).** Overdue since 21 December per
  `attribute-brain/todo/toronto-charities.md` and `content/COMMISSIONS.md`'s
  25 December "For Richard" section — a billing decision, not a keyword
  finding, carried here only as context: on-demand charity profile pages
  linked from every commission touch Neon, so this is adjacent to, not
  separate from, the content the queue proposes to link.
None of the three is a researcher-side fix; all are already on
`attribute-brain/todo/toronto-charities.md` awaiting Richard's decision.

## What Richard said
Nothing new this week specific to this site. Checked every `raw/` file
dated 22 Dec through 28 Dec (three files, all Richard's own Mac-speed and
calendar/Zoho notes): none name toronto-charities. Standing instructions
(13 Oct go-ahead on evergreen #1–10, undecided third evergreen track on
`hold`) are unchanged and already folded into `content/CLIENT.md`/
`content/QUEUE.md`.

## What NOT to write
- **Do not commission anything new from this pull.** It produced zero
  genuine gaps and zero cannibalisation risks — the only movement this
  week was one settle-bar crossing (row #4) and two single readings
  breaking long-held values, not new keyword evidence of unmet demand.
- **Do not read "how to volunteer in toronto"'s move (24 → 22) or "where to
  donate clothes in toronto"'s move (1 → 5) as a changed verdict on
  anything.** Each is one reading after a long hold, inside a fold or a
  secondary variant of an already-published guide. Watch both next pull;
  act on neither yet.
- **Do not treat row #4's newly-settled KD3 as the guide losing or gaining
  ground.** There is no GSC data to check a real position against; this is
  keyword-tool drift on an already-published cluster settling to a resting
  value, nothing more.
- **Do not un-fold #2, #3 or #8** ("toronto volunteer opportunities,"
  "volunteer opportunities toronto," "food bank volunteer toronto") back
  into standalone pages. Same reader and answer as #1 and #5; nothing this
  pull argues against the fold.
- **Do not chase "where to donate books in toronto," "where to donate used
  furniture in toronto" (now zero results, not just zero volume), "where to
  donate used books toronto" (KD32 on zero volume), or "where to volunteer
  toronto" (no computed difficulty) as their own pages.** All read zero
  volume, no difficulty, or the same parent_topic as an existing published
  guide; a separate page would compete with our own content, not add to
  it.
- **Do not re-raise the egress/`DATABASE_URL` block today.** It is real, it
  is the actual reason this week's "what to write next" answer stays thin,
  and 29 December — tomorrow — is already the named re-raise point on both
  `attribute-brain/todo/toronto-charities.md` and `content/COMMISSIONS.md`.
  Raising it a day early would be noise, not evidence.
