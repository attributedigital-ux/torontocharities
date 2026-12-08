# Commissions — 8 December 2026 (Tuesday)

Written by the editor, commissioning run. Tuesday is not a fixed-track day
per `CLIENT.md` (Monday is events, Friday is news); on other days the brief
calls for one or two guides from the queue. Today is also the exact point
the 1 December commission named for the next re-raise of the standing
operational block, after it compressed the cadence from two weeks to one —
see "For Richard" below.

## Connectivity, checked this session

Independently re-verified rather than trusted from the 7 December entries:
`git fetch origin && git checkout -B main origin/main` (routine startup
rule) landed clean at `2c7dac5` (7 Dec editor gate) in this repo and
`e901457` in `attribute-brain`, working tree clean in both, no stale local
`main`. `curl -sS -m 10 -o /dev/null -w "HTTP:%{http_code}"` to
`https://toronto-charities.ca/charity-events-toronto/` returned exit 56,
`CONNECT tunnel failed, response 403` (HTTP 000); the identical probe
against `https://example.com` returned the same exit 56 / 403 — a blanket
proxy block, not a site-specific one, the same `connect_rejected` shape
logged every weekday session since 21 October (R-192). `env | grep -E
'DATABASE_URL|ANTHROPIC_API_KEY|RESEND_API_KEY'` returned nothing from this
session's environment — all three absent, the DB fallback route equally
closed. `ls content/drafts content/approved content/images` — none of the
three exist anywhere in the repo.

Checked `attribute-brain/todo/toronto-charities.md` directly: R-192
(egress/`DATABASE_URL`) and R-170 (category mapping) both still open,
unchanged since 7 December. R-192 is still filed `@claude`, not
`@richard`, despite having been diagnosed to the limit of what a cloud
session can diagnose — see "For Richard" below. R-335 (Neon monthly
compute) remains a separate account-level item this run does not touch.
`attribute-brain/raw/` has nothing dated 7-8 December naming this site.
`attribute-brain/RULINGS.md`'s tail (through 6 December — the hold/carry/
decide verb ruling and the no-metaphor ruling) carries nothing bearing on
this site's brief, scoring method or cannibalisation map; both rulings are
already folded into "Standing rules" below. `research/EVIDENCE.md` (7 Dec
pull, ninth on the cache) and `content/QUEUE.md` (re-ranked the same day)
are both read; no new cluster, no status change — rows #6, #9, #10 still
read blocked.

This is at least the fifty-seventh calendar day since the last live
publish (13 October 2026 to 8 December 2026), per
`research/editlog/EDITLOG.md`'s unbroken run of "NOTHING DRAFTED"/"NOTHING
TO REVIEW" entries through the 7 December gate run.

## No fixed-track commission today

Today is neither Monday nor Friday, so no events or news issue is due. The
queue's only ready clusters (#6, #9, #10) are already fully detailed and
carried forward below, unchanged and still blocked; per `EVIDENCE.md`'s 7
December pull (no new gap, no new parent_topic outside the existing rows,
the ninth pull running with this result), there is no fourth candidate to
commission from the queue today. Writing a fresh commission for an
already-fully-detailed, still-undraftable cluster would be ceremony, not a
brief the writer could act on differently from yesterday's.

## Carried forward, not re-detailed today (standing evergreen commissions, still blocked)

All three unchanged since their last full detail; re-verified blocked
above, nothing new to add.

- **#9 `donate-furniture-toronto`** — fully re-detailed 25 November (commit
  `2decfd6`). The 7 December researcher pull found its question-phrased
  exact-match term breaking a five-pull hold at difficulty 0 (now
  difficulty 10, volume 70 → 80) — still well under the 2 Nov SERP check's
  incumbents (lowest DR35), so the WINNABLE NOW call is carried forward,
  not withdrawn, but this is no longer a fresh KD0 confirmation. If the
  writer's block lifts and only one of the three queued evergreen clusters
  can be drafted first, prioritise this one; expect a lower click-through
  than the raw numbers alone imply (an AI Overview, a local pack and a PAA
  box all sit above position 1 organic).
- **#10 `donate-hair-toronto`** — fully re-detailed 25 November (commit
  `2decfd6`), unchanged since.
- **#6 `volunteer-opportunities-toronto-students`** — fully re-detailed 26
  November (commit `b8f267f`), unchanged since.

Do not add a fourth evergreen commission — a fourth ready-but-blocked
cluster would only extend a backlog that already cannot be drafted.

## What the last ten EDITLOG entries say the writer keeps getting wrong

Checked `research/editlog/EDITLOG.md`'s tail through the 7 December
editor gate run: DESIGNER/EDITOR 30 Nov, DESIGNER/EDITOR 1 Dec, WRITER/
DESIGNER/EDITOR 2 Dec, WRITER/DESIGNER/GATE 3 Dec, WRITER/DESIGNER/GATE 4
Dec, WRITER/DESIGNER/GATE 7 Dec — every one "NOTHING DRAFTED"/"NOTHING TO
DESIGN"/"NOTHING TO REVIEW," because nothing has drafted since 13 October.
There is no new prose fault to add this run. The standing lessons remain
the five faults in `CLIENT.md`, the category-link restriction (R-170),
and the general-ledger rules folded into "Standing rules" below, carried
from the four 13 October gate passes: unsourced superlatives, invented
beliefs about the reader, invented numbers/comparisons, a 200 response
treated as proof an anchor is right, and FAQ-restating H2s. One further
note, not content-related: `main` still holds an unmerged
`origin/static-rebuild` branch (54 commits, last dated 13 October,
superseded by the same four guides already live on `main`), flagged for
Richard to confirm safe to delete — see "For Richard" below, carried
unchanged since the 25-27 November gate runs.

## Standing rules for every commission above

Unchanged since 4 November, restated once rather than per brief, including
the 6 December general rulings:
- `CLIENT.md`'s five faults (invented reader beliefs, unsourced
  superlatives, invented numbers/comparisons, FAQ-restating H2s, unchecked
  claims about our own site) apply directly.
- Bare-intensifier family ("real"/"genuine(ly)"/"actually"/"actual")
  deleted as filler, never reworded, unless the sentence draws an explicit
  contrast.
- Verb-on-object rule (RULINGS 2026-10-18, 2026-11-03, 2026-11-21,
  restated in Richard's own words 2026-12-06): "find another word first,
  and only use it if it is absolutely the best word" — nothing a page,
  event, charity, story or table "sits," "holds," "carries," "earns,"
  "decides," "wants," "shows" or "tells." Only a person earns, and rarely.
  Name the person, or use has/is/lists plainly.
- No metaphor at any time unless the piece is meant to be creative
  (RULINGS 2026-12-06) — this surface has no occasion to be.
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

**[NEEDS RICHARD] Re-raising R-192 (egress/`DATABASE_URL`) in full today,
as the 1 December commission named 8 December — today — as the next
re-raise point, bringing the cadence in from two weeks to one.** Fifty-
seven calendar days, at least forty weekday sessions, zero drafts since 13
October — an eighth full week with no change in either failure mode:
`curl` still gets a destination refusal (not a timeout) on every outside
host, reproduced against `example.com` too so it is not specific to this
site; `DATABASE_URL`, `ANTHROPIC_API_KEY` and `RESEND_API_KEY` are still
absent from this session's own environment, confirmed independently above
rather than assumed from yesterday's log. The decision is still binary and
still his alone: either this session type gets general web egress, or
`DATABASE_URL` is provisioned to it, or both — nothing short of one of
those two unblocks a single draft, for any of the three queued evergreen
guides or either weekly track. Three ready evergreen commissions (#6, #9,
#10) have each been fully re-detailed at least once since being blocked
and none has moved; re-detailing them again changes nothing.

**One filing note worth his attention alongside the decision itself:**
R-192 is tagged `@claude` on `attribute-brain/todo/toronto-charities.md`,
not `@richard`. Every weekday session for eight weeks has independently
reproduced the same two facts (proxy refuses every outside host; three
credentials absent) and none can act on either, because provisioning
egress or a connection string to a cloud session type is an account/infra
setting, not something a drafting session has the access to change. The
`@claude` tag reads as a filing slip from when the item was first opened
as an open question rather than a settled diagnosis; it is not a
reason to keep re-raising it as a research task rather than a decision for
him.

Given the cadence has already compressed from two weeks to one, and that
has itself produced no new information, the next re-raise point is held
at one week out (15 December) rather than compressed further; compressing
past weekly would be noise, not evidence, with the diagnosis this settled.

One separate item carried from the 25-27 November gate runs, not an
escalation: `origin/static-rebuild` (54 commits, forked and last dated 13
October) sits unmerged in the repo and appears to be the superseded
original build of the same four guides already live in
`content/published/` on `main`. Confirm it is safe to delete.

R-170 (category-page mapping) and R-335 (Neon monthly compute) remain
separately open on the same todo file, both unaffected by today's run.
