# Flow: Ask (numbers)

1. **Scope.** Turn the question into: metric, date range (Vietnam time; "hôm qua" = yesterday in Asia/Ho_Chi_Minh), entities, filters, comparison. Separate the reporting date from the latest loaded date. List the business words that change the number (a spend threshold, what counts as a "new ad", created vs delivered orders).
2. **Context.** Run `opilot bxv data context "<question>"` (JSON), the question worded as in flow-memory §2. With `recommended_tier: memory`, continue in flow-memory §3–4. Otherwise read every field listed in cli.md "Context fields", and `memories` if there is one: reported ways to warn about (flow-memory §8):
   - `terms` and `missing_terms` → resolve each business word with flow-glossary §1. Ask the user only for words still unresolved (flow-glossary §2); keep discovering while you wait.
   - `selected_sources` → candidates with columns, grain and join keys. A part of the question missing from `intents` still needs a source: `search` for it.
   - `guards` → what you may query. Plan only with sources the guards allow; any other source is a gap, not a plan.
   - `gaps` → carry into the answer and the Record proposal.
   Done when every business word has a definition source (term, metric, or the user's answer) and every intent has an allowed source or a named gap.
3. **Plan.** Run `schema` on the 1–3 chosen sources. Read columns, grain, key types, `view_sql`, `freshness`, `upstream` and `example_sql` where returned. For each result fix: source, aggregation (numerator/denominator), join grain, freshness check. Aggregate each side to the shared join grain before joining; normalise key types (string vs integer IDs) first. Share the plan briefly for multi-part questions.
4. **Retrieve.** Matching Gold metric → when saved ways apply and the metric is allowed, flow-memory §5 instead of a dry run; otherwise `metric run` (dry run first). Otherwise a bounded `SELECT` with date filters and only needed columns → `query --dry-run` → same SQL and `--max-bytes` for real. Prefer several small aggregates over raw rows. Check coverage in the result: latest date, row counts, share of keys that joined, units and currency.
5. **Answer.** Lead with the answer; then period, units, scope; cite tier, table or metric names and each `query_id`; list each definition used and its source:
   - `glossary <slug> v<N>`;
   - `metric <name> v<N>` from the result's `metric` (no version while it is in the server's code; provisional if `unverified`);
   - "tham số bạn xác nhận, chỉ cho câu này".
   List what is not verified (unverified metric, missing mapping, blocked source, stale date, `catalog_stale`, and every `metric_…` warning with what cli.md says it means). At most 20 ordered rows plus totals; say when it is top-N.
6. **Then Record.** Any gap or result worth rating → proposal block from flow-record.md. Any definition that came from the user or an assumption → the "Glossary còn thiếu" line from flow-glossary §3, separate from the proposal block. Otherwise add nothing. After a save or a saved way, the answer ends with the last line of flow-memory §7.
