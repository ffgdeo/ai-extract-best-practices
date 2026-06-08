# Best Practices for `ai_extract` on Databricks

A **runnable** Databricks notebook covering best practices for the `ai_extract()` SQL function — schema design, instructions, confidence scores, citations, composition patterns, and production tips.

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

## Running it

Import the notebook into a Databricks workspace and attach it to a **SQL warehouse** (or a cluster) with AI Functions available and `ai_extract` v2.1 enabled in your region. Run top-to-bottom.

The notebook is self-contained: a setup cell creates session-scoped temporary views with sample text, so every `%sql` cell that isn't explicitly marked as a *template* runs without any external tables or files. Cells marked **Template** require your own PDFs/volumes — update the paths before running.

## License

MIT
