# Research Lab -- lessons, NBA (EXPLORATORY)

_Generated 2026-12-06T01:54:26Z by research/lab/report.py after each run. **Exploratory, not proof**: each line compares a candidate with the one it builds on, gate by gate, with no correction for how many comparisons there are. Only the Inspector General's verdicts and the sealed exam decide anything._

- **helped**: beat its parent in all three gates · **faded**: helped in the first gate but by less than half as much (or not at all) in the last · **no effect**: anything else. A candidate is only compared with a parent that ran under the same Constitution version (same seasons).
- Lines starting **Signal** come from the search, refreshed every round: the signal on a base model vs that base alone in each search period (2014–2016 only); **helped** = better in all three periods on most of the bases it was tried on.

## Helped (1)

- SRS · carry 0.1 · prior 24 vs the line-only baseline: helped in every gate (+0.03 / +0.22 / +0.81 pts in 2017 / 2018 / 2019).

## Faded (13)

- Signal def-ft-rate (total) on top of a base model: helped in 2014, then faded (helped in all three on 0 of 1); on average +0.01 / +0.00 / +0.00 pts in 2014 / 2015 / 2016.
- Signal def-ft-rate~c0.3 (total) on top of a base model: helped in 2014, then faded (helped in all three on 0 of 1); on average +0.01 / +0.00 / +0.00 pts in 2014 / 2015 / 2016.
- Signal def-ft-rate~c0.7 (total) on top of a base model: helped in 2014, then faded (helped in all three on 0 of 1); on average +0.01 / +0.00 / +0.00 pts in 2014 / 2015 / 2016.
- Signal def-tov-rate (spread) on top of a base model: helped in 2014, then faded (helped in all three on 0 of 2); on average +0.00 / -0.09 / -0.10 pts in 2014 / 2015 / 2016.
- Signal def-tov-rate (total) on top of a base model: helped in 2014, then faded (helped in all three on 0 of 2); on average +0.00 / -0.01 / +0.00 pts in 2014 / 2015 / 2016.
- Signal def-tov-rate~c0.3 (total) on top of a base model: helped in 2014, then faded (helped in all three on 0 of 1); on average +0.01 / -0.01 / +0.00 pts in 2014 / 2015 / 2016.
- Signal def-tov-rate~c0.7 (total) on top of a base model: helped in 2014, then faded (helped in all three on 0 of 1); on average +0.01 / -0.01 / +0.00 pts in 2014 / 2015 / 2016.
- Signal def-tov-rate~h20 (total) on top of a base model: helped in 2014, then faded (helped in all three on 0 of 1); on average +0.01 / -0.05 / +0.00 pts in 2014 / 2015 / 2016.
- Signal off-3pa-rate (spread) on top of a base model: helped in 2014, then faded (helped in all three on 0 of 2); on average +0.01 / -0.15 / -0.13 pts in 2014 / 2015 / 2016.
- Signal off-3pa-rate~c0.3 (spread) on top of a base model: helped in 2014, then faded (helped in all three on 0 of 2); on average +0.00 / -0.13 / -0.10 pts in 2014 / 2015 / 2016.
- Signal off-3pa-rate~c0.7 (spread) on top of a base model: helped in 2014, then faded (helped in all three on 0 of 2); on average +0.01 / -0.16 / -0.13 pts in 2014 / 2015 / 2016.
- Signal off-3pa-rate~h20 (spread) on top of a base model: helped in 2014, then faded (helped in all three on 0 of 2); on average +0.01 / -0.14 / -0.05 pts in 2014 / 2015 / 2016.
- Signal off-3pa-rate~h5 (spread) on top of a base model: helped in 2014, then faded (helped in all three on 0 of 2); on average +0.08 / -0.12 / -0.10 pts in 2014 / 2015 / 2016.

## No effect (60)

- Blend of 2: s-e425bd72 + s-066ccdc8 vs the line-only baseline: no consistent effect (-0.12 / +0.42 / +0.67 pts in 2017 / 2018 / 2019).
- Signal def-drtg (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.26 / -0.14 / -0.28 pts in 2014 / 2015 / 2016.
- Signal def-drtg (total) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.03 / +0.01 / +0.02 pts in 2014 / 2015 / 2016.
- Signal def-efg (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.14 / -0.14 / -0.17 pts in 2014 / 2015 / 2016.
- Signal def-efg (total) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.03 / +0.00 / +0.02 pts in 2014 / 2015 / 2016.
- Signal def-ft-rate (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.01 / -0.05 / -0.05 pts in 2014 / 2015 / 2016.
- Signal def-ft-rate~c0.3 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.01 / -0.05 / -0.05 pts in 2014 / 2015 / 2016.
- Signal def-ft-rate~c0.7 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.01 / -0.06 / -0.02 pts in 2014 / 2015 / 2016.
- Signal def-ft-rate~h20 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.02 / -0.04 / +0.02 pts in 2014 / 2015 / 2016.
- Signal def-ft-rate~h20 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average +0.00 / +0.00 / +0.00 pts in 2014 / 2015 / 2016.
- Signal def-ft-rate~h5 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.02 / -0.03 / -0.02 pts in 2014 / 2015 / 2016.
- Signal def-ft-rate~h5 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.03 / -0.05 / +0.00 pts in 2014 / 2015 / 2016.
- Signal def-oreb (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.08 / -0.05 / +0.04 pts in 2014 / 2015 / 2016.
- Signal def-oreb (total) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.09 / +0.01 / +0.02 pts in 2014 / 2015 / 2016.
- Signal def-oreb~c0.3 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.08 / -0.03 / +0.04 pts in 2014 / 2015 / 2016.
- Signal def-oreb~c0.3 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.08 / +0.00 / +0.04 pts in 2014 / 2015 / 2016.
- Signal def-oreb~c0.7 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.07 / -0.07 / +0.05 pts in 2014 / 2015 / 2016.
- Signal def-oreb~c0.7 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.08 / +0.00 / +0.04 pts in 2014 / 2015 / 2016.
- Signal def-oreb~h20 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.04 / +0.00 / +0.04 pts in 2014 / 2015 / 2016.
- Signal def-oreb~h20 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.06 / +0.00 / +0.04 pts in 2014 / 2015 / 2016.
- Signal def-oreb~h5 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.12 / -0.09 / +0.04 pts in 2014 / 2015 / 2016.
- Signal def-oreb~h5 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.08 / +0.05 / +0.06 pts in 2014 / 2015 / 2016.
- Signal def-pace (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.11 / +0.03 / +0.06 pts in 2014 / 2015 / 2016.
- Signal def-tov-rate~c0.3 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.03 / -0.06 / -0.09 pts in 2014 / 2015 / 2016.
- Signal def-tov-rate~c0.7 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.00 / -0.09 / -0.09 pts in 2014 / 2015 / 2016.
- Signal def-tov-rate~h20 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.05 / -0.10 / -0.11 pts in 2014 / 2015 / 2016.
- Signal def-tov-rate~h5 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.03 / -0.08 / -0.05 pts in 2014 / 2015 / 2016.
- Signal def-tov-rate~h5 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average +0.00 / +0.00 / +0.00 pts in 2014 / 2015 / 2016.
- Signal off-3pa-rate (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.16 / -0.13 / +0.08 pts in 2014 / 2015 / 2016.
- Signal off-3pa-rate~c0.3 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.15 / -0.13 / +0.08 pts in 2014 / 2015 / 2016.
- Signal off-3pa-rate~c0.7 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.15 / -0.13 / +0.08 pts in 2014 / 2015 / 2016.
- Signal off-3pa-rate~h20 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.16 / -0.13 / +0.08 pts in 2014 / 2015 / 2016.
- Signal off-3pa-rate~h5 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.15 / -0.13 / +0.08 pts in 2014 / 2015 / 2016.
- Signal off-efg (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.17 / -0.04 / -0.28 pts in 2014 / 2015 / 2016.
- Signal off-efg (total) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.05 / +0.04 / +0.05 pts in 2014 / 2015 / 2016.
- Signal off-ft-rate (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.25 / -0.18 / -0.23 pts in 2014 / 2015 / 2016.
- Signal off-ft-rate (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.13 / +0.07 / +0.06 pts in 2014 / 2015 / 2016.
- Signal off-oreb (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.07 / -0.11 / -0.08 pts in 2014 / 2015 / 2016.
- Signal off-oreb (total) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.03 / -0.02 / +0.02 pts in 2014 / 2015 / 2016.
- Signal off-oreb~c0.3 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.07 / -0.10 / -0.07 pts in 2014 / 2015 / 2016.
- Signal off-oreb~c0.3 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.01 / -0.05 / +0.00 pts in 2014 / 2015 / 2016.
- Signal off-oreb~c0.7 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.09 / -0.10 / -0.08 pts in 2014 / 2015 / 2016.
- Signal off-oreb~c0.7 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.01 / -0.02 / +0.00 pts in 2014 / 2015 / 2016.
- Signal off-oreb~h20 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.04 / -0.08 / -0.09 pts in 2014 / 2015 / 2016.
- Signal off-oreb~h20 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.01 / -0.05 / +0.00 pts in 2014 / 2015 / 2016.
- Signal off-oreb~h5 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.09 / -0.11 / -0.09 pts in 2014 / 2015 / 2016.
- Signal off-oreb~h5 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.03 / -0.05 / +0.00 pts in 2014 / 2015 / 2016.
- Signal off-ortg (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.25 / -0.31 / -0.56 pts in 2014 / 2015 / 2016.
- Signal off-ortg (total) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.05 / -0.02 / +0.02 pts in 2014 / 2015 / 2016.
- Signal off-pace (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.11 / +0.03 / +0.06 pts in 2014 / 2015 / 2016.
- Signal off-tov-rate (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.07 / -0.05 / -0.00 pts in 2014 / 2015 / 2016.
- Signal off-tov-rate (total) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.09 / +0.02 / +0.02 pts in 2014 / 2015 / 2016.
- Signal off-tov-rate~c0.3 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.07 / -0.04 / -0.02 pts in 2014 / 2015 / 2016.
- Signal off-tov-rate~c0.3 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.07 / +0.00 / +0.04 pts in 2014 / 2015 / 2016.
- Signal off-tov-rate~c0.7 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.07 / -0.06 / -0.01 pts in 2014 / 2015 / 2016.
- Signal off-tov-rate~c0.7 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.07 / +0.00 / +0.04 pts in 2014 / 2015 / 2016.
- Signal off-tov-rate~h20 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.04 / -0.05 / +0.00 pts in 2014 / 2015 / 2016.
- Signal off-tov-rate~h20 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average +0.00 / +0.00 / +0.00 pts in 2014 / 2015 / 2016.
- Signal off-tov-rate~h5 (spread) on top of a base model: no consistent effect (helped in all three on 0 of 2); on average -0.09 / -0.08 / -0.01 pts in 2014 / 2015 / 2016.
- Signal off-tov-rate~h5 (total) on top of a base model: no consistent effect (helped in all three on 0 of 1); on average -0.07 / +0.00 / +0.04 pts in 2014 / 2015 / 2016.

## What the search learned (186,940 configurations, 2014–2016 only)

- spread · elo · `hfa_elo`: best 15 (median t +1.85), worst 150 (+0.44) over 133311 configurations
- spread · elo · `k`: best 3 (median t +1.85), worst 40 (-1.26) over 133311 configurations
- spread · elo · `market_blend`: best 0.9688 (median t +1.85), worst 0.0 (+0.84) over 133311 configurations
- spread · elo · `mov`: best none (median t +1.15), worst 538 (+0.56) over 133311 configurations
- spread · elo · `revert`: best 0.775 (median t +1.85), worst 0.15 (+0.56) over 133311 configurations
- spread · signals · `base`: best {'params': {'carry': 0.75, 'hfa_pts': 0.0, 'margin_cap': 22, 'prior_w': 40.0}, 'type': 'srs'} (median t +2.42), worst {'params': {'carry': 0.5, 'hfa_pts': 0.5, 'margin_cap': None, 'prior_w': 28.0}, 'type': 'srs'} (+2.02) over 332 configurations
- spread · signals · `signals`: best [{'carry': 0.5, 'den': 'fga', 'halflife': 20, 'id': 'def-ft-rate~h20', 'kind': 'team', 'markets': ['spread', 'total'], 'num': {'fta': 1}, 'reason': 'Automatic variant of def-ft-rate (half-life 20, carry 0.5): Free-throw attempts allowed per field-goal attempt, how often a defense fouls.', 'side': 'defense', 'variant_of': 'def-ft-rate'}, {'carry': 0.5, 'den': 'poss', 'halflife': 20, 'id': 'def-oreb~h20', 'kind': 'team', 'markets': ['spread', 'total'], 'num': {'oreb': 1}, 'reason': 'Automatic variant of def-oreb (half-life 20, carry 0.5): Offensive rebounds allowed per possession, how well a defense finishes possessions with a rebound.', 'side': 'defense', 'variant_of': 'def-oreb'}] (median t +2.74), worst [{'carry': 0.5, 'den': 'poss', 'halflife': 10, 'id': 'off-ortg', 'kind': 'team', 'markets': ['spread', 'total'], 'num': {'points': 1}, 'reason': 'Points per possession (offensive rating) separates scoring quality from pace; scoring margin mixes both.', 'side': 'offense'}] (+0.76) over 332 configurations
- spread · srs · `carry`: best 0.15 (median t +1.80), worst 1.0 (+1.19) over 49488 configurations
- spread · srs · `hfa_pts`: best 0.875 (median t +1.90), worst 4.0 (+0.94) over 49488 configurations
- spread · srs · `margin_cap`: best 8 (median t +1.45), worst None (+0.95) over 49488 configurations
- spread · srs · `prior_w`: best 48.0 (median t +2.13), worst 0.5 (+0.74) over 49488 configurations
- spread · team_rating · `def_weight`: best 1.0 (median t +0.63), worst 0.5 (+0.29) over 689 configurations
- spread · team_rating · `halflife`: best 1 (median t +1.08), worst 5 (-0.22) over 689 configurations
- spread · team_rating · `season_carry`: best 0.6062 (median t +0.89), worst 0.2 (+0.07) over 689 configurations
- total · pace_eff · `halflife`: best 1 (median t +0.46), worst 5 (-0.49) over 245 configurations
- total · pace_eff · `season_carry`: best 0.625 (median t +0.05), worst 0.85 (-0.23) over 245 configurations
- total · signals · `signals`: best [{'carry': 0.5, 'den': 'fga', 'halflife': 10, 'id': 'def-efg', 'kind': 'team', 'markets': ['spread', 'total'], 'num': {'fg3m': 0.5, 'fgm': 1}, 'reason': 'Effective field-goal percentage allowed, the defensive version of the first factor.', 'side': 'defense'}, {'carry': 0.5, 'den': 'fga', 'halflife': 10, 'id': 'off-3pa-rate', 'kind': 'team', 'markets': ['spread', 'total'], 'num': {'fg3a': 1}, 'reason': "Share of shots that are threes; shot selection drives efficiency and how much a team's scoring varies.", 'side': 'offense'}] (median t +1.60), worst [{'carry': 0.5, 'den': 'poss', 'halflife': 10, 'id': 'def-tov-rate', 'kind': 'team', 'markets': ['spread', 'total'], 'num': {'tov': 1}, 'reason': 'Turnovers forced per possession, the defensive side of the second factor.', 'side': 'defense'}, {'carry': 0.5, 'den': 'fga', 'halflife': 10, 'id': 'off-ft-rate', 'kind': 'team', 'markets': ['spread', 'total'], 'num': {'fta': 1}, 'reason': 'Free-throw attempts per field-goal attempt, the fourth factor (getting to the line).', 'side': 'offense'}] (+0.65) over 159 configurations
- total · team_rating · `halflife`: best 1 (median t +0.87), worst 40 (-0.12) over 686 configurations
- total · team_rating · `season_carry`: best 0.6062 (median t +0.70), worst 0.2 (+0.15) over 686 configurations
