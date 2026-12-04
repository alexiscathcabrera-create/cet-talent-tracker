# The Future of America's Science and Technology Talent

An exploratory tracker of research talent in three critical and emerging technology fields: semiconductors, quantum computing and biotechnology. It asks how well positioned the United States is to develop, attract and retain the talent these fields need.

**Live site:** https://alexiscathcabrera-create.github.io/cet-talent-tracker/ (once GitHub Pages is turned on)

## What's here

| Path | What it is |
|---|---|
| `index.html` | The whole site in one file. Charts are drawn in the browser from data embedded in the page. |
| `data/venue_country_shares.csv` | Share of sampled authors working in each country, by venue and cohort (the first findings chart and the field cards). |
| `data/moves_out_of_us_2020_cohorts.csv` | Verified moves out of the US among 2020-cohort authors, by route and destination (the Sankey chart). 133 researchers. |
| `data/sed_doctorates_2014_2024.csv` | US doctorates awarded 2014 to 2024 by field and citizenship, from the National Science Foundation's Survey of Earned Doctorates, Table 1-7 (the domestic pipeline chart). |
| `data/coded_authors_deidentified.csv` | One row per coded author (4,950 rows). Names, ORCID and OpenAlex IDs, institutions and free-text notes are removed. |
| `data/README.md` | Codebook for every file. |

## Method in brief

Following the approach of [MacroPolo's Global AI Talent Tracker](https://macropolo.org/digital-projects/the-global-ai-talent-tracker/), we sampled about 300 random authors per venue and cohort, plus last authors, from two leading venues per field:

- **Semiconductors:** International Solid-State Circuits Conference (ISSCC), International Electron Devices Meeting (IEDM)
- **Quantum:** Quantum Information Processing conference (QIP), *PRX Quantum* hardware papers
- **Biotech:** *ACS Synthetic Biology* (American Chemical Society), *Molecular Therapy*

For each author we coded the country of their undergraduate and graduate degrees and their country of work (employer location, or headquarters for companies). Unknowns are left out of shares. Early cohorts are 2020 or the nearest available year; recent cohorts are 2026 (2027 for ISSCC).

The domestic pipeline projection after 2024 is illustrative, not a forecast. See the "How the projection works" note on the site.

## Limits

- Two venues per field are not a census of each field's research talent.
- Full education histories were hard to find for authors without English-language profiles, which may bias results toward US representation.
- Comparison periods are not perfectly aligned across venues.
- Publishing at leading venues is a proxy for frontier talent, and other factors (publication practices, funding) can move shares.

## Data sources

Conference programs and journal records; [OpenAlex](https://openalex.org); [ORCID](https://orcid.org); National Science Foundation, [Survey of Earned Doctorates](https://ncses.nsf.gov/surveys/earned-doctorates); Stanford HAI and Hoover Institution, *2026 US Talent Report*; National Assessment of Educational Progress (NAEP).

## Credits

Research, analysis and site built by Alexis with [Claude](https://claude.ai), an AI model by Anthropic.
