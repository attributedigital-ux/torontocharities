# Commissions — 3 December 2026 (Thursday)

Written by the editor, commissioning run. Thursday is not a fixed-track day
per `CLIENT.md` (Monday is events, Friday is news); on other days the brief
calls for one or two guides from the queue.

## Connectivity, checked this session

Independently re-verified rather than trusted from the 2 December entry:
`git fetch origin && git checkout -B main origin/main` (routine startup rule)
landed clean at `c88b309` (2 Dec editor gate) in this repo and `b1b8063`
(fleet: 2026-12-03 morning) in `attribute-brain`, working tree clean in both,
no stale local `main`. An `env` presence check found `DATABASE_URL`,
`ANTHROPIC_API_KEY` and `RESEND_API_KEY` all absent from this session.
`curl -sS -m 10 -o /dev/null -w "%{http_code}" https://toronto-charities.ca/`
returned exit 56, `CONNECT tunnel failed, response 403` (HTTP 000); the same
refusal reproduced against two unrelated hosts (`example.com`,
`www.google.com`) — a blanket proxy block, not a site-specific one, the
identical `connect_rejected` shape logged every weekday session since 21
October (R-192). `ls content/drafts content/approved content/images` — none
of the three exist anywhere in the repo.

Checked `attribute-brain/todo/toronto-charities.md` directly: R-192
(egress/`DATABASE_URL`) and R-170 (category mapping) both still open,
unchanged since 2 December. R-335 (Neon monthly compute) remains a separate
account-level item this run does not touch. `attribute-brain/raw/` has
nothing dated after 27 November naming this site. `research/EVIDENCE.md`
(still the 30 November pull, eighth on this cache) and `content/QUEUE.md`
are unchanged since the 1 December commission — no new cluster, no status
change, no genuine gap. `wiki/clients/toronto-charities.md` is also
unchanged (still dated 16 Oct, parked) — nothing new there either.

This is day 51 since the last live publish (13 October 2026 to 3 December
2026), per `research/editlog/EDITLOG.md`'s unbroken run of "NOTHING
DRAFTED"/"NOTHING TO REVIEW" entries.

## No fixed-track commission today

Today is neither Monday nor Friday, so no events or news issue is due. The
queue's only ready clusters (#6, #9, #10) are already fully detailed and
carried forward below, unchanged and still blocked; per `EVIDENCE.md`'s 30
November pull (no new gap, no new parent_topic outside the existing rows,
still the most recent researcher evidence, unchanged since 1 December),
there is no fourth candidate to commission from the queue today. Writing a
fresh commission for an already-fully-detailed, still-undraftable cluster
would be ceremony, not a brief the writer could act on differently from
yesterday's.

## Carried forward, not re-detailed today (standing evergreen commissions, still blocked)

All three unchanged since their last full detail; re-verified blocked above,
nothing new to add.

- **#9 `donate-furniture-toronto`** — fully re-detailed 25 November (commit
  `2decfd6`). Angle: "Where to donate furniture in Toronto" — a plain, dated
  directory answer naming the charities that take furniture donations, each
  with its own profile link and, where the researcher can source it, its
  pickup/drop-off terms. Reader: someone with furniture to give away this
  week, searching exactly that phrase. Must answer: which charities accept
  furniture, pickup vs. drop-off, any condition requirements, how to arrange
  it. Links it must earn: every named charity's `/profile/<slug>/` (checked
  against the sitemap first), `/category/social-services/` only if the
  specific charity is verified in that category, no other category page
  (R-170 open). Do-not-claim: no pickup timeline, fee or condition rule not
  sourced to the charity's own page; no "largest" or "best" furniture-donation
  option; no claim this guide ranks easily — `QUEUE.md`'s own note on this row
  stands (AI Overview, local pack and PAA all outrank organic position 1, so
  commission as "winnable, modest traffic ceiling," never as an easy 70/mo).
  `QUEUE.md`'s 30 Nov pull independently confirms the question-phrased
  exact-match term holding difficulty 0 / volume 70 for a fifth consecutive
  pull, the strongest-confirmed WINNABLE NOW call on the board. If the
  writer's block lifts and only one of the three queued evergreen clusters
  can be drafted first, prioritise this one.
- **#10 `donate-hair-toronto`** — fully re-detailed 25 November (commit
  `2decfd6`), unchanged since. Angle: "Where to donate hair in Toronto" —
  same directory shape, naming the organisations that accept hair donations
  (wig programmes, specific length/condition rules) with profile links.
  Reader: someone about to cut their hair for donation, needing the exact
  rule before they book the appointment. Do-not-claim: no minimum-length or
  condition rule not sourced directly to the named organisation's own page;
  these rules vary by programme and an invented or outdated figure sends
  someone to a salon chair with the wrong number.
- **#6 `volunteer-opportunities-toronto-students`** — fully re-detailed 26
  November (commit `b8f267f`), unchanged since. Angle: "Volunteer
  opportunities in Toronto for students" — a directory cut of the existing
  volunteer-toronto cluster for a reader filtering specifically on
  student-friendly placements (hours for school requirements, evening/
  weekend availability, age minimums). Must not duplicate or compete with
  the published `volunteer-toronto` guide (#1/#3 fold) — link to it rather
  than restate its content. Do-not-claim: no stated age minimum or hour
  requirement not sourced to the specific charity; no claim a placement
  counts toward a specific school's community-hours programme unless the
  charity's own page says so.

Do not add a fourth evergreen commission — a fourth ready-but-blocked cluster
would only extend a backlog that already cannot be drafted.

## What the last ten EDITLOG entries say the writer keeps getting wrong

Checked `research/editlog/EDITLOG.md`'s tail through the 2 December editor
gate run. Every entry since 2 November is a WRITER/DESIGNER/GATE run finding
nothing to review, because nothing has drafted since 13 October — there is
no new prose fault to add this run. The standing lessons remain the five
faults in `CLIENT.md`, the category-link restriction (R-170), and the
general-ledger rules folded into "Standing rules" below, carried from the
four 13 October gate passes (soup-kitchen, books, clothes, volunteer-toronto):
unsourced superlatives, invented beliefs about the reader, invented
numbers/comparisons, a 200 response treated as proof an anchor is right, and
FAQ-restating H2s. One further note, not content-related: `main` still holds
an unmerged `origin/static-rebuild` branch (54 commits, last dated 13
October, superseded by the same four guides already live on `main`), flagged
for Richard to confirm safe to delete — see "For Richard" below, carried
unchanged since the 25-27 November gate runs.

## Standing rules for every commission above

Unchanged since 4 November-3 December, restated once rather than per brief:
- `CLIENT.md`'s five faults (invented reader beliefs, unsourced
  superlatives, invented numbers/comparisons, FAQ-restating H2s, unchecked
  claims about our own site) apply directly.
- Bare-intensifier family ("real"/"genuine(ly)"/"actually"/"actual") deleted
  as filler, never reworded, unless the sentence draws an explicit contrast.
- GRAMMAR.md's verb-on-object rule (RULINGS 2026-10-18, 2026-11-03,
  2026-11-21): nothing a page, event, charity, story or table "sits,"
  "holds," "carries," "earns," "decides," "wants," "shows" or "tells" — only
  a person earns, and rarely. Name the person, or use has/is/lists plainly.
- No adjectives about the cause. Canadian spelling throughout.
- Only `/category/social-services/` among category pages, verified for that
  specific charity, never guessed (R-170 still open).
- Every charity named gets its profile link, checked against the
  sitemap/DB before linking; unresolved slugs are named without a link.
- A category, label or taxonomy is a claim (RULINGS 2026-11-01): no
  eligibility stated without a source that actually defines it.
- A failed probe is "I could not reach it," never "it does not exist"
  (RULINGS 2026-11-16).
- No credit line naming the tooling, per RULINGS 2026-11-21: this is the
  agency's work, written in its own voice.

## For Richard

No new `[NEEDS RICHARD]` item on the content itself from this run — the only
open gap is the same operational blocker, not a judgement call.

**Not re-raising R-192 (egress/`DATABASE_URL`) today.** The 1 December
commission already re-raised it in full at the seven-week mark and brought
the next natural re-raise point forward to **8 December**, five days out.
Nothing has changed in that window — same destination refusal on `curl`,
same three absent credentials, same empty `content/drafts/` — so a third
write-up this week would be noise, not new evidence. The decision remains
Richard's and still binary: general web egress for this session type, or
`DATABASE_URL` provisioned to it, or both.

One item carried from the 25-27 November gate runs, not an escalation:
`origin/static-rebuild` (54 commits, forked and last dated 13 October) sits
unmerged in the repo and appears to be the superseded original build of the
same four guides already live in `content/published/` on `main`. Confirm it
is safe to delete.

R-170 (category-page mapping) and R-335 (Neon monthly compute) remain
separately open on the same todo file, both unaffected by today's run.
