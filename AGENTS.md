# Rules for AI coding assistants

These rules apply to any AI tool that suggests or edits code in this repo.

1. Every SQL query starts with a grain comment, e.g. `-- grain: one row per user per day`.
2. Every new function comes with a test in `tests/`.
3. Never read, print or write `.env` or any secret. Setting names live in `.env.example`.
4. Explain every change: what changed, why, and how to check it.
5. Raw data in `lake/bronze` is never edited. Fixes happen in Silver or Gold.