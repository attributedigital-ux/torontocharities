# Queue — toronto-charities.ca

Weekly tracks run on a schedule, not from this queue. The queue holds
evergreen clusters only, `ready` since Richard said go on 13 Oct 2026.
Head-term data: Ahrefs matching-terms, country CA, 13 Oct 2026 (terms=all).
Score = volume ÷ (KD+1). Re-ranked 7 Dec 2026 against
`research/ahrefs/clusters.json` (terms=questions pull, same eight seed
keywords, ninth pull on this cache — 13 Oct all-terms, 19 Oct questions,
26 Oct questions, 2 Nov questions, 9 Nov questions, 16 Nov questions, 23
Nov questions, 30 Nov questions, this one; see research/EVIDENCE.md) and
against `content/published/` (live-guides check: WebFetch to
`https://toronto-charities.ca/guides/` was attempted this run and failed
with `getaddrinfo ENOTFOUND` — the same egress fault as every prior
attempt, R-192, still open per `attribute-brain/todo/toronto-charities.md`;
no `research/gsc/` snapshot exists either. "Published" below is read from
the repo's own `content/published/*.json`, unchanged since 19 Oct, nothing
has published since 13 Oct).

No row's Status or Score changes this pull. Row #9's question-phrased
exact-match keyword broke its five-pull hold at difficulty 0 / volume 70,
moving to difficulty 10 / volume 80 — the first move since 2 Nov. KD10 is
still far below the organic incumbents named in the 2 Nov live SERP check
(lowest DR35), so the WINNABLE NOW call is carried forward, not withdrawn,
but it is no longer a fresh confirmation; watch the next pull to see if 10
holds or reverts. Row #4's difficulty-4 drift (first seen 9 Nov) is now
settled through a fifth consecutive pull at the same number. "How to
volunteer in toronto" (inside row #1/#3's fold, not its own row) held at
difficulty 24 for a third consecutive pull, clearing this cache's own
three-pull settle bar. "Where can i volunteer in toronto" (same fold) held
its 30 Nov move to difficulty 22 for a second consecutive pull — one repeat
short of settled. The published guide's own head term for row #7 moved for
the first time this cache has tracked it: "where to donate books toronto"
difficulty 6 → 7. See research/EVIDENCE.md. Rows #1, #5, #6, #8, #10 were
not in today's seed keywords and stay as last ranked.

| # | Cluster (primary keyword) | Slug | Vol/mo | KD | Score | Status |
|---|---|---|---|---|---|---|
| 1 | volunteer toronto (+ toronto volunteer 400, volunteer in toronto 90) | volunteer-toronto | 2,800 | 2 | 933 | **published** |
| 2 | toronto volunteer opportunities (+ volunteer toronto opportunities 70, summer 80) | folded into #1: same reader, same answer; the sector pages of the volunteer tool take the long tail | 500 | 0 | 500 | hold — folded into #1 |
| 3 | volunteer opportunities toronto | folded into #1 | 1,800 | 11 | 150 | hold — folded into #1 |
| 4 | where to donate clothes toronto | where-to-donate-clothes-toronto | 90 | 0 | 90 | **published** |
| 5 | soup kitchen volunteer toronto (+ #8 food bank volunteer toronto 200) | soup-kitchen-volunteer-toronto | 100 | 0 | 100 | **published** |
| 6 | volunteer opportunities toronto for students | volunteer-opportunities-toronto-students | 200 | 8 | 22 | recommissioned 20 Oct, re-commissioned in full 11 Nov, **re-commissioned in full 18 Nov** (see COMMISSIONS.md) — still **undrafted, blocked**: same egress/`DATABASE_URL` fault (R-187/R-192/R-193); see EDITLOG.md for the current run count. Not re-verified by the researcher (writer/gate territory, not a keyword question) |
| 7 | where to donate books toronto | where-to-donate-books-toronto | 90 | 6 | 12.86 | **published** |
| 8 | food bank volunteer toronto | folded into #5: same reader, same answer; the guide covers food banks, meal programmes and drop-ins together | 200 | 19 | 10 | hold — folded into #5 |
| 9 | donate furniture toronto (+ where to donate furniture toronto 70) | donate-furniture-toronto | 70 | 7 | 9 | **commissioned 3 Nov, re-commissioned in full 17 Nov, 19 Nov, 25 Nov** (see COMMISSIONS.md) — still blocked on egress/`DATABASE_URL` for the writer; WINNABLE NOW carried forward, but its question-phrased exact-match keyword broke a five-pull hold this run (KD 0 → 10, vol 70 → 80, 7 Dec) — still well under the 2 Nov SERP check's incumbents, not yet treated as a changed verdict; expect lower click-through than the raw numbers alone imply (AI Overview + local pack + PAA above organic) |
| 10 | donate hair toronto | donate-hair-toronto | 90 | 1 | 45 | **commissioned 3 Nov, re-commissioned in full 17 Nov, 19 Nov, 25 Nov** (see COMMISSIONS.md) — still blocked on egress/`DATABASE_URL` for the writer, same fault as #6/#9 |
| 11 | charities in toronto / toronto charities | covered by / and /toronto-charities-list/ | 180 | 58 | — | covered |
| 12 | charity events toronto | covered by /charity-events-toronto/ | 100 | 1 | — | covered |

No new cluster surfaced this pull: every question-phrased term under the
eight seed keywords maps to a parent_topic already on this table (see
clusters.json), the ninth pull running with this result. No row's status
changed. Row #9's hold broke for the first time since 2 Nov (KD 0 → 10);
row #4's KD4 drift (first seen 9 Nov) is settled at the same number for a
fifth pull running; "how to volunteer in toronto" cleared the three-pull
settle bar at difficulty 24 (inside row #1/#3's fold); "where can i
volunteer in toronto" (same fold) held its 30 Nov move to difficulty 22 for
a second pull; row #7's own head term moved for the first time this cache
has tracked it (KD 6 → 7). None of this changes a score or status (see
research/EVIDENCE.md).
