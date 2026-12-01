# Commissions — 1 December 2026 (Tuesday)

Written by the editor, commissioning run. Tuesday is not a fixed-track day
per `CLIENT.md` (Monday is events, Friday is news); on other days the brief
calls for one or two guides from the queue. Today is also the seven-week
mark named by the 27 and 30 November entries as the next natural point to
re-raise the standing operational block — see "For Richard" below.

## Connectivity, checked this session

Independently re-verified rather than trusted from the 30 November entry:
`git fetch origin && git checkout -B main origin/main` (routine startup
rule) landed clean at `6543f23` (30 Nov editor gate), then fast-forwarded
to `6543f23` on `origin/main` (20 commits ahead locally were researcher/
QUEUE/EVIDENCE/EDITLOG updates already pulled), working tree clean.
`curl -sS -m 10 -o /dev/null -w "%{http_code}" https://toronto-charities.ca/`
returned `CONNECT tunnel failed, response 403` (exit 56, HTTP 000) — the
agent proxy's own report names it `connect_rejected`, a destination
refusal, not a timeout or a non-200 — the identical blanket block logged
every weekday session since 21 October (R-192). A presence-only check (no
value printed) found `DATABASE_URL`, `ANTHROPIC_API_KEY` and
`RESEND_API_KEY` all absent from this session's environment — the
events-table/DB fallback route is equally closed. `ls content/drafts
content/approved content/images` — none of the three exist anywhere in the
repo.

Checked `attribute-brain/todo/toronto-charities.md` directly: R-192
(egress/`DATABASE_URL`) and R-170 (category mapping) both still open,
unchanged since 30 November. R-335 (Neon monthly compute) remains a
separate account-level item this run does not touch. `attribute-brain/raw/`
has nothing dated after 27 November naming this site. `attribute-brain/
RULINGS.md`'s tail (through 30 November, Cassar/email-cleanup/design
entries) carries nothing bearing on this site's brief, scoring method or
cannibalisation map. `research/EVIDENCE.md` (30 Nov pull, eighth on this
cache) and `content/QUEUE.md` are unchanged since the 30 November
commission — no new cluster, no status change.

This is day 49 since the last live publish (13 October 2026 to 1 December
2026), per `research/editlog/EDITLOG.md`'s unbroken run of "NOTHING
DRAFTED"/"NOTHING TO REVIEW" entries.

## No fixed-track commission today

Today is neither Monday nor Friday, so no events or news issue is due. The
queue's only ready clusters (#6, #9, #10) are already fully detailed and
carried forward below, unchanged and still blocked; per `EVIDENCE.md`'s 30
November pull (no new gap, no new parent_topic outside the existing rows),
there is no fourth candidate to commission from the queue today. Writing a
fresh commission for an already-fully-detailed, still-undraftable cluster
would be ceremony, not a brief the writer could act on differently from
yesterday's.

## Carried forward, not re-detailed today (standing evergreen commissions, still blocked)

All three unchanged since their last full detail; re-verified blocked
above, nothing new to add.

- **#9 `donate-furniture-toronto`** — fully re-detailed 25 November (commit
  `2decfd6`). `QUEUE.md`'s 30 Nov pull independently confirms its
  question-phrased exact-match term holding difficulty 0 / volume 70 for a
  fifth consecutive pull, the strongest-confirmed WINNABLE NOW call on the
  board — but still expect a lower click-through than KD0 alone implies
  (an AI Overview, a local pack and a PAA box all sit above position 1
  organic). If the writer's block lifts and only one of the three queued
  evergreen clusters can be drafted first, prioritise this one.
- **#10 `donate-hair-toronto`** — fully re-detailed 25 November (commit
  `2decfd6`), unchanged since.
- **#6 `volunteer-opportunities-toronto-students`** — fully re-detailed 26
  November (commit `b8f267f`), unchanged since.

Do not add a fourth evergreen commission — a fourth ready-but-blocked
cluster would only extend a backlog that already cannot be drafted.

## What the last ten EDITLOG entries say the writer keeps getting wrong

Checked `research/editlog/EDITLOG.md`'s tail through the 30 November
editor gate run. Every entry since 2 November is a WRITER/DESIGNER/GATE
run finding nothing to review, because nothing has drafted since 13
October — there is no new prose fault to add this run. The standing
lessons remain the five faults in `CLIENT.md`, the category-link
restriction (R-170), and the general-ledger rules folded into "Standing
rules" below, carried from the four 13 October gate passes (soup-kitchen,
books, clothes, volunteer-toronto): unsourced superlatives, invented
beliefs about the reader, invented numbers/comparisons, a 200 response
treated as proof an anchor is right, and FAQ-restating H2s. One further
note from the 25-26 November gate runs worth carrying, not
content-related: `main` still holds an unmerged `origin/static-rebuild`
branch (54 commits, last dated 13 October, superseded by the same four
guides already live on `main`), flagged for Richard to confirm safe to
delete — see "For Richard" below.

## Standing rules for every commission above

Unchanged since 4-30 November, restated once rather than per brief:
- `CLIENT.md`'s five faults (invented reader beliefs, unsourced
  superlatives, invented numbers/comparisons, FAQ-restating H2s, unchecked
  claims about our own site) apply directly.
- Bare-intensifier family ("real"/"genuine(ly)"/"actually"/"actual")
  deleted as filler, never reworded, unless the sentence draws an explicit
  contrast.
- GRAMMAR.md's verb-on-object rule (RULINGS 2026-10-18, 2026-11-03,
  2026-11-21): nothing a page, event, charity, story or table "sits,"
  "holds," "carries," "earns," "decides," "wants," "shows" or "tells" —
  only a person earns, and rarely. Name the person, or use has/is/lists
  plainly.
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

No new `[NEEDS RICHARD]` item on the content itself from this run — the
only open gap is the same operational blocker, not a judgement call.

**Re-raising R-192 (egress/`DATABASE_URL`) today, as the 27 and 30
November entries both named 1 December as the next natural re-raise
point.** Forty-nine calendar days, thirty-five weekday sessions, zero
drafts since 13 October — a seventh full week with no change in either
failure mode: `curl` still gets a destination refusal (not a timeout) on
every outside host, and `DATABASE_URL`/`ANTHROPIC_API_KEY`/
`RESEND_API_KEY` are still absent from this session's own environment,
confirmed independently above rather than assumed from yesterday's log.
The decision is still his alone and still binary: either this session
type gets general web egress, or `DATABASE_URL` is provisioned to it, or
both — nothing short of one of those two unblocks a single draft. Given
the cadence has already compressed once (four-week raise 10 Nov,
six-week raise 24 Nov, this one at seven weeks), the next natural
re-raise point is brought forward to **8 December**, one week out, rather
than another two-week gap, unless something changes sooner.

One separate item carried from the 25-27 November gate runs, not an
escalation: `origin/static-rebuild` (54 commits, forked and last dated 13
October) sits unmerged in the repo and appears to be the superseded
original build of the same four guides already live in
`content/published/` on `main`. Confirm it is safe to delete.

R-170 (category-page mapping) and R-335 (Neon monthly compute) remain
separately open on the same todo file, both unaffected by today's run.
