# Codebook

## venue_country_shares.csv
| Column | Meaning |
|---|---|
| venue, venue_full, field | Publication venue and its technology field |
| period | `early` (2020 or nearest) or `recent` (2026; 2027 for ISSCC) |
| year | Cohort year |
| country | Country of work |
| authors | Sampled authors working in that country |
| coded | Sampled authors whose work country could be coded (the denominator, n) |
| share | authors / coded, in percent |

## moves_out_of_us_2020_cohorts.csv
Authors in the early cohorts who worked in the US and later moved abroad, verified from ORCID records, profiles or papers.
| Column | Meaning |
|---|---|
| venue | Venue of the author's early-cohort paper |
| route | `US grad degree` or `US work, no US grad degree` |
| destination_country | Country they moved to |
| destination_group | Grouping used in the Sankey chart |
| researchers | Count |

## sed_doctorates_2014_2024.csv
National Science Foundation, National Center for Science and Engineering Statistics, Survey of Earned Doctorates, Table 1-7. Counts by field and citizenship (US citizens and permanent residents; temporary visa holders). On the site: chips = electrical and computer engineering plus materials and mining engineering; quantum = physics (no quantum field exists); biotech = biochemistry and biophysics, molecular biology, genetics and genomics, bioengineering and biomedical engineering.

## coded_authors_deidentified.csv
| Column | Meaning |
|---|---|
| row_id | Arbitrary row number |
| venue, field, cohort | Where and when the author published |
| stratum | `random sample` or `last author` |
| work_country | Country of work in the cohort year (employer location; company headquarters for firms) |
| undergrad_country, grad_country | Country of degree, where found |
| grad_type | Graduate degree level, where found |
| sector | Academic or industry, where coded (ISSCC 2027, QIP 2026) |
| latest_country | Latest known work country (early cohorts only) |
| coding_confidence | Coder's confidence, where recorded |

Blank means not found. Country spellings follow the original coding (for example `USA`, `Korea`).
