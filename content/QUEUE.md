# Queue — toronto-charities.ca

Weekly tracks run on a schedule, not from this queue. The queue holds
evergreen clusters only, `ready` since Richard said go on 13 Oct 2026.
Head-term data: Ahrefs matching-terms, country CA, 13 Oct 2026 (terms=all).
Score = volume ÷ (KD+1). Re-ranked 14 Dec 2026 against
`research/ahrefs/clusters.json` (terms=questions pull, same eight seed
keywords, tenth pull on this cache — 13 Oct all-terms, 19 Oct questions,
26 Oct questions, 2 Nov questions, 9 Nov questions, 16 Nov questions, 23
Nov questions, 30 Nov questions, 7 Dec questions, this one; see
research/EVIDENCE.md) and against `content/published/` (live-guides check:
WebFetch to `https://toronto-charities.ca/guides/` was attempted this run
and failed with `getaddrinfo ENOTFOUND` — the same egress fault as every
prior attempt, R-192, still open per
`attribute-brain/todo/toronto-charities.md`; no `research/gsc/` snapshot
exists either. "Published" below is read from the repo's own
`content/published/*.json`, unchanged since 19 Oct, nothing has published
since 13 Oct).

No row's Status or Score changes this pull. Row #4's difficulty-4 hold
(settled through five consecutive pulls, 9 Nov–7 Dec) broke this run for
the first time: 4 → 3, easier rather than harder. Row #9's KD10 reading
(first seen 7 Dec, breaking a five-pull hold at KD0) held for a second
consecutive pull, confirming last week's move was not a blip; volume
ticked 80 → 90. "How to volunteer in toronto" (inside row #1/#3's fold)
held at difficulty 24 for a fourth consecutive pull, well past this
cache's three-pull settle bar. "Where can i volunteer in toronto" (same
fold) held at difficulty 22 for a third consecutive pull, clearing the
settle bar for the first time on this keyword. Row #7's own head term
("where to donate books toronto") held at difficulty 7 for a second
consecutive pull after last week's 6 → 7 move. See research/EVIDENCE.md.
Rows #1, #5, #6, #8, #10 were not in today's seed keywords and stay as
last ranked.

| # | Cluster (primary keyword) | Slug | Vol/mo | KD | Score | Status |
|---|---|---|---|---|---|---|
| 1 | volunteer toronto (+ toronto volunteer 400, volunteer in toronto 90) | volunteer-toronto | 2,800 | 2 | 933 | **published** |
| 2 | toronto volunteer opportunities (+ volunteer toronto opportunities 70, summer 80) | folded into #1: same reader, same answer; the sector pages of the volunteer tool take the long tail | 500 | 0 | 500 | hold — folded into #1 |
| 3 | volunteer opportunities toronto | folded into #1 | 1,800 | 11 | 150 | hold — folded into #1 |
| 4 | where to donate clothes toronto | where-to-donate-clothes-toronto | 90 | 0 | 90 | **published** |
| 5 | soup kitchen volunteer toronto (+ #8 food bank volunteer toronto 200) | soup-kitchen-volunteer-toronto | 100 | 0 | 100 | **published** |
| 6 | volunteer opportunities toronto for students | volunteer-opportunities-toronto-students | 200 | 8 | 22 | recommissioned 20 Oct, re-commissioned in full 11 Nov, 18 Nov, re-commissioned in full 16 Dec, **carried forward unchanged 17 Dec** (see COMMISSIONS.md) — still **undrafted, blocked**: same egress/`DATABASE_URL` fault (R-187/R-192/R-193); see EDITLOG.md for the current run count. Not re-verified by the researcher (writer/gate territory, not a keyword question) |
| 7 | where to donate books toronto | where-to-donate-books-toronto | 90 | 6 | 12.86 | **published** |
| 8 | food bank volunteer toronto | folded into #5: same reader, same answer; the guide covers food banks, meal programmes and drop-ins together | 200 | 19 | 10 | hold — folded into #5 |
| 9 | donate furniture toronto (+ where to donate furniture toronto 70) | donate-furniture-toronto | 70 | 7 | 9 | **commissioned 3 Nov, re-commissioned in full 17 Nov, 19 Nov, 25 Nov, 15 Dec**; carried forward unchanged 16 Dec, **carried forward unchanged 17 Dec** (see COMMISSIONS.md) — still blocked on egress/`DATABASE_URL` for the writer; WINNABLE NOW carried forward. Its question-phrased exact-match keyword broke a five-pull hold at KD0 on 7 Dec (KD0 → 10, vol 70 → 80) and held KD10 again this run (vol 80 → 90, 14 Dec) — two consecutive reads, still well under the 2 Nov SERP check's incumbents, not yet treated as a changed verdict; expect lower click-through than the raw numbers alone imply (AI Overview + local pack + PAA above organic) |
| 10 | donate hair toronto | donate-hair-toronto | 90 | 1 | 45 | **commissioned 3 Nov, re-commissioned in full 17 Nov, 19 Nov, 25 Nov, 15 Dec**; carried forward unchanged 16 Dec, **carried forward unchanged 17 Dec** (see COMMISSIONS.md) — still blocked on egress/`DATABASE_URL` for the writer, same fault as #6/#9 |
| 11 | charities in toronto / toronto charities | covered by / and /toronto-charities-list/ | 180 | 58 | — | covered |
| 12 | charity events toronto | covered by /charity-events-toronto/ | 100 | 1 | — | covered |

No new cluster surfaced this pull: every question-phrased term under the
eight seed keywords maps to a parent_topic already on this table (see
clusters.json), the tenth pull running with this result. No row's status
changed. Row #4's five-pull KD4 hold (9 Nov–7 Dec) broke for the first time
this run, moving to KD3 — easier, not harder. Row #9's KD10 reading, first
seen 7 Dec, held for a second consecutive pull (vol 80 → 90); "how to
volunteer in toronto" held difficulty 24 for a fourth consecutive pull
(inside row #1/#3's fold); "where can i volunteer in toronto" (same fold)
cleared the three-pull settle bar at difficulty 22 for the first time; row
#7's own head term held difficulty 7 for a second consecutive pull after
last week's 6 → 7 move. None of this changes a score or status (see
research/EVIDENCE.md).
