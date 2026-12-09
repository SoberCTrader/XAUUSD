# XAUUSD PHASE II - DATA RECEIPT & DIGEST

Run: phase2_digest.py (python 3.12.14) at 2026-12-09 08:30:17 UTC. Input dir: `/workspace/XAUUSD`. Files found: 10.

## MANIFEST

| file | bytes | md5 | rows | first bar | last bar | tf | claimed | actual | symbol |
|---|---|---|---|---|---|---|---|---|---|
| CCMonthCapture XAUUSD D1 19980421-20261105.csv | 403897 | 28f2bb3b0a2cc86e68ae411406cd2d0b | 7414 | 1998-04-21 21:00:00 | 2026-11-04 22:00:00 | d1 | 1998-2026 | 1998-04-21 21:00:00 .. 2026-11-04 22:00:00 | XAUUSD |
| CCMonthCapture XAUUSD D1 20261105-20261203.csv | 1232 | 15b673995921ee108ae48300a87204d5 | 21 | 2026-11-05 22:00:00 | 2026-12-03 22:00:00 | d1 | 2026 | 2026-11-05 22:00:00 .. 2026-12-03 22:00:00 | XAUUSD |
| CCMonthCapture XAUUSD h4 20140711-20261105.csv | 1092853 | 18d9ed2ffb90a94ca957e5ff84c5dbde | 19045 | 2014-07-11 05:00:00 | 2026-11-05 18:00:00 | h4 | 2014-2026 | 2014-07-11 05:00:00 .. 2026-11-05 18:00:00 | XAUUSD |
| CCMonthCapture XAUUSD h4 20200520-20261203.csv | 581777 | bd78cb906b3d9114d76be85ab3e8e113 | 10126 | 2020-05-20 05:00:00 | 2026-12-03 22:00:00 | h4 | 2020-2026 | 2020-05-20 05:00:00 .. 2026-12-03 22:00:00 | XAUUSD |
| CCMonthCapture XAUUSD t100 20210101-20261105.csv | 104718690 | 4495fd3b0ec84fb85e4839aae26e42e7 | 1887702 | 2021-01-03 23:02:55 | 2026-11-05 21:57:48 | t100 | 2021-2026 | 2021-01-03 23:02:55 .. 2026-11-05 21:57:48 | XAUUSD |
| CCMonthCapture XAUUSD t100 20261105-20261203.csv | 3199441 | 69a199716902fddae0cfec9c6c39f738 | 57631 | 2026-11-05 00:00:35 | 2026-12-03 23:58:56 | t100 | 2026 | 2026-11-05 00:00:35 .. 2026-12-03 23:58:56 | XAUUSD |
| CCMonthCapture XAUUSD t100 20261112-20261209.csv | 2477507 | d044efb641440468423bebed95d558f6 | 44627 | 2026-11-12 00:00:27 | 2026-12-03 23:58:56 | t100 | 2026 | 2026-11-12 00:00:27 .. 2026-12-03 23:58:56 | XAUUSD |
| CCMonthCapture XAUUSD t500 20201002-20261113.csv | 21669199 | 67f765b223fe7698f0ca292116842292 | 390619 | 2020-10-02 00:05:02 | 2026-11-13 21:56:08 | t500 | 2020-2026 | 2020-10-02 00:05:02 .. 2026-11-13 21:56:08 | XAUUSD |
| CCMonthCapture XAUUSD t500 20210101-20261113.csv | 21108053 | e03e992693d931d3bd1a0ffa386050d1 | 380509 | 2021-01-03 23:05:32 | 2026-11-13 21:56:08 | t500 | 2021-2026 | 2021-01-03 23:05:32 .. 2026-11-13 21:56:08 | XAUUSD |
| CCMonthCapture XAUUSD t750 20261105-20261203.csv | 426499 | b1c1557d0a0299edaf2d8cbe62b3ccc3 | 7684 | 2026-11-05 00:03:42 | 2026-12-03 23:55:57 | t750 | 2026 | 2026-11-05 00:03:42 .. 2026-12-03 23:55:57 | XAUUSD |

- **d1**: 7435 rows (2 files), 1998-04-21 21:00:00 .. 2026-12-03 22:00:00; overlap 0/0 identical, 0 conflicts.
- **h4**: 19166 rows (2 files), 2014-07-11 05:00:00 .. 2026-12-03 22:00:00; overlap 10005/10005 identical, 0 conflicts.
- **t100**: 1942406 rows (3 files), 2021-01-03 23:02:55 .. 2026-12-03 23:58:56; overlap 47554/47554 identical, 0 conflicts.
- **t500**: 390619 rows (2 files), 2020-10-02 00:05:02 .. 2026-11-13 21:56:08; overlap 380509/380509 identical, 0 conflicts.
- **t750**: 7684 rows (1 file), 2026-11-05 00:03:42 .. 2026-12-03 23:55:57; overlap 0/0 identical, 0 conflicts.

## FORMAT

- CCMonthCapture XAUUSD D1 19980421-20261105.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture XAUUSD D1 20261105-20261203.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture XAUUSD h4 20140711-20261105.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture XAUUSD h4 20200520-20261203.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture XAUUSD t100 20210101-20261105.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture XAUUSD t100 20261105-20261203.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture XAUUSD t100 20261112-20261209.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture XAUUSD t500 20201002-20261113.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture XAUUSD t500 20210101-20261113.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture XAUUSD t750 20261105-20261203.csv: 7 fields date,time,O,H,L,C,V confirmed

## INTEGRITY

- **d1**: wrong-field-count 0; OHLC violations 0; duplicate ts 0; non-monotonic 0; zero-range 0; zero-volume 0.
- **h4**: wrong-field-count 0; OHLC violations 0; duplicate ts 0; non-monotonic 0; zero-range 2; zero-volume 0.
- **t100**: wrong-field-count 0; OHLC violations 0; duplicate ts 0; non-monotonic 0; zero-range 0; zero-volume 0.
- **t500**: wrong-field-count 0; OHLC violations 0; duplicate ts 0; non-monotonic 0; zero-range 0; zero-volume 0.
- **t750**: wrong-field-count 0; OHLC violations 0; duplicate ts 0; non-monotonic 0; zero-range 0; zero-volume 0.

## GAPS & SEAMS

Timezone evidence (finest timeframe t100): UTC: session-open days (first bar after a >6h gap) start at 21:00-23:59 in 99% of cases; the 21/22 split flips with US DST (EDT/EST), matching the 21:00/22:00 UTC session boundary (histogram in receipt.json).
- d1 (thr 60.0h): weekend 1416, holiday 36, UNEXPLAINED 1.
- h4 (thr 10.0h): weekend 647, holiday 10, UNEXPLAINED 0.
- t100 (thr 6.0h): weekend 308, holiday 4, UNEXPLAINED 0.
- t500 (thr 6.0h): weekend 319, holiday 4, UNEXPLAINED 0.
- t750 (thr 6.0h): weekend 4, holiday 0, UNEXPLAINED 0.
  - UNEXPLAINED 2012-09-19 21:00:00 -> 2012-10-14 21:00:00 (600.0h)
- holiday gaps by name: Christmas x20; New Year's Day x19; Good Friday x15
- hole map **d1**: 1485 zero-bar days (incl. 1415 Fridays - this timeframe has no Friday bars in part of its range): 1998-04-24, 1998-05-01 ... (full map in receipt.json)
- hole map **h4**: 8 zero-bar days: 2016-12-25, 2017-01-01 ... (full map in receipt.json)
- hole map **t100**: 6 zero-bar days: 2022-12-25, 2023-01-01 ... (full map in receipt.json)
- hole map **t500**: 6 zero-bar days: 2022-12-25, 2023-01-01 ... (full map in receipt.json)
- hole map **t750**: 0 zero-bar days: 
- weekend seams: 1245 total across timeframes, mean |drift| 0.08%, worst 5:
  - [h4] 2020-01-03 18:00:00 -> 2020-01-05 22:00:00 close 1551.640 reopen 1584.820 drift +33.180 (2.14%)
  - [h4] 2020-03-13 17:00:00 -> 2020-03-15 21:00:00 close 1528.790 reopen 1555.420 drift +26.630 (1.74%)
  - [h4] 2022-02-25 18:00:00 -> 2022-02-27 22:00:00 close 1888.590 reopen 1921.130 drift +32.540 (1.72%)
  - [h4] 2026-04-10 17:00:00 -> 2026-04-12 21:00:00 close 4749.180 reopen 4672.680 drift -76.500 (-1.61%)
  - [h4] 2026-01-30 18:00:00 -> 2026-02-01 22:00:00 close 4885.180 reopen 4809.760 drift -75.420 (-1.54%)

## BAD TICKS

- **d1**: 1284 flagged bars (delta_close x966; wick x897; C x33; H x4). Full rows in anomalies.csv.
- **h4**: 198 flagged bars (delta_close x167; wick x105; C x2). Full rows in anomalies.csv.
- **t100**: 10 flagged bars (H x6; delta_close x3; wick x1). Full rows in anomalies.csv.
- **t500**: 6 flagged bars (delta_close x4; wick x2). Full rows in anomalies.csv.
  - CCMonthCapture XAUUSD t500 20201002-20261113.csv 2021-08-08 22:52:36 O=1726.160 H=1726.160 L=1681.850 C=1702.960 V=500 [wick 2.60%]
  - CCMonthCapture XAUUSD t500 20201002-20261113.csv 2022-02-25 21:53:07 O=1888.200 H=1928.220 L=1887.780 C=1920.400 V=500 [delta_close 1.71%]
- **t750**: 0 flagged bars (). Full rows in anomalies.csv.

## CROSS-VALIDATION

- same-timeframe overlaps: h4 10005/10005 identical; t100 47554/47554 identical; t500 380509/380509 identical
- t500 vs groups-of-5 t100, phase 2: 5129/5129 exact OHLCV matches (2026-11-01 23:03:44 .. 2026-11-13 21:56:08)
- t500 vs groups-of-5 t100, phase 3: 375380/375380 exact OHLCV matches (2021-01-03 23:05:32 .. 2026-10-30 20:51:49)
- t500 bars reproducible from t100 overall: 380509/390619 (97.41%); remainder = t500 tail beyond t100 end + phase-boundary groups
- daily H/L t100 vs d1, printed-day: 1527 days, H match 65 (4.3%), L match 59 (3.9%)
- daily H/L t100 vs d1, session-day: 1530 days, H match 1456 (95.2%), L match 1477 (96.5%)
- daily H/L t100 vs h4, printed-day: 1839 days, H match 250, L match 208
- daily H/L t100 vs h4, session-day: 1530 days, H match 231, L match 275
- daily H/L h4 vs d1, session-day: 3199 days, H match 2306 (72.1%), L match 2334 (73.0%) - h4 grid is offset from the d1 day stamp, both readings reported

## CALIBRATION DIGEST

(per-year tables shown for 2021+; full history incl. pre-2021 in receipt.json. Cost tiers for XAUUSD: base 0.0650, stress 0.3000 per unit = 6.500/30.000 pips, as % of avg bar range.)

### d1 (reference bars/day ~n/a; ref ticks/day ~104000)

- d1: cross-validation/synthetic frame; per-year table and 2021+ stats in receipt.json.

### h4 (reference bars/day ~n/a; ref ticks/day ~104000)

- h4: cross-validation/synthetic frame; per-year table and 2021+ stats in receipt.json.

### t100 (reference bars/day ~1040; ref ticks/day ~104000)

| year | bars | days | bars/day | ticks/day | min/bar | avg rng | med rng | avg rng % | base % | stress % |
|---|---|---|---|---|---|---|---|---|---|---|
| 2021 | 222032 | 310 | 716.2 | 71623.0 | 1.23 | 0.72 | 0.63 | 0.04 | 9.03 | 41.66 |
| 2022 | 231105 | 310 | 745.5 | 74550.0 | 1.23 | 0.761 | 0.66 | 0.04 | 8.54 | 39.41 |
| 2023 | 206156 | 307 | 671.5 | 67152.0 | 1.38 | 0.722 | 0.63 | 0.04 | 9.0 | 41.55 |
| 2024 | 298181 | 313 | 952.7 | 95265.0 | 0.95 | 0.83 | 0.73 | 0.03 | 7.83 | 36.13 |
| 2025 | 401989 | 311 | 1292.6 | 129257.0 | 0.73 | 1.341 | 1.14 | 0.04 | 4.85 | 22.37 |
| 2026 | 582943 | 288 | 2024.1 | 202411.0 | 0.5 | 1.925 | 1.52 | 0.04 | 3.38 | 15.58 |

**DEVIATION vs reference**: 2021: 716.2 bars/day vs ref ~1040 (-31% off, BELOW ref - but 0 unexplained gaps / 6 hole days, so not missing data: real lower tick throughput); 2022: 745.5 bars/day vs ref ~1040 (-28% off, BELOW ref - but 0 unexplained gaps / 6 hole days, so not missing data: real lower tick throughput); 2023: 671.5 bars/day vs ref ~1040 (-35% off, BELOW ref - but 0 unexplained gaps / 6 hole days, so not missing data: real lower tick throughput); 2026: 2024.1 bars/day vs ref ~1040 (95% off, ABOVE ref - higher tick throughput (vol regime))
### t500 (reference bars/day ~208; ref ticks/day ~104000)

| year | bars | days | bars/day | ticks/day | min/bar | avg rng | med rng | avg rng % | base % | stress % |
|---|---|---|---|---|---|---|---|---|---|---|
| 2021 | 44406 | 310 | 143.2 | 71623.0 | 6.4 | 1.707 | 1.5 | 0.09 | 3.81 | 17.57 |
| 2022 | 46221 | 310 | 149.1 | 74550.0 | 6.33 | 1.81 | 1.58 | 0.1 | 3.59 | 16.57 |
| 2023 | 41231 | 307 | 134.3 | 67151.0 | 7.13 | 1.717 | 1.51 | 0.09 | 3.79 | 17.48 |
| 2024 | 59637 | 313 | 190.5 | 95267.0 | 4.82 | 1.99 | 1.76 | 0.08 | 3.27 | 15.08 |
| 2025 | 80397 | 311 | 258.5 | 129256.0 | 3.75 | 3.213 | 2.75 | 0.09 | 2.02 | 9.34 |
| 2026 | 108617 | 271 | 400.8 | 200400.0 | 2.55 | 4.763 | 3.77 | 0.1 | 1.36 | 6.3 |

**DEVIATION vs reference**: 2021: 143.2 bars/day vs ref ~208 (-31% off, BELOW ref - but 0 unexplained gaps / 6 hole days, so not missing data: real lower tick throughput); 2022: 149.1 bars/day vs ref ~208 (-28% off, BELOW ref - but 0 unexplained gaps / 6 hole days, so not missing data: real lower tick throughput); 2023: 134.3 bars/day vs ref ~208 (-35% off, BELOW ref - but 0 unexplained gaps / 6 hole days, so not missing data: real lower tick throughput); 2026: 400.8 bars/day vs ref ~208 (93% off, ABOVE ref - higher tick throughput (vol regime))
- hourly bar density (00-24, printed hours): 00:12923 01:19920 02:15720 03:12827 04:9771 05:14177 06:17497 07:17720 08:18051 09:16116 10:14982 11:16174 12:22469 13:29922 14:30618 15:26416 16:21121 17:18269 18:16423 19:14903 20:9648 21:2178 22:4736 23:8038
- dead hours: none; top hours: 14,13,15,12,16,01
- Feb-Mar 2026: peak H 5419.420 @ 2026-03-02 07:18:12; max close 5417.320 @ 2026-03-02 07:18:12; max bar range 80.940 @ 2026-03-23 11:05:40; max |dC| 1.82% @ 2026-03-23 11:05:40; March trough close 4123.070; drawdown from max close 23.89%.
### t750 (reference bars/day ~139; ref ticks/day ~104000)

- t750: cross-validation/synthetic frame; per-year table and 2021+ stats in receipt.json.


## PHASE II READINESS

- t500 2020-10-02..2026-11-13: MA layer READY (390619 bars).
- t100 2021-01-03..2026-12-03: entry layer READY (1942406 bars); faithful-transpose cells (entry t100 + MA t500, wall-time separation as the transposition key) runnable offline.
- coverage mismatch: t500 extends to 2026-11-13, t100 only to 2026-12-03 - the last 10110 t500 bars have no t100 entry-layer coverage.
- not present in this run: t300. t300 would be derivable from t100 (groups of 3, phase calibrated by sweep) if t100 present; t750 from t1 ticks (groups of 750) where tick coverage exists; neither is derivable from a coarser bar file alone.
- present extra timeframes enabling cross-validation: t750, h4, d1. NOT present in this run: t300.
- No strategy backtest in this run - receipt and digest only; the strategy grid is a separate, later prompt.

## METHOD

- Tool: `phase2_digest.py` (python 3.12.14, stdlib only): `python3 phase2_digest.py <input_dir> [--instrument I --spread-base B --spread-stress S --pip P --synth-t500] [--out DIR]`; artifacts written next to the data; raw files read-only (in-memory copies).
- Parse: CSV, delimiter/header auto-detected; dates YYYY.MM.DD/YYYY-MM-DD/YYYY/MM/DD/YYYYMMDD; times HH:MM[:SS[.fff]]; bar files = 7 fields date,time,O,H,L,C,V (time,date auto-swapped); tick files = 4 fields date,time,bid,ask (ms timestamps) summarized as tick reference only. Bar timestamps are OPEN times, printed as-is; close-time = next bar open; last bar of each file open-ended.
- Symbol gate per file: median price outside the XAUUSD range (>=200) => SUSPECT wrong symbol, excluded from merge, both readings reported. XAUUSD ref 2021->2026 ~1798->~4500s; GBPJPY ref ~124-220.
- Merge per timeframe: dedupe by timestamp across files; overlaps compared bit-for-bit on printed OHLCV; conflicts reported with both readings (first file kept for stats, count disclosed). Integrity: field count != 7; H < max(O,C) or L > min(O,C); duplicate/non-monotonic timestamps; zero-range; zero-volume.
- Gap threshold per timeframe = max(6h, 2.5x median inter-bar gap). Class: weekend = Thu/Fri/Sat -> Sun/Mon 40-80h (intraday DST-adjusted 48-50h: 49h + Sun-Fri UTC offset, 4h EDT / 5h EST); holiday = span covers a computed US federal holiday 1998-2026 (Good Friday via computus, observance shifts, + 2025-01-09); else UNEXPLAINED (each listed). Hole map: zero-bar dates in [first,last] excl. Saturdays + listed holidays.
- Bad ticks (instrument-scaled, % of price): |dClose| > 1.5% of prev close (across_gap if gap > threshold), wick (H-L) > 2.5% of close, H or C == next session's reopen open (3dp) after such a gap (feed-contamination class). All flagged -> anomalies.csv; nothing deleted or fixed.
- Cross-validation: same-timeframe overlap equality; t500 = groups of 5 consecutive t100 (all 5 phases swept from file start, exact OHLCV + span); t300 = groups of 3; t100/t750 vs groups of 100/750 t1 ticks (mid and bid); daily H/L of finest frame vs h4/d1 under BOTH day definitions: printed date and DST-aware session day (open 22:00 UTC EDT / 23:00 UTC EST); --synth-t500 builds t500 from t100 groups of 5 phase 0, marked SYNTHETIC (on XAUUSD native t500 matched phase 3, 375380/375380 exact, so synthetic phase-0 grid is not bit-identical to the native chart).
- Digest: per-year bars/day, implied ticks/day = bars/day x tick size, median min/bar, avg/median range and % of close; cost ratio = spread / avg range (base 0.065, stress 0.3 per unit = 6.5/30.0 pips); hourly density on printed hours; Feb-Mar 2026 blowoff/crash metrics; weekend s

[truncated at 15 KB budget; full detail in receipt.json / anomalies.csv]
