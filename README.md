# Data Quality and Reconciliation Framework

Reusable framework pattern applied across production pipelines, so bad data is caught at load time with evidence, not discovered by the executive reading the dashboard.

## Problem

Pipelines drift quietly: formats change, duplicates slip in, totals stop matching. Without gates, the first person to notice is the one making a decision on the number.

## Approach

- **Validation gates with explicit rejection reasons:** every rule failure is classified and countable, never a silent drop.
- **Quarantine instead of silent drops:** rejected rows land in a quarantine table with the reason attached, ready for the source team to fix.
- **Cross-source matching with full classification:** matched, mismatched, only in source A, only in source B, each category counted against control totals.
- **Reconciliation before publish:** gold data is published only after checks pass. Bronze always equals valid plus quarantine, and gold totals match silver on row count and amount.

## Result

Bad data becomes a countable, owned problem at load time, and published numbers carry evidence that they reconcile with their sources.

## Stack

SQL · Python · Databricks · Unity Catalog

---

**Author:** Claudio Henrique Cipriano da Silva, Data & BI Analyst. More case studies in my [portfolio](https://henriquegamestube-arch.github.io/myportifolio/) · [LinkedIn](https://www.linkedin.com/in/claudio-henrique-dev/) · henrique_dourado@outlook.com.br
