# moonhenge-measure

**How many nights a year Chicagoans can watch a low moon rise or set between buildings.** A byop/v1
measure source for Penlight (ward-wise-civic-tech). The scores come from
[Moonhenge](https://moonhenge.zagwa.org), which finds those nights and tells you where to stand.
See every area's score at [moonhenge.zagwa.org/areas.html](https://moonhenge.zagwa.org/areas.html).

This repo holds the published scores only. The Moonhenge site and its pipeline live elsewhere.

## Results (reference year 2027, built 2026-12-07)

- **The average resident has 10.7 finest nights a year** within a five-minute walk. 1% of residents
  have none.
- **A typical place to stand has 6.2 good nights a year.** One spot in five has none.
- **Most:** Douglas (29), the Loop (25), Oakland (25) and Riverdale (22).
- **Fewest:** West Ridge and North Center, about 4 each.

## Metrics

| metric | meaning | better |
|---|---|---|
| `moonhenge_finest_nights_nearby` | nights a year the average resident has a three-star moonhenge within 400 m | higher |
| `moonhenge_nights_per_spot` | nights a year with a two-star-or-better moonhenge from a typical spot on the area's streets and paths | higher |

**Why the headline counts three-star nights.** Almost any east–west street frames a low moon
between houses on some night. At the two-star bar the average resident has 144 nights a year
nearby and the number says little. Three-star nights need a bright moon, held low between
buildings for minutes, in a good sky. Those are rare enough to tell places apart.

**Why "nearby" and not "inside the area".** People walk across ward lines. Each populated 2020
Census block counts the nights when at least one place to stand within 400 m has a three-star
view. Ten streets lit on the same night count once. Each block then counts by its population, so
an area's value is the average resident's, wherever its lines are drawn.

## How it works

1. **Skyline.** Cook County's 2022 LIDAR surface (Illinois State Geological Survey), read at
   1.5 m. From a point every 30 m along Chicago's streets and paths (488,627 points), a sight line
   in each half degree of the compass a low moon can be in records how high the city reaches.
   Buildings and trees are kept apart.
2. **Moon.** Every moonrise and moonset of 2027 (705 of them), followed minute by minute against
   each point's skyline.
3. **Score.** Each pass scores 0 to 100 as on the site: minutes in view, how low the moon is, how
   well buildings hold it on both sides, moon phase, and how dark the sky is. 45 or more is two
   stars, 70 or more is three.
4. **Roll-up.** Nights per point, then nights within 400 m of each census block.

## What it leaves out

- **Weather.** The count assumes a clear sky.
- **Walking routes.** 400 m is a straight line.
- **Anything above street level.** Rooftops, balconies and windows don't count.
- **Other years.** The moon's path shifts on an 18.6-year cycle, so counts drift a little from year
  to year.

## Files (`layers/`)

| file | rows | what |
|---|---|---|
| `aggregation_spec.json` | | the byop/v1 spec: metric labels, methodology, how to combine |
| `residents.geojson` | 33,803 | populated 2020 Census blocks: `pop`, and `pop_x_nights` (population × finest nights within 400 m) |
| `standing_points.geojson` | 488,627 | places to stand: `nights` (two-star-or-better nights in 2027). 57 MB, attached to each release and not committed |

## Sources

- Illinois Height Modernization Program, Illinois State Geological Survey: Cook County 2022 LIDAR.
- OpenStreetMap contributors (ODbL): streets and paths.
- U.S. Census Bureau: 2020 block populations.
- [astronomy-engine](https://github.com/cosinekitty/astronomy) for the moon and sun.

## Validate

```bash
pip install git+https://github.com/ward-wise/ward-wise-measures
byop validate layers
```
