# XAUUSD Phase II - packaging manifest

Originals verified by md5 at pack time; originals left untouched. Digest: REPORT.md / receipt.json / anomalies.csv (phase2_digest.py). Cost tiers: base $0.065/oz, stress $0.30/oz round-turn, pip=0.01. Canonical t500 20201002-20261113 from 7 yearly tick500 chunks (390,619 rows, overlap vs old master 380,509/380,509 bit-identical). t100 chunk 20261112-20261209 under-delivers tail: actual last bar 2026-12-03.

| original file | original md5 | bytes | rows | first bar | last bar | .gz md5 | .gz bytes |
|---|---|---|---|---|---|---|---|
| CCMonthCapture XAUUSD D1 19980421-20261105.csv | 28f2bb3b0a2cc86e68ae411406cd2d0b | 403897 | 7414 | 1998-04-21 21:00:00 | 2026-11-04 22:00:00 | 41e262b549ec22eb452eaaf71c872425 | 126843 |
| CCMonthCapture XAUUSD D1 20261105-20261203.csv | 15b673995921ee108ae48300a87204d5 | 1232 | 21 | 2026-11-05 22:00:00 | 2026-12-03 22:00:00 | 249d297b663644fc5700c72b0cf61b6e | 549 |
| CCMonthCapture XAUUSD h4 20140711-20261105.csv | 18d9ed2ffb90a94ca957e5ff84c5dbde | 1092853 | 19045 | 2014-07-11 05:00:00 | 2026-11-05 18:00:00 | 184aa55742d563cd43428a1462a04f7d | 337219 |
| CCMonthCapture XAUUSD h4 20200520-20261203.csv | bd78cb906b3d9114d76be85ab3e8e113 | 581777 | 10126 | 2020-05-20 05:00:00 | 2026-12-03 22:00:00 | c6667c87bea5e2d41f1ee05cb382ecc7 | 185166 |
| CCMonthCapture XAUUSD t100 20210101-20261105.csv | 4495fd3b0ec84fb85e4839aae26e42e7 | 104718690 | 1887702 | 2021-01-03 23:02:55 | 2026-11-05 21:57:48 | 0f66b1ba9f2dbaad68096cbff31bbdc3 | 23785071 |
| CCMonthCapture XAUUSD t100 20261105-20261203.csv | 69a199716902fddae0cfec9c6c39f738 | 3199441 | 57631 | 2026-11-05 00:00:35 | 2026-12-03 23:58:56 | c248f38298deaf8afd6716e397dd1b72 | 734473 |
| CCMonthCapture XAUUSD t100 20261112-20261209.csv | d044efb641440468423bebed95d558f6 | 2477507 | 44627 | 2026-11-12 00:00:27 | 2026-12-03 23:58:56 | bddac677baffdccce10a0cd290d97e56 | 569607 |
| CCMonthCapture XAUUSD t500 20201002-20261113.csv | 67f765b223fe7698f0ca292116842292 | 21669199 | 390619 | 2020-10-02 00:05:02 | 2026-11-13 21:56:08 | 44e24388e333acc2cb52707b8492b063 | 5527240 |
| CCMonthCapture XAUUSD t500 20210101-20261113.csv | e03e992693d931d3bd1a0ffa386050d1 | 21108053 | 380509 | 2021-01-03 23:05:32 | 2026-11-13 21:56:08 | a3d394558a52edda25a466e812c02f88 | 5385637 |
| CCMonthCapture XAUUSD t750 20261105-20261203.csv | b1c1557d0a0299edaf2d8cbe62b3ccc3 | 426499 | 7684 | 2026-11-05 00:03:42 | 2026-12-03 23:55:57 | 5c32cf1920dbbbf5927c1fc0e24a1248 | 114131 |

Upload list: CCMonthCapture XAUUSD D1 19980421-20261105.csv.gz, CCMonthCapture XAUUSD D1 20261105-20261203.csv.gz, CCMonthCapture XAUUSD h4 20140711-20261105.csv.gz, CCMonthCapture XAUUSD h4 20200520-20261203.csv.gz, CCMonthCapture XAUUSD t100 20210101-20261105.csv.gz, CCMonthCapture XAUUSD t100 20261105-20261203.csv.gz, CCMonthCapture XAUUSD t100 20261112-20261209.csv.gz, CCMonthCapture XAUUSD t500 20201002-20261113.csv.gz, CCMonthCapture XAUUSD t500 20210101-20261113.csv.gz, CCMonthCapture XAUUSD t750 20261105-20261203.csv.gz, PACKAGING.md, REPORT.md, receipt.json, anomalies.csv
