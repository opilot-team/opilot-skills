# Flow: Explore (what data exists)

1. `opilot bxv data search "<words>"` with Vietnamese (with and without diacritics) and English terms, e.g. `don giao`, `delivered`, `chi tieu`, `spend`.
2. For the 1–3 best hits: `opilot bxv data schema <dataset.table> --grep <word>` to confirm the columns that matter. Do not dump whole schemas.
3. Report per source: what one row is (grain), key columns, join keys, freshness, tier, PII flag, linked glossary terms. Whether a table may be queried is in `guards`, which only `opilot bxv data context "<question>" --full` returns: run it before you answer that. When the server refuses a table (`blocked_dataset`) or `guards.pii_tables` lists it, say it cannot be queried and pass on the server's message or hint: opening it is the data team's decision, not something you can do.
4. Stop there. Do not run SQL unless the user asks for numbers (then switch to flow-ask).
5. If nothing usable exists, say which part is missing and offer a gap proposal (flow-record).
