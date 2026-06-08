# Best Practices for `ai_extract` on Databricks

A reference guide (Databricks notebook) covering best practices for the `ai_extract()` SQL function — schema design, instructions, confidence scores, citations, composition patterns, and production tips.

## What's inside

`ai_extract_best_practices.ipynb` walks through:

1. Use version 2.1
2. Schema design (simple → advanced → nested) — your most important lever
3. The `instructions` option for global context
4. Confidence scores for quality control / human-in-the-loop routing
5. Citations for traceability (span + bbox)
6. Iterating with the Information Extraction UI
7. Production & performance best practices
8. Composition patterns (`ai_parse_document` → `ai_extract`)
9. Summary cheat sheet & anti-patterns

## Using it

Import the notebook into a Databricks workspace to read through the guidance. The SQL snippets are illustrative examples you can copy into a SQL warehouse (with AI Functions and `ai_extract` v2.1 available in your region) and adapt to your own documents, tables, and volumes.

## License

MIT
