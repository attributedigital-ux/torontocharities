# Commissions — 10 December 2026 (Thursday)

Written by the editor, commissioning run. Thursday is not a fixed-track day
per `CLIENT.md` (Monday is events, Friday is news); on other days the brief
calls for one or two guides from the queue.

## Connectivity, checked this session

Independently re-verified rather than trusted from yesterday's entries:
`git fetch origin && git checkout -B main origin/main` (routine startup
rule) landed clean at `3f1d828` (9 Dec editor gate) in this repo and
`1a4f8df` in `attribute-brain`, working tree clean in both. `curl -sS -m 10
-o /dev/null -w "HTTP:%{http_code}"` to `https://toronto-charities.ca/`
returned exit 56, `CONNECT tunnel failed, response 403` (HTTP 000); the
identical probe against `https://example.com` returned the same exit 56 /
403 — a blanket proxy block, not a site-specific one, the same
`connect_rejected` shape logged every weekday session since 21 October
(R-192). A presence check (`[ -n "${!v}" ]` per variable) found
`DATABASE_URL`, `ANTHROPIC_API_KEY` and `RESEND_API_KEY` all absent. `ls
content/drafts content/approved content/images` — none of the three exist.

Checked `attribute-brain/todo/toronto-charities.md` directly: R-192 (egress/
`DATABASE_URL`) and R-170 (category mapping) both still open. R-192's own
ledger shows no update entry dated 8 December despite `research/editlog/
EDITLOG.md`'s 8 December Designer and Gate entries both stating the
Commission run that day "already re-raised R-192 in full and set the next
re-raise point at 15 December" — the todo file's own tail jumps from the
7 December update straight to an unrelated item (R-171). Either that
update did not land in `attribute-brain` (a parallel-session write that
didn't survive, per that repo's own "todo clobber" hard rule) or it was
written somewhere this check did not find. Flagging this as a gap in the
record, not re-writing the 15 December date myself without knowing whether
it was Richard's decision or an unverified carry-forward — see "For
Richard" below. R-335 (Neon compute) closed by check 10 December, unrelated
to this fault. `attribute-brain/raw/` has nothing dated 7-10 December
naming this site. `attribute-brain/RULINGS.md`'s tail (through 9 December —
the client-lead-GHL ruling) carries nothing bearing on this site's brief,
scoring method or cannibalisation map. `research/EVIDENCE.md` (7 Dec pull,
the researcher's weekly cadence) and `content/QUEUE.md` (re-ranked the same
day) are both unchanged since yesterday's read: no new cluster, no status
change, rows #6, #9, #10 still read blocked.

This is at least the fifty-ninth calendar day since the last live publish
(13 October 2026 to 10 December 2026), per `research/editlog/EDITLOG.md`'s
unbroken run of "NOTHING DRAFTED"/"NOTHING TO REVIEW" entries through the
9 December gate run.

## No fixed-track commission today

Today is neither Monday nor Friday, so no events or news issue is due. The
queue's only ready clusters (#6, #9, #10) are already fully detailed and
carried forward below, unchanged and still blocked; no researcher pull has
run since 7 December (weekly cadence), so there is no new candidate and no
fourth cluster to commission from the queue today. Writing a fresh
commission for an already-fully-detailed, still-undraftable cluster would
be ceremony, not a brief the writer could act on differently from
yesterday's.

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
  - Angle: a dated, specific answer to "where to donate furniture in
    Toronto" — which charities take it, in what condition, pickup vs.
    drop-off.
  - Reader: someone with furniture to get rid of this week, deciding
    between a charity pickup and a landfill run.
  - Must answer: which charities accept furniture donations; pickup or
    drop-off, and the difference; what condition is required; whether a
    tax receipt is issued.
  - Links it must earn: every charity named → its `/profile/<slug>/`
    (slug confirmed against the live sitemap/DB first — unconfirmed means
    named without a link); `/category/social-services/` only if the named
    charity is actually filed there; no other category page (R-170).
  - Facts needed, and source: which charities take furniture and their
    pickup/drop-off terms — from each charity's own site, fetched live, or
    the `charities`/`events` tables; no CRA bulk-import field states this.
  - Do NOT claim: no charity's furniture program runs faster or more often
    than a competitor's (no source ranks them); no promise of same-day or
    free pickup unless that charity's own page states it; no tax-receipt
    minimum dollar figure unless sourced to that charity.
- **#10 `donate-hair-toronto`** — fully re-detailed 25 November (commit
  `2decfd6`), unchanged since.
  - Angle: which Toronto-area charities accept hair donations for wigs,
    the length and condition they require, and how to send or drop it off.
  - Reader: someone about to get a haircut who wants to donate the cut
    length rather than throw it out.
  - Must answer: which charities accept hair donations; minimum length and
    any treatment restrictions (colour, grey, chemically treated); mail-in
    vs. in-person; whether the hair becomes a wig for a specific group
    (e.g., cancer patients, alopecia).
  - Links it must earn: every charity named → its `/profile/<slug>/`
    (slug confirmed first); no category page beyond social-services if
    verified.
  - Facts needed, and source: each named charity's own donation page for
    its length/condition rules — live fetch required; no database field
    covers this.
  - Do NOT claim: no charity's wig turnaround time or recipient count
    unless that charity states it; no claim that one program is "the"
    main Toronto option without a source ranking them.
- **#6 `volunteer-opportunities-toronto-students`** — fully re-detailed
  26 November (commit `b8f267f`), unchanged since.
  - Angle: Toronto volunteer opportunities aimed at or open to students
    (community-service-hour eligible where stated), dated and specific.
  - Reader: a student (or a parent) looking for a placement that counts
    toward a school's volunteer-hour requirement.
  - Must answer: which charities take student volunteers; whether they
    issue community-service-hour confirmation letters; age minimums;
    how to apply.
  - Links it must earn: every charity named → its `/profile/<slug>/`
    (slug confirmed first); `/category/social-services/` only where
    verified.
  - Facts needed, and source: each charity's own volunteer page for
    age minimum and hour-confirmation policy — live fetch required.
  - Do NOT claim: no charity's hour-confirmation policy stated unless
    sourced to that charity directly; no claim a program is "ideal for
    students" without the charity's own page naming a youth/student
    stream; no invented age minimum.

Do not add a fourth evergreen commission — a fourth ready-but-blocked
cluster would only extend a backlog that already cannot be drafted.

## What the last ten EDITLOG entries say the writer keeps getting wrong

Checked `research/editlog/EDITLOG.md`'s tail through the 9 December editor
gate run: WRITER/DESIGNER/GATE 2 Dec, WRITER/DESIGNER/GATE 3 Dec,
WRITER/DESIGNER/GATE 4 Dec, WRITER/DESIGNER/GATE 7 Dec, DESIGNER/GATE 8
Dec, DESIGNER/GATE 9 Dec — every one "NOTHING DRAFTED"/"NOTHING TO
DESIGN"/"NOTHING TO REVIEW," because nothing has drafted since 13 October.
There is no new prose fault to add this run. The standing lessons remain
the five faults in `CLIENT.md` (unsourced superlatives, invented beliefs
about the reader, invented numbers/comparisons, unchecked claims about our
own site, FAQ-restating H2s), the category-link restriction (R-170), and
the general-ledger rules folded into "Standing rules" below. One further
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

No new decision needed beyond the standing one. The 1 December entry on
R-192 named 8 December as the next re-raise point; `research/editlog/
EDITLOG.md`'s 8 December Designer and Gate entries both state that the
day's Commission run re-raised it in full and moved the next point to
15 December — but no matching update entry exists on `attribute-brain/
todo/toronto-charities.md` itself for 8 December. **[NEEDS RICHARD / FLAG:
the 15 December re-raise date may not be on the record it is meant to
live on.]** Not re-raising R-192 in full again today regardless — five
days short of 15 December either way, and today's independent check found
the identical two facts every prior session has found (destination refusal
on every outside host including `example.com`; all three credentials
absent). The decision itself is unchanged since 16 October: either this
session type gets general web egress, or `DATABASE_URL` is provisioned to
it, or both. R-170 (category-page mapping) remains separately open,
unaffected by today's run. The unmerged `origin/static-rebuild` branch
(noted above) still awaits his confirmation to delete.
