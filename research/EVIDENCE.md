# Evidence — toronto-charities.ca, 21 December 2026

Ahrefs matching-terms (country CA, terms=questions) pulled once this run for
the eight standing seed keywords (volunteer toronto, volunteer opportunities
toronto, where to donate clothes/books/furniture toronto, charity events
toronto, charities in toronto, food bank toronto), 990 units, cached to
`research/ahrefs/clusters.json`. Eleventh pull on this cache (13 Oct
all-terms, 19 Oct, 26 Oct, 2 Nov, 9 Nov, 16 Nov, 23 Nov, 30 Nov, 7 Dec, 14
Dec, this one, all terms=questions). No new `serp-overview` pull this run —
nothing moved far enough this week to earn one under the one-pull-a-week
cap. GSC: still no snapshot — `content/CLIENT.md` names
`research/gsc/snapshot.md`/`.json`, committed by CI, as an input; that CI
job remains unbuilt, unchanged since 13 Oct. `raw/` checked for every file
dated 14 Dec through 21 Dec: none name toronto-charities. `RULINGS.md`
checked from 14 Dec through its latest entry (20 Dec, the
listing-overviews mid-sentence-reuse finding): all general writing-standard
and process rulings on the TorontoProperty surface, none target this site
by name or its researcher brief, scoring method or cannibalisation map.

## Headline: nothing new to commission; three readings cleared the settle bar, one label change, pipeline block ten weeks old

**No genuine gap, no status change, eleventh pull running.** Every
question-phrased term under the eight seed keywords maps to a parent_topic
already on `content/QUEUE.md`. Full numbers: `research/ahrefs/clusters.json`
→ `delta_vs_14_dec_pull`.

**Row #7's own head term cleared this cache's three-pull settle bar.**
"Where to donate books toronto" (the published guide's primary keyword)
read difficulty 7 on 7 Dec, 14 Dec and now 21 Dec — three consecutive
matching reads, the resting value no longer in question. Volume unchanged
at 100. The secondary variant "where to donate books in toronto" stays
converged at 7 too.

**Row #9 (donate-furniture-toronto)'s KD10 reading also cleared the settle
bar.** "Where to donate furniture toronto" moved from a five-pull hold at
KD0/vol70 to KD10/vol80 on 7 Dec, held KD10/vol90 on 14 Dec, and reads
KD10/vol90 again this pull — three consecutive matching reads. KD10 is
still far below every organic incumbent named in the 2 Nov live SERP check
(lowest DR35; the real constraint there was an AI Overview, a three-pack
local pack and a PAA box outranking the first organic result, not a strong
competitor), so the WINNABLE NOW call stays carried forward, now on firmer
footing than any prior pull in this cycle. Separately, Ahrefs relabelled
this cluster's own `parent_topic` field this pull, from "donate furniture
with free pick up toronto" to "furniture bank" — the tool's own
categorisation changed, not the keyword, its volume, or its difficulty;
noted in `clusters.json` and not treated as a signal.

**A fold-internal reading cleared the settle bar too.** "Where to volunteer
in toronto" (inside row #1/#3's fold, covered by the published
volunteer-toronto guide) held difficulty 15 on 7 Dec, 14 Dec and this pull
— three consecutive reads, settled. No row, status or score changes; it was
never its own line on the queue.

**Row #4's own head term is one pull from settling.** "Where to donate
clothes toronto" broke its five-pull KD4 hold last week, reading
difficulty 3; this pull reads 3 again — a second consecutive read. One more
matching read next week clears the bar.

Everything else this pull: no material change. "How to volunteer in
toronto" and "where can i volunteer in toronto" (same fold as row #1/#3)
held their already-settled readings for a fifth and fourth consecutive pull
respectively. "Where to donate used books toronto" stays at difficulty 32 /
volume 0 — unscored, not actionable. "Charity events toronto," "charities
in toronto" and "food bank toronto" returned no question-phrased volume for
the eleventh pull running — both covered rows (#11, #12) stand unchanged.
One new zero-volume row surfaced this pull not seen in the 14 Dec cache —
"where to volunteer this christmas in toronto" (volume 0, difficulty null)
— seasonal noise, not actionable.

## Striking distance / ranking without clicks
Still not assessable. The GSC snapshot job remains unbuilt and no live GSC
read exists; ~0 organic users/week and 61/3,528 indexed (12 Oct manual
check, unchanged) means the site has no pages with real position/impression
data to report on yet. True every pack since 19 Oct — a pipeline gap
(R-161), not something an eleventh Ahrefs pull will fix.

## Status check against the live guides (substitute for a direct read)
`WebFetch` to `https://toronto-charities.ca/guides/` failed again this
session — `getaddrinfo ENOTFOUND` — the identical egress fault logged as
R-187 (15 Oct), R-192 (16 Oct onward) and R-193 (18 Oct onward), reproduced
independently rather than assumed. Used `content/published/*.json` as the
record of what is live, same substitute as every prior pack: still exactly
four guides — #1 (volunteer-toronto), #4 (where-to-donate-clothes-toronto),
#5 (soup-kitchen-volunteer-toronto), #7 (where-to-donate-books-toronto) —
nothing has published since the 13 Oct gate. `research/editlog/EDITLOG.md`'s
Commission/Writer/Designer/Gate entries through 18 December all confirm the
same block, "NOTHING DRAFTED"/"NOTHING TO DESIGN"/"NOTHING TO REVIEW" every
run since 13 October, and `content/COMMISSIONS.md` names 22 December —
tomorrow — as the next re-raise point (set 16 December, reconfirmed 17
December). This researcher pull does not re-raise it today, same reasoning
as every prior pack since 19 Oct: the named point is one day out, and this
pull's own Ahrefs call succeeded independently of the egress block (the MCP
tool is a separate path from WebFetch/curl to the open web), so it has
nothing new to add to that specific ledger item.

## Genuine gaps
None new. The eight-seed-keyword pull returned no parent_topic outside the
clusters already on `content/QUEUE.md`, the eleventh pull in a row with
this result.

## Cannibalisation risks
None triggered. Every cluster this pull touched maps to a row already
marked published/ready/hold/covered on `content/QUEUE.md`; nothing
recommends a page `content/CLIENT.md`'s map excludes.

## Repairs
Not a keyword repair, but the same two structural blockers flagged since 19
Oct are both still open and now past nine weeks:
- **Egress fault (R-187/R-192/R-193).** Zero drafts since 13 October, per
  `research/editlog/EDITLOG.md`'s unbroken run of "nothing drafted" entries.
  The three `ready`/`commissioned` evergreen clusters (#6, #9, #10) remain
  undrafted for want of anywhere a writer session can land a draft. 22
  December (tomorrow) is already the named re-raise point on
  `attribute-brain/todo/toronto-charities.md` and `content/COMMISSIONS.md`;
  not duplicating that raise here, one day early. The bookkeeping gap
  flagged in the 14 Dec pack — `attribute-brain/todo/toronto-charities.md`'s
  R-192 ledger entry itself still showing no update since 19–20 October even
  though `EDITLOG.md` records repeated commissioning-side re-raises — is
  still open and still Richard's to confirm, not this pack's.
- **R-170 (category-page mapping).** Still open per
  `attribute-brain/todo/toronto-charities.md`, still means no guide may
  link any category page but `/category/social-services/`.
Neither is a researcher-side fix; both are already on
`attribute-brain/todo/toronto-charities.md` awaiting Richard's decision.

## What Richard said
Nothing new this week specific to this site. Checked every `raw/` file
dated 14 Dec through 21 Dec: none name toronto-charities. Standing
instructions (13 Oct go-ahead on evergreen #1–10, undecided third evergreen
track on `hold`) are unchanged and already folded into `content/CLIENT.md`/
`content/QUEUE.md`.

## What NOT to write
- **Do not commission anything new from this pull.** It produced zero
  genuine gaps and zero cannibalisation risks — the only movement this week
  was three KD readings clearing their settle bar and one Ahrefs label
  rename, not new keyword evidence of unmet demand.
- **Do not read row #4 (where-to-donate-clothes-toronto)'s KD3 as fully
  settled yet.** Two consecutive reads, not yet three. Watch next week.
- **Do not treat row #9 (donate-furniture-toronto)'s "furniture bank"
  parent_topic label as a new cluster or a changed keyword.** It is the same
  question-phrased terms, same volumes, same difficulty — only Ahrefs's own
  topic label changed.
- **Do not read "where to donate books toronto" (row #7) or "where to
  volunteer in toronto" (inside row #1/#3's fold) settling this pull as the
  published guides losing or gaining ground.** There is no GSC data to check
  a real position against; this is keyword-tool drift on already-covered
  clusters, nothing more.
- **Do not un-fold #2, #3 or #8** ("toronto volunteer opportunities,"
  "volunteer opportunities toronto," "food bank volunteer toronto") back
  into standalone pages. Same reader and answer as #1 and #5; nothing this
  pull argues against the fold.
- **Do not chase "where to donate books in toronto," "where to donate used
  furniture in toronto," "where to donate used books toronto" (KD32 on zero
  volume), "where to volunteer toronto" (no computed difficulty), or "where
  to volunteer this christmas in toronto" (zero volume, seasonal noise) as
  their own pages.** All read zero volume, no difficulty, or the same
  parent_topic as an existing published guide; a separate page would
  compete with our own content, not add to it.
- **Do not re-raise the egress/`DATABASE_URL` block today.** It is real, it
  is the actual reason this week's "what to write next" answer stays thin,
  and 22 December — tomorrow — is already the named re-raise point on both
  `attribute-brain/todo/toronto-charities.md` and `content/COMMISSIONS.md`.
  Raising it a day early would be noise, not evidence.
