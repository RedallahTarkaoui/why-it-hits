# Why It Hits

**What makes some Moroccan rap songs popular?**

A data analysis project by Redallah Tarkaoui, published under [MoroccanWhys](https://moroccanwhys.github.io).

> Status: started 17 December 2026, planned to finish 13 January 2027. No findings yet.

## Overview

Total views alone do not say whether a song did well: a number that is huge for one artist can be ordinary for another. Why It Hits compares each song with the same artist's other songs, then looks at which characteristics are associated with the stronger ones.

It covers the full path: data collection, exploratory analysis, a relational database, SQL analysis, a dashboard and a written report.

## Research questions

1. Do songs with a featured artist beat the artist's usual result?
2. Does song length differ between hits and other songs?
3. Does the release day or month go with better results?

## Data

100 songs from 10 artists with different audience sizes.

| Column | Meaning |
|---|---|
| artist | Main artist |
| title | Official title |
| release_date | Date of the first official upload |
| featuring | Guest artists, separated by `;` |
| duration_s | Length in seconds |
| views | Views on the official upload |
| date_checked | Day the views were read |
| source | URL of the upload |

**Selection rules**

- Each artist's 10 most recent songs as main artist, at least six months old.
- One official upload per song. No remixes, teasers or reuploads.
- No song is added or removed because of its views.
- Exclusions are logged with their reason.

**Sources:** data is collected only where the source's terms allow it. The decision is recorded in `docs/sources`.

## Pipeline

| Stage | Content |
|---|---|
| Bronze | Raw CSV files and a manifest |
| EDA | Distributions, missing values, duplicates, outliers |
| Silver | Validated PostgreSQL tables, bad rows set aside with a reason |
| Gold | SQL views: hit labels and metrics |
| Delivery | Metabase dashboard, report, presentation |

Database tables: `artist`, `artist_alias`, `song`, `featuring`, `snapshot`.

## Method

- **Hit:** views at least 2x the median of the same artist's **other** songs released within one year before or after.
- At least 5 comparison songs are required. Otherwise the song gets no label.
- **Primary metric:** total views. **Supplementary:** views per month, views relative to the artist's other songs, growth between readings.
- **Robustness:** results are repeated at 1.5x and 3x, and without the largest hit.
- A finding is called supported only if each group has at least 30 songs, hit shares differ by at least 10 points and the direction holds in every check.

## Stack

Python 3.11, pandas, Jupyter, PostgreSQL, SQL, Metabase, Git

## Repository structure

```
data/raw/          CSV files and manifest (not published)
data/sample/       made-up rows for testing the setup
data/quarantine/   rejected rows
notebooks/         01_eda.ipynb
src/whyithits/     validation and loading
sql/               schema, views, queries
docs/              data dictionary, ERD, exclusions, sources, quality report, journal
reports/           final report, presentation, demo
```

## Limits

- Older songs have had longer to collect views.
- The sample is small and the artists were chosen by hand. With 100 songs, release day and month groups will likely be too small to conclude.
- Views can be inflated and ignore other platforms.
- A pattern in the data does not prove a cause.
