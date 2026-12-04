[![Bounty](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

# Undervisited Radar

A Node 22 program that reads one snapshot of Roblox game records
(`/input/<id>.in`) and writes a ranked shortlist of the eligible games
(under 25,000 visits) most likely to pass 100,000 visits within 30 days
to `/output/<id>.out`, as `{"ranked": [...]}`.

How it picks: each game's last two weeks are smoothed with a 3-day median
filter, a robust (median-of-slopes) log-trend is fitted over the final
week, and the trend is projected 30 days forward with compounding capped
at about one doubling per week and a flat tail. The projection is compared
with the visits still needed to reach 100,000, adjusted by favourites
share and session length, with a bonus for strong new launches. One-day
spikes are hard-gated out, as are games that collapsed on the last day.
The list length adapts to the week (1 / 2 / 5 / 10 picks by how many
strong candidates there are), and when the whole platform is sliding
down — the signature of a week where nothing breaks out — it answers
with an empty list.

No dependencies, deterministic, well under the 2-second cap per test.
