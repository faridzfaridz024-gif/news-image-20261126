# The World Today — 26 November 2026

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/faridzfaridz024-gif/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/faridzfaridz024-gif/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

A single 1024×1024 poster summing up Thursday, 26 November 2026 in world
news, built for the make.fun `news-image-20261126` competition (program/v1).

## The six stories

- **Hero — Parade / Top story:** Macy's Thanksgiving parade postponed —
  a first in 100 years. The 100th edition is moved to Saturday 28 November,
  8:30 a.m. ET, because of a coastal storm with wind gusts up to 65–70 mph;
  it was never postponed before (only suspended 1942–1944 in WWII).
- **Asia:** Blast at Bangkok oil depot injures at least 7 — an explosion
  and fire at Bangchak's refinery in eastern Bangkok injures at least seven
  people; four are in critical condition.
- **Asia:** 13 dead, 13 trapped in flooded Bogor gold mine — heavy rain
  floods an illegal gold mine in West Java; 26 miners are trapped 100 metres
  underground and rescue is halted by rain.
- **Asia:** Kim calls for wider tactical nuclear deployment — North Korea's
  Kim Jong Un urges tactical nuclear weapons across more domains, state media
  reports.
- **Europe:** EU leaders split over €45bn Ukraine loan — leaders in Brussels
  debate a €45 billion loan for Ukraine and the 2028–2034 budget, divided
  over who pays.
- **Africa:** Ebola in Congo tops 12,000 cases — the fastest-growing Ebola
  outbreak in history reaches 12,021 cases as fighting disrupts containment
  efforts.

The selection spans regions and fields: a parade, two Asian disasters, Asian
security, Europe, and Africa — six stories, six angles.

## How it was built

- `poster.html` — the authored 1024×1024 layout: masthead with the date,
  a hero photo with a dark caption bar, five story rows with coloured region
  tags, bold headlines and one-line summaries, and a sources footer.
- `hero.jpg` — an AI-generated image of a giant parade balloon floating
  above a New York City avenue between skyscrapers under dark storm clouds
  (no close-up faces, no text).
- `entry.png` — a headless-Chromium screenshot of `poster.html` at
  1024×1024 (617,376 bytes, RGB, ≤1 MiB).
- `main.ts` — the program. It is a pure copy program: it validates that
  `entry.png` starts with the PNG magic bytes, then copies it to
  `$MAKEFUN_OUTPUT_DIR/entry.png` and verifies the copy is byte-identical
  (same size). It uses only the Node 22 standard library, makes no network
  calls, and is deterministic — two runs produce byte-identical output.

## Checks passed

- Fact check 13/13: every poster headline and figure matches the
  verified-facts file (Macy's first postponement, Bangkok 7+ injured,
  Bogor 13 dead / 13 trapped, Kim tactical nukes, EU €45bn loan,
  Ebola 12,021 cases); no story reused from news-image-20261125.
- 300 px downscale legibility: the date is the most prominent element; the
  hero caption, headlines, region tags and summaries stay readable; no
  garbled text.
- PNG integrity: signature OK, every chunk CRC valid, IEND present, decodes
  fully, 617,376 B ≤ 1 MiB.
- `main.ts` run twice: byte-identical output (md5
  9eaf68c347373748118be9b83f0ca23f), matching the repo `entry.png`.

Sources: Reuters, AP — 26 November 2026.
