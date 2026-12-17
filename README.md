# YouTube Affiliate & Description Link Rot Dataset (2026)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Live Leaderboard](https://img.shields.io/badge/Live_Leaderboard-creatorping.online-blue)](https://creatorping.online/leaderboard)

An open empirical dataset measuring **external & affiliate link rot across 30 major global YouTube channels** (up to **1,000 videos per channel**), collected and maintained by **[CreatorPing](https://creatorping.online/)**.

Live weekly-updated leaderboard: **https://creatorping.online/leaderboard**
Full methodology & free channel scanner: **https://creatorping.online/youtube-link-rot-report**

---

## Key 2026 Findings

- **Channels audited:** 30 major YouTube channels (tech, photography, entertainment, productivity, gaming)
- **Total videos scanned:** 25,232
- **Unique external links verified:** 6,880
- **Unique broken / dead links found:** 270 (**3.92%** average unique-link failure rate)
- **Total affected video description slots:** 7,028 (because upload-default links like `kit.co` or sponsor URLs repeat across hundreds of videos)

### Top 15 Channels in Dataset (Snapshot: 2026-12-15)

| # | Channel | Videos Scanned | Unique Links | Broken Links | Affected Video Slots | Primary Failure Pattern |
|---:|---|---:|---:|---:|---:|---|
| 1 | `@AlexiBexi` | 988 | 229 | **34** (14.85%) | 50 | HTTP 404 Not Found / Gone |
| 2 | `@Dave2D` | 848 | 223 | **24** (10.76%) | 24 | Blocked non-public or unresolvable host |
| 3 | `@MrBeast` | 1,000 | 285 | **15** (5.26%) | 16 | HTTP 404 Not Found / Gone |
| 4 | `@Jesser` | 1,000 | 256 | **14** (5.47%) | 90 | Two URLs glued together without a space |
| 5 | `@MattDAvella` | 474 | 231 | **14** (6.06%) | 71 | HTTP 404 Not Found / Gone |
| 6 | `@UnboxTherapy` | 1,000 | 229 | **14** (6.11%) | 17 | HTTP 404 Not Found / Gone |
| 7 | `@PeterMcKinnon` | 869 | 247 | **13** (5.26%) | 1,224 | HTTP 404 Not Found / Gone |
| 8 | `@iJustine` | 1,000 | 231 | **12** (5.19%) | 61 | HTTP 404 Not Found / Gone |
| 9 | `@JerryRigEverything` | 1,000 | 224 | **12** (5.36%) | 18 | SSL certificate error (browsers may block this page) |
| 10 | `@SaraDietschy` | 750 | 229 | **11** (4.8%) | 75 | HTTP 410 Not Found / Gone |
| 11 | `@KubaKlawiter` | 960 | 225 | **11** (4.89%) | 19 | HTTP 404 Not Found / Gone |
| 12 | `@DerTechnikmeister` | 1,000 | 223 | **9** (4.04%) | 259 | Two URLs glued together without a space |
| 13 | `@MatthewEncina` | 96 | 229 | **9** (3.93%) | 54 | HTTP 410 Not Found / Gone |
| 14 | `@FlossyCarter` | 1,000 | 223 | **7** (3.14%) | 980 | HTTP 404 Not Found / Gone |
| 15 | `@JustinTse` | 1,000 | 223 | **7** (3.14%) | 22 | Product out of stock or discontinued |

---

## Files Included

1. `youtube_link_rot_2026.csv` — Clean tabular dataset ready for Pandas, R, Excel, or Tableau.
2. `youtube_link_rot_2026.json` — Full structured JSON with summary statistics and metadata.
3. `dataset-metadata.json` — Kaggle dataset descriptor (`CC-BY-4.0`).

### Column Dictionary

| Column | Description |
|---|---|
| `rank` | Rank by unique broken links found |
| `handle` | Public YouTube channel `@handle` |
| `channel_title` | Public channel name |
| `videos_scanned` | Number of recent public videos audited (up to 1,000) |
| `unique_links_checked` | Distinct external (non-YouTube) URLs extracted from descriptions |
| `unique_broken_links` | Distinct URLs returning HTTP 404, HTTP 410 Gone, DNS/SSL failure, or malformed glued URLs |
| `broken_rate_pct` | Percentage of unique links broken (`unique_broken_links / unique_links_checked * 100`) |
| `affected_video_slots` | Total video descriptions containing at least one broken link from this channel |
| `top_issue` | Most common failure reason detected on the channel |
| `scanned_at` | UTC snapshot date |

---

## Quick Analysis Example (Python / Pandas)

```python
import pandas as pd

df = pd.read_csv("youtube_link_rot_2026.csv")
print("Total videos scanned:", df["videos_scanned"].sum())
print("Total affected video slots:", df["affected_video_slots"].sum())
print(df.sort_values("affected_video_slots", ascending=False)[["handle", "unique_broken_links", "affected_video_slots"]].head(10))
```

---

## Citation & License

Licensed under **CC BY 4.0**. If you reference these numbers in articles, videos, or research, please cite:

> CreatorPing (2026). *YouTube Affiliate & Description Link Rot Dataset (2026)*. Available at: https://creatorping.online/leaderboard
