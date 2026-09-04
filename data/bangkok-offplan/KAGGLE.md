# Publishing this folder to Kaggle

`dataset-metadata.json` here is the manifest Kaggle's CLI reads, so
publishing is one command against this folder — no web form, no
copy-pasting the description.

## One-time setup

1. Create the Kaggle account (Google sign-in is fine) and complete phone
   verification — Kaggle requires it before an account may publish
   datasets.
2. Account → Settings → API → **Create New Token**. Save the downloaded
   `kaggle.json` to `~/.kaggle/kaggle.json` and `chmod 600` it.
3. `pip install kaggle`
4. Replace `KAGGLE_USERNAME` in `dataset-metadata.json` with the actual
   username. The `id` must be `<username>/<slug>` or the upload is
   rejected.

## First publish

```sh
kaggle datasets create -p data/bangkok-offplan --dir-mode zip
```

## Refreshing after a new snapshot

Re-download the CSVs from the live site, then push a new version:

```sh
for f in districts developers completion-wave rail-lines \
         city-plan-zoning eia-pipeline flood-points walkable-amenities; do
  curl -sSfo "data/bangkok-offplan/$f.csv" "https://baanscope.com/data/$f.csv"
done
kaggle datasets version -p data/bangkok-offplan -m "Snapshot YYYY-MM-DD"
```

Update the figures in the metadata description when they drift — project
and unit counts are quoted in it. The live numbers are on
<https://baanscope.com/data>.

## After it's live

Kaggle ranks datasets partly on *usability*, and a dataset with an
attached notebook ranks better than a bare file drop. Publish a short
Kaggle notebook that loads `districts.csv` and plots the price-per-m²
spread across districts — it takes ten minutes and gives the dataset a
second surface that links back.

Two caveats worth knowing:

- Kaggle validates `keywords` against its own tag vocabulary. If the
  upload is rejected over a tag, drop the offending one rather than
  inventing a replacement — tags are cosmetic, the description is what
  gets read.
- The files here are a **snapshot**, not a feed. Say so in any notebook
  built on them, and point at the live URLs for anyone who needs current
  numbers.
