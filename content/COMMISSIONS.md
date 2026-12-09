# Commissions — 9 December 2026 (Wednesday)

Written by the editor, commissioning run. Wednesday is not a fixed-track
day per `CLIENT.md` (Monday is events, Friday is news); on other days the
brief calls for one or two guides from the queue.

## Connectivity, checked this session

Independently re-verified rather than trusted from yesterday's entries:
`git fetch origin && git checkout -B main origin/main` (routine startup
rule) landed clean at `7b10767` (8 Dec editor gate) in this repo and
`d98bbe7` in `attribute-brain`, working tree clean in both. `curl -sS -m
10 -o /dev/null -w "HTTP:%{http_code}"` to
`https://toronto-charities.ca/charity-events-toronto/` returned exit 56,
`CONNECT tunnel failed, response 403` (HTTP 000); the identical probe
against `https://example.com` returned the same exit 56 / 403 — a blanket
proxy block, not a site-specific one, the same `connect_rejected` shape
logged every weekday session since 21 October (R-192). A presence check
(`[ -n "${!v}" ]` per variable, not a piped grep) found `DATABASE_URL`,
`ANTHROPIC_API_KEY` and `RESEND_API_KEY` all absent. `ls content/drafts
content/approved content/images` — none of the three exist.

Checked `attribute-brain/todo/toronto-charities.md` directly: R-192
(egress/`DATABASE_URL`) and R-170 (category mapping) both still open,
unchanged since 8 December, which already re-raised R-192 in full and set
the next re-raise point at 15 December. `attribute-brain/raw/` has
nothing dated 7-9 December naming this site. `attribute-brain/RULINGS.md`'s
tail (through 6 December — the hold/carry/decide verb ruling, the
no-metaphor ruling, the "line under the H1" ruling) carries nothing new
since yesterday's check and nothing bearing on this site's brief, scoring
method or cannibalisation map beyond what is already folded into
"Standing rules" below. `research/EVIDENCE.md` (7 Dec pull, ninth on the
cache — no newer pull exists, the researcher runs weekly) and
`content/QUEUE.md` (re-ranked the same day) are both unchanged since
yesterday's read: no new cluster, no status change, rows #6, #9, #10
still read blocked.

This is at least the fifty-eighth calendar day since the last live
publish (13 October 2026 to 9 December 2026), per
`research/editlog/EDITLOG.md`'s unbroken run of "NOTHING DRAFTED"/"NOTHING
TO REVIEW" entries through the 8 December gate run.

## No fixed-track commission today

Today is neither Monday nor Friday, so no events or news issue is due.
The queue's only ready clusters (#6, #9, #10) are already fully detailed
and carried forward below, unchanged and still blocked; no researcher
pull has run since 7 December (weekly cadence), so there is no new
candidate and no fourth cluster to commission from the queue today.
Writing a fresh commission for an already-fully-detailed, still-
undraftable cluster would be ceremony, not a brief the writer could act
on differently from yesterday's.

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
- **#10 `donate-hair-toronto`** — fully re-detailed 25 November (commit
  `2decfd6`), unchanged since.
- **#6 `volunteer-opportunities-toronto-students`** — fully re-detailed
  26 November (commit `b8f267f`), unchanged since.

Do not add a fourth evergreen commission — a fourth ready-but-blocked
cluster would only extend a backlog that already cannot be drafted.

## What the last ten EDITLOG entries say the writer keeps getting wrong

Checked `research/editlog/EDITLOG.md`'s tail through the 8 December
editor gate run: WRITER/DESIGNER/GATE 2 Dec, WRITER/DESIGNER/GATE 3 Dec,
WRITER/DESIGNER/GATE 4 Dec, WRITER/DESIGNER/GATE 7 Dec, DESIGNER/GATE 8
Dec — every one "NOTHING DRAFTED"/"NOTHING TO DESIGN"/"NOTHING TO
REVIEW," because nothing has drafted since 13 October. There is no new
prose fault to add this run. The standing lessons remain the five faults
in `CLIENT.md` (unsourced superlatives, invented beliefs about the
reader, invented numbers/comparisons, unchecked claims about our own
site, FAQ-restating H2s), the category-link restriction (R-170), and the
general-ledger rules folded into "Standing rules" below. One further
note, not content-related, carried unchanged since late November: `main`
still holds an unmerged `origin/static-rebuild` branch (54 commits, last
dated 13 October, superseded by the same four guides already live on
`main`), flagged for Richard to confirm safe to delete.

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

No new decision needed today. R-192 (egress/`DATABASE_URL`) was
re-raised in full yesterday (8 December), which set the next re-raise
point at 15 December — six days out, not reached. Today's independent
re-verification found the identical two facts (destination refusal on
every outside host, including `example.com`; all three credentials
absent) and changes nothing about the decision already in front of him:
either this session type gets general web egress, or `DATABASE_URL` is
provisioned to it, or both. Not re-filing it as a fresh ask six days
early. R-170 (category-page mapping) and R-335 (Neon monthly compute)
remain separately open on the same todo file, both unaffected by today's
run. The unmerged `origin/static-rebuild` branch (noted above) still
awaits his confirmation to delete.
