# nexupira-open-places

A monthly extract of [Overture Maps](https://overturemaps.org/) Places for Taiwan, Japan, the United Kingdom and the United States.

## What is in this repository

- Only public business listings taken from the Overture Maps Places theme.
- No user, customer or account data, and no credentials. The extract reads Overture's public release and nothing else.

## Fields

Each line of a data file is one place:

| Field | Description |
|---|---|
| `id` | Overture place ID |
| `name` | Primary name |
| `category` | Overture basic category |
| `website` | First listed website |
| `city` | Locality from the first listed address |
| `region` | Region from the first listed address |
| `confidence` | Overture confidence score, rounded to two decimals |

Only places that are open, have a name and a website, have a confidence of at least 0.7, and sit in the market's country are kept.

## Releases

- One GitHub release per market, tagged `<overture-release>-<market>` (for example `2026-11-18.0-tw`).
- Each release has one `<category>.ndjson.gz` file per category, plus the licence files.
- `latest.json` names the current Overture release and lists the number of places per market and category.
- A GitHub Actions workflow (`.github/workflows/monthly.yml`) runs on the 25th of each month. Only the two newest extracts are kept.

To build an extract locally:

```sh
pip install -r requirements.txt
python extract.py --out site
```

## Licences

- Code: MIT (`LICENSE`).
- Data: CDLA-Permissive-2.0, Apache-2.0 (see `NOTICE`) and CC0-1.0. Attribution and changes: `LICENSE-DATA.md`. Every release carries these files.

## Corrections

The data comes from Overture Maps. To correct or remove a listing at its source, see [Overture's documentation](https://docs.overturemaps.org/). For questions about this extract, contact support@nexupira.com.
