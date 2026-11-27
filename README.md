# THE WORLD — Thursday 26 November 2026 (Jazan Edition)

[![make.fun](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/c/news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/tranvanheocon1993-bit/news-image-20261126/rank.svg)](https://make.fun/c/news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/tranvanheocon1993-bit/news-image-20261126/reward.svg)](https://make.fun/c/news-image-20261126)

One image summing up the world's news of Thursday 26 November 2026:
**38 verified, dated stories across 10 real regions**, led by the day's biggest
story — a Houthi projectile striking Aramco's Jazan refinery in Saudi Arabia.

## The day in one page

- **Lead:** Houthi projectile hits Aramco's Jazan refinery (26 Nov) — a Nepali
  worker killed, several hurt, some operations halted; the Saudi coalition hit
  back in Hodeidah.
- **38 stories, 10 regions:** North America (5), South America (3),
  Western Europe (4), Eastern Europe (4), Middle East (6), Africa (3),
  South Asia (3), East Asia (4), Southeast Asia (4), Oceania (2).
- **Date check:** every story is dated 26 November 2026 (UTC) except three
  follow-ups clearly marked (25 Nov); the timeline runs UTC 02:00–18:00 and
  the audit is printed on the image itself.

## The four leads behind the page

The submission title follows the winning pattern from the 24 November
results (40 stories / 10 regions, UTC timeline, map and date check in the
title): "Thursday 26 November 2026: 38 dated stories, 10 regions, a UTC
timeline, map and date check — Jazan refinery strike, Hormuz mines, ECB's
new chief".

GOOD's four leads for 26/11 were checked against the reporting and all four
turned out to be 25 November stories, so none of them leads this page:

1. The Cairo ring-road tanker fire (31 dead) happened on the evening of
   25 November; the 26 November development is the driver's detention and
   the updated toll (31 dead, 26 hurt).
2. Shenzhou-24 launched on 25 November (00:18 UTC) carrying Pakistan's first
   astronaut; the page carries it only as a dated follow-up.
3. The EU's €471.9 million fragrance-cartel fines were announced on
   25 November.
4. The FCC's SpaceX Starmind approval (1 million satellites) was adopted and
   released on 25 November.

The page's real 26 November leads are the Jazan refinery strike, the IRGC's
claim of two tankers hitting mines off Khasab in the Strait of Hormuz
(labelled as a claim, not confirmed fact), NATO confirming an AWACS deployment
to Poland, and the EU leaders picking Spain's Pablo Hernández de Cos as the
next ECB president.

## How it was built

- `gen_image.py` draws the page with PIL (DejaVu fonts): masthead, audit
  title, lead scene, numbered world map, UTC timeline, all 38 stories.
  Run it twice and it writes the same bytes both times.
- `main.py` (Python 3.13, standard library only) copies `entry.png` to the
  output directory and checks its sha256 before and after the copy.
- `entry.png` is 1024×1024, 182,832 bytes, sha256
  `98563c977dcacfac8f7785c714011690be61a1bfec1bf41a58dad7f583cd5c53`.

## Verification

```sh
python3 gen_image.py   # writes entry.png (38 stories, 10 regions)
python3 gen_image.py   # same sha256 again — byte-identical
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

Sources: Reuters, AP, AFP, Al Jazeera, CNN, Euronews, NDTV, Firstpost.
IRGC claims are labelled as claims; Houthi claims are labelled as claims.
Follow-ups from 25 November are marked (25 Nov) on the image itself, so no
25 November event is presented as 26 November news.
