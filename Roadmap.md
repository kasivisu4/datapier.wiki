# Roadmap

Each area is a milestone; each step is an issue with its own checklist. Within a milestone, a step needs only the ones before it. The design behind the data-source work is in [docs/data-sources-plan.md](https://github.com/kasivisu4/datapier/blob/main/docs/data-sources-plan.md) and [docs/data-sources-sessions.md](https://github.com/kasivisu4/datapier/blob/main/docs/data-sources-sessions.md).

## Hugging Face datasets ✓ done

Open a public dataset from its page, pick a part, load up to a row limit. → [milestone](https://github.com/kasivisu4/datapier/milestone/1)

- ✓ [H1 · Open a Hugging Face dataset from its page](https://github.com/kasivisu4/datapier/issues/2)
- ✓ [H2 · Example datasets on the start screen](https://github.com/kasivisu4/datapier/issues/3)

## Problem reports

Capture chat input, errors and every other event in the Log, and let a person download or upload a report (Log, chat, dashboard, environment, optionally the data) so a problem can be traced back. The Log is the single record; a report is built only when asked. Only signed-in people can upload; anyone can download. → [milestone](https://github.com/kasivisu4/datapier/milestone/4)

- [R1 · Capture chat input, errors and the session in the Log](https://github.com/kasivisu4/datapier/issues/23)
- [R2 · Build a problem report, and download it](https://github.com/kasivisu4/datapier/issues/24)
- [R3 · Upload a report for review, and pull it down to trace it](https://github.com/kasivisu4/datapier/issues/25)

## ClickHouse

Connect to ClickHouse: copy a query's result into the browser, then Live datasets that query ClickHouse directly, read-only. → [milestone](https://github.com/kasivisu4/datapier/milestone/2)

- [C1 · Does Live work against ClickHouse? (findings only)](https://github.com/kasivisu4/datapier/issues/4)
- [C2 · ClickHouse connection, and copying a query into the browser](https://github.com/kasivisu4/datapier/issues/5)
- [C3 · Live datasets](https://github.com/kasivisu4/datapier/issues/6)
- [C4 · Sharing and agents on Live datasets](https://github.com/kasivisu4/datapier/issues/7)

## AI models on your data

Run a model over a text column to add an answer and a confidence column, in the browser. A person checks about 20 answers, and every chart that uses the column says how well it agreed. → [milestone](https://github.com/kasivisu4/datapier/milestone/3)

- [E1 · Room for new columns](https://github.com/kasivisu4/datapier/issues/8)
- [E2 · First model runner: sort into categories, find personal data](https://github.com/kasivisu4/datapier/issues/9)
- [E3 · Check a model's answers, and say so on charts](https://github.com/kasivisu4/datapier/issues/10)
- [E4 · Bank presets in the lending pack](https://github.com/kasivisu4/datapier/issues/11)

## Later

Agreed ideas, not scheduled ([label `later`](https://github.com/kasivisu4/datapier/issues?q=is%3Aopen+label%3Alater)):

- [Search Hugging Face; private and gated datasets with your own token](https://github.com/kasivisu4/datapier/issues/12)
- [Rewrite DataPier's own SQL so more works on Live datasets](https://github.com/kasivisu4/datapier/issues/13)
- [Write Enrichment results back to ClickHouse](https://github.com/kasivisu4/datapier/issues/14)
- [An "unusual transaction" score, and predicting one column from the others](https://github.com/kasivisu4/datapier/issues/15)
- [Run Enrichment on Hugging Face's servers](https://github.com/kasivisu4/datapier/issues/16)

## Testing follow-ups

- [A feature file for selecting on the dashboard](https://github.com/kasivisu4/datapier/issues/17)
- [Test a list chart in the chart matrix and the editor journey](https://github.com/kasivisu4/datapier/issues/18)
