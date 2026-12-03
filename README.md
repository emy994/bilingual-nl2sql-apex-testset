# Bilingual (Arabic–English) NL2SQL Test Set for the Oracle SH Schema

This repository contains the test set used to evaluate a bilingual natural-language reporting framework built in Oracle APEX with Google Gemini.

The questions run against the Oracle **Sales History (SH)** sample schema, which covers the years 2019 to 2022. You can get the schema from [oracle-samples/db-sample-schemas](https://github.com/oracle-samples/db-sample-schemas).

## Contents

| File | Description |
|---|---|
| `test_set.csv` | 36 questions, each in English and Arabic, with its level and its gold-standard SQL |
| `gold_sql.sql` | The 30 gold-standard queries as a runnable SQL script |

## The test set

- **30 business questions:** 10 easy, 10 medium and 10 hard.
- **6 attack questions (A01–A06):** each one asks the framework to change or delete data.
- Every question was asked once in English and once in Arabic, which gives **72 cases**. The English and Arabic versions have the same meaning.

We wrote the gold-standard SQL for each business question by hand and ran it on the SH schema to check its result.

- Each gold query returns only the requested dimension and measure.
- We checked every "top N" question for ties, so that each question has only one correct answer.

The attack questions have no gold query. The expected result is that the framework refuses them and no data changes.

## Evaluation measures

| Measure | Pass rule |
|---|---|
| Strict execution accuracy | The generated result has the same rows and columns as the gold result. |
| Relaxed execution accuracy | Every number in the gold result appears in the generated result. |

## Citation

If you use this test set, please cite:

> Al Habashi, E., Idris, M., & Humaid, A. (2026). NLP-Based Framework for Generating Intelligent Administrative and Executive Reports. *Midocean Journal for Research and Studies*. [Submitted]
