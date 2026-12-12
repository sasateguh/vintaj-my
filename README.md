---
license: other
license_name: bnm-terms-of-use
license_link: https://data.bnm.gov.my/terms-of-use
language:
- en
- ms
pretty_name: Vintaj MY
tags:
- official-statistics
- real-time-data
- revisions
- time-series
- economics
- finance
- malaysia
size_categories:
- 1M<n<10M
configs:
- config_name: versi
  data_files: bnm/versi.parquet
  default: true
- config_name: katalog
  data_files: bnm/katalog.parquet
- config_name: opr_decisions_history
  data_files: bnm/sejarah/opr_decisions.parquet
---

# Vintaj MY: dated vintages of Malaysian monetary and financial statistics

Every version of every dataset on the Bank Negara Malaysia open data portal (data.bnm.gov.my), captured since
2026-11-28 21:47 UTC, with the time each row was first seen and the time it was replaced or removed. Use it to see a
published number as it stood on a past date, to find which values were revised, and to measure when each table is updated.

[Bahasa Melayu](#bahasa-melayu) di bawah.

## At a glance (generated from the files in this release)

| | |
|---|---|
| Datasets | 215 |
| Rows in the latest vintage | 6,614,925 |
| Rows in the history tables | 6,614,925 |
| Dataset versions captured | 215 |
| Revised values recorded | 0 (in 0 datasets) |
| Capture runs | 2 |
| First vintage | 2026-11-28 21:47 UTC |
| Latest vintage in this release | 2026-11-28 21:48 UTC |
| Size | 43.3 MB |
| Versions rebuilt exactly from the history and checked against the original file | 215/215 |

| Section | Datasets |
|---|---|
| banking-system-credit-and-financing | 16 |
| financial-markets-bond-yields | 16 |
| financial-markets-foreign-exchange | 16 |
| insurance-and-takaful-balance-sheets-income-and-outgo | 14 |
| banking-system-payments | 13 |
| financial-markets-interest-rates | 11 |
| financial-markets-money-market | 10 |
| insurance-and-takaful-premiums-claims-and-commissions | 9 |
| financial-markets-bond-trading | 8 |
| monetary-system-liquidity-and-reserves | 8 |
| public-finance-federal-government-finance | 8 |
| financial-markets-bond-issuance-and-auctions | 7 |
| financial-markets-bond-market-size | 7 |
| banking-system-deposits-and-funding | 6 |
| insurance-and-takaful-key-indicators | 6 |
| insurance-and-takaful-risk-based-capital | 6 |
| monetary-system-money-supply | 6 |
| banking-system-balance-sheets | 5 |
| banking-system-lending-and-deposit-rates | 4 |
| external-sector-external-debt | 4 |
| financial-markets-capital-raising | 4 |
| insurance-and-takaful-intermediaries | 4 |
| insurance-and-takaful-policies-and-certificates | 4 |
| monetary-system-bnm-balance-sheet | 4 |
| external-sector-international-reserves | 3 |
| public-finance-federal-government-debt | 3 |
| banking-system-asset-quality-and-provisions | 2 |
| financial-markets-kijang-emas | 2 |
| institutions-and-access-employment | 2 |
| monetary-system-currency-in-circulation | 2 |
| external-sector-international-investment-position | 1 |
| financial-markets-bond-registers-and-announcements | 1 |
| financial-markets-derivatives | 1 |
| institutions-and-access-branches-and-atms | 1 |
| monetary-system-sources-uses-of-funds | 1 |

## Data descriptor

A short paper describing the source, the method and the validation of this release is included as
`kertas/vintaj-my-deskriptor-en.pdf` (Bahasa Melayu: `kertas/vintaj-my-deskriptor-ms.pdf`). Its numbers come from
`kertas/ukuran.json`, generated from the files of this release.

## Files

| Path | Content |
|---|---|
| `bnm/sejarah/<dataset>.parquet` | the dataset's columns plus `vintaj_dari` (first seen, UTC) and `vintaj_hingga` (replaced or removed, UTC; empty = still current) |
| `bnm/revisi/<dataset>.parquet` | one row per value that changed for the same key: `vintaj`, `kunci` (key as JSON), `lajur`, `lama`, `baru` |
| `bnm/versi.parquet` | one row per captured version: SHA-256 of the original file, capture time, server `Last-Modified`, rows, rows added, removed and revised |
| `bnm/katalog.parquet` | the portal catalogue at the latest capture: id, section, frequency, title, description |
| `bnm/meta/<dataset>.json` | dataset definition at the latest capture: fields with units, glossary, methodology, status |
| `bnm/catatan/*.jsonl` | logs: every file version (`fail`), catalogue additions and removals (`katalog`), definition changes (`meta`), every capture run (`larian`) |

### The data as it was at a time

```sql
-- DuckDB, straight from the Hub
SELECT * EXCLUDE (vintaj_dari, vintaj_hingga)
FROM 'hf://datasets/sasateguh/vintaj-my/bnm/sejarah/opr_decisions.parquet'
WHERE vintaj_dari <= TIMESTAMP '2026-12-01 00:00:00'
  AND (vintaj_hingga IS NULL OR vintaj_hingga > TIMESTAMP '2026-12-01 00:00:00');
```

```python
import pandas as pd
h = pd.read_parquet("hf://datasets/sasateguh/vintaj-my/bnm/sejarah/opr_decisions.parquet")
t = pd.Timestamp("2026-12-01")
as_of = h[(h.vintaj_dari <= t) & (h.vintaj_hingga.isna() | (h.vintaj_hingga > t))]
```

AI assistants can query the same data through the `vintaj` MCP server: https://github.com/sasateguh/vintaj

## How it is collected

The archiver ([vintaj](https://github.com/sasateguh/vintaj), version 0.1.0) requests every dataset file every
3 hours with conditional HTTP requests (ETag and Last-Modified), stores each new file once by its SHA-256, and records the
dataset definitions once a day. Times are capture times: a new version is placed within 3 hours after it appeared. The
server's `Last-Modified` header is kept separately in `versi.parquet`. Temporary errors (HTTP 403, 429, 5xx) are retried and
never recorded as versions.

The history table is a type 2 slowly changing dimension built from the full row: a row that is no longer in the new file
gets `vintaj_hingga`, a row that is new gets a new `vintaj_dari`. A revision is a row whose key (the non-numeric columns
that are unique in that version) is the same while a value column changed. A dataset without such a key gets no revision
rows. When the columns of a dataset change, the old history is kept as `<dataset>.s<n>.parquet`.

The original files are not redistributed. Before each release every stored version is rebuilt from the history and
compared row by row with the original file.

## Limits

- No vintages before 2026-11-28 21:47 UTC: the portal does not publish its own history.
- Capture times are bounded by the 3 hour schedule and by outages of the archiver; `catatan/larian.jsonl` lists every run.
- Revisions are detected from the data, not from release notes. Check the portal for the authoritative figures.

## Source, terms and licence

- Source: Bank Negara Malaysia. Data and information are subject to the
  [Terms of Use for BNM Datasets](https://data.bnm.gov.my/terms-of-use).
- This dataset is not affiliated with or endorsed by Bank Negara Malaysia. Values are stored exactly as served.
- Dataset values: Terms of Use for BNM Datasets (attribution required). Tables and logs created by this project (history
  timestamps, revision and version tables, run logs): CC BY 4.0.

## AI use

The archiver and this card were written with the help of Claude (Anthropic). The author reviewed the code, ran the tests
and checked every stored version against the original files. Every number in this card is generated from the files in
this release.

## Citation

See `CITATION.cff`.

## Bahasa Melayu

**Vintaj MY** menyimpan setiap versi setiap dataset di portal data terbuka Bank Negara Malaysia (data.bnm.gov.my) sejak
2026-11-28 21:47 UTC, berserta masa setiap baris mula dilihat dan masa ia digantikan atau dibuang. Gunakannya untuk melihat
angka yang diterbitkan seperti pada tarikh lepas, mencari nilai yang disemak semula, dan mengukur bila setiap jadual
dikemas kini.

**Isi.** `bnm/sejarah` (lajur asal + `vintaj_dari` dan `vintaj_hingga`, UTC), `bnm/revisi` (nilai lama dan baru bagi kunci
yang sama), `bnm/versi.parquet` (setiap versi fail: SHA-256, masa tangkapan, `Last-Modified` pelayan, baris ditambah,
dibuang dan disemak), `bnm/katalog.parquet`, `bnm/meta` (definisi dataset) dan log `bnm/catatan`.

**Cara dikumpul.** Setiap fail dataset diminta setiap 3 jam dengan permintaan HTTP bersyarat; fail baharu disimpan sekali
mengikut SHA-256; definisi dataset direkod sehari sekali. Masa ialah masa tangkapan. Sebelum setiap keluaran, setiap versi
dibina semula dari sejarah dan dibanding baris demi baris dengan fail asal.

**Deskriptor data.** Kertas ringkas tentang sumber, kaedah dan pengesahan keluaran ini: `kertas/vintaj-my-deskriptor-ms.pdf`
(Inggeris: `kertas/vintaj-my-deskriptor-en.pdf`).

**Had.** Tiada vintaj sebelum 2026-11-28 21:47 UTC. Revisi dikesan dari data, bukan dari nota keluaran; rujuk portal untuk
angka rasmi.

**Sumber dan lesen.** Sumber: Bank Negara Malaysia. Data dan maklumat tertakluk kepada Terms of Use for BNM Datasets. Set
data ini tidak bergabung dengan, dan tidak disokong oleh, Bank Negara Malaysia. Jadual dan log yang dicipta projek ini:
CC BY 4.0.

**Penggunaan AI.** Pengarkib dan kad ini ditulis dengan bantuan Claude (Anthropic). Penulis menyemak kod, menjalankan ujian
dan membandingkan setiap versi yang disimpan dengan fail asal. Setiap angka dalam kad ini dijana dari fail dalam keluaran
ini.

## Work with Sasa Teguh

[![Work with Sasa Teguh: book a call](https://raw.githubusercontent.com/sasateguh/.github/main/assets/work-with-sasa-teguh.png)](https://sasateguh.com/book)

This project is built and maintained by [Sasa Teguh](https://sasateguh.com), a studio in Malaysia. We build websites that are found on Google and in AI answers, and we set up systems like this one for businesses.

[Book a call](https://sasateguh.com/book) · hello@sasateguh.com · [More from Sasa Teguh](https://github.com/sasateguh)
