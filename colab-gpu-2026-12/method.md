# Google Colab GPU availability, Christmas week 2026: method

## What was measured

From 11:15 ET on December 18 to 10:17 ET on December 25, 2026, a small script asked Google Colab for a GPU runtime twice an hour, at about :15 and :45 past. Each round asked for five configurations one after another: L4, A100, A100 high-memory (`A100-hm`), G4 and H100. When a runtime was granted, the script released it straight away. T4 GPUs and TPUs were not tested.

All requests came from one paid Colab account. The results describe what that account was offered. They are not a measure of Colab's total capacity, and other accounts, plans or regions may see different results.

## The file

`data.tsv` is tab-separated, one line per request:

| Column | Meaning |
| --- | --- |
| `timestamp_et` | When the request was made, ISO 8601 with the US Eastern offset |
| `gpu` | The configuration asked for; `-` on skipped rounds |
| `result` | `ok` (granted), `fail:503` (refused with HTTP 503) or `skip-busy` (round not run) |
| `seconds` | How long the request took to answer |

There are 1,420 requests in 284 complete rounds. Every refusal was an HTTP 503, which does not say whether Colab had no free GPUs or was holding this account back.

## Gaps

51 rounds were skipped (`skip-busy`) because the account was in use by our other jobs. They are not random: they include every round between 07:00 and 08:00 ET, and several afternoon rounds on December 21–23. Rates by hour or by day should be read with that in mind.

The script only looked twice an hour, so it cannot show openings that came and went between rounds.
