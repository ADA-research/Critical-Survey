# Large Language Models for Code Generation – A Critical Survey

This repository contains the data for the survey *Large Language Models for Code Generation – A Critical Survey* by Henning Duwe, Yannik Trinn and Holger H. Hoos.

## `papers_raw.csv`

The 19,430 papers found through Google Scholar alerts for "Large Language Model Code" and "ChatGPT Code" between April 2023 and August 2026, before screening.

| Column | Description |
|---|---|
| `title` | Title of the paper |
| `details` | Authors, venue and year as given in the alert; may be abbreviated |
| `paper_url` | Link given in the alert |

## `primary_studies.csv`

The 245 primary studies included in the survey. They were identified through the alerts and the review of the papers found this way.

| Column | Description |
|---|---|
| `ID` | Running number (not the reference number in the paper) |
| `Authors` | Authors, separated by semicolons |
| `Title`, `Year` | Title and year of publication |
| `Publication type` | Journal article, conference or workshop paper, preprint, or technical report |
| `Venue`, `Volume`, `Issue`, `Pages or article number`, `Publisher` | Further bibliographic details, where available |
| `Taxonomy category` | Category in the survey's taxonomy, e.g. `Evaluation > Metrics`; multiple categories are separated by semicolons |