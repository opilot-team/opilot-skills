# Flow: Review (gaps, coverage, glossary approval)

For the people who maintain BXV context: the data team and anyone reviewing glossary or metric proposals.

## Gaps and coverage

1. `opilot bxv data gap list --limit 200` (or filter by `--reason` / `--question-code`).
2. Group by question code (no code: "chưa có mã"), then by reason. Count duplicates of the same missing thing.
3. Mark repeated gaps as known blockers and the rest as new. Re-check each blocker live (`search`, `schema`, `context "<question>" --full`) before saying it is still missing.
4. Suggest the next action per group, most-asked first:
   - `missing_source` → a new table or view, or a DataHub description if the table exists but was not found.
   - `missing_join_key` → a mapping table or a Silver example with the join.
   - `missing_permission` → the data team opens the table (pass on the server's message, which names the DataHub tag when that is what is missing), or publishes a masked view for personal data.
   - `stale_data` → pipeline issue, not a context issue.
   - `[glossary]` entries (fallback mode) → the glossary section below.
   Repeated well-rated queries (`feedback up`) for the same question are Silver candidates.
5. Read only. No command closes or merges gaps; say which ones the data team should close.

## Glossary proposals (review)

Any user with BXV data access may review; the server records who approved, rejected or deprecated. A 403 means the person has no BXV data access: say so and stop.

1. **List.** `glossary list --status submitted` (glossary mode). Group by slug.
2. **Show each one.** `glossary show <id>`. Present:
   - the payload;
   - the diff against the published version;
   - conflicts against `term search`, `metric list` and other open proposals;
   - how many gaps or questions asked for it;
   - the `payload_hash`.
   End with the exact phrases the reviewer can type:
   ```
   Duyệt: "duyệt glossary: ad-thang v2"
   Từ chối: "từ chối glossary: ad-thang v2 — <lý do hoặc cần sửa gì>"
   ```
3. **Act only on an exact phrase** whose slug and version match the proposal shown last. "ok", "duyệt hết", or a phrase for a proposal you did not show this turn → show it first, then wait.
   | Phrase | Command |
   |---|---|
   | `duyệt glossary: <slug> v<N>` | `glossary approve <id> --hash <payload_hash shown in step 2>` |
   | `từ chối glossary: <slug> v<N> — <reason>` | `glossary reject <id> --note "<reason>"` |
   | `ngừng dùng glossary: <slug> v<N>` | `glossary deprecate <slug>` |
   To deprecate, show the published version first, not a submitted one: `glossary list --status published --slug <slug>`, `glossary show <id>`, then offer the phrase with that version. The command takes only the slug and closes whatever version is published at that moment, so run that `glossary list` again right before every run, retries included. If the id changed, stop and ask for a new phrase.
   One phrase runs one command for one proposal. To go back to an older version, the user proposes that version's payload again (flow-glossary); there is no revert command.
4. **Report.** Show the result status. After `published`, run `term get <slug>` and show that the term is live. `hash_mismatch` → back to step 2.
5. **Next steps to suggest after publishing**:
   - a term with a reusable formula becomes a metric draft (flow-metric.md);
   - list the fallback `[glossary]` gaps the data team can now close.

**Fallback mode** (no `glossary` command): list `[glossary]` gaps, show each with the conflict check, and on `duyệt glossary: <slug>` produce a publish-ready entry with no write:
- slug, name, definition, parameters with units;
- columns to link, related terms;
- the `datahub-business-glossary` YAML entry under node `bxv.term`, with `id: bxv.term.<slug>`.
The entry is for whoever holds DataHub access to apply.

## Metric proposals (review)

Who may review, the exact-phrase rule and the one-phrase-one-command rule are the same as for glossary above. What differs:

1. **List and show.** `metric proposals --status submitted`, then `metric show <id>`. Present the full SQL, parameters, what one row is, synonyms, caveats, `verification` (or "chưa đối chiếu"), the diff against `published`, and the `payload_hash`.
   - `published` null: nothing is in use yet. `published.version` null: approving replaces the formula in the server's code, which everyone runs today. Say so.
   - Point out any synonym that also fits other questions ("đơn", "chi phí"): the metric would show up in all of them.
   - Offer to run the proposed SQL and the version in use for the same period, so the reviewer sees both numbers before deciding.
2. **Phrases:**
   | Phrase | Command |
   |---|---|
   | `duyệt metric: <name> v<N>` | `metric approve <id> --hash <payload_hash shown in step 1>` |
   | `từ chối metric: <name> v<N> — <reason>` | `metric reject <id> --note "<reason>"` |
   | `ngừng dùng metric: <name> v<N>` | `metric deprecate <name>` |
   Before deprecating, show the published version (`metric proposals --status published --name <name>`, `metric show <id>`) and say that questions stop getting this version's number. Run that list again right before the command; if the id changed, ask for a new phrase. Afterwards run `metric list` and report what is left: the formula in the server's code, or no metric.
3. **Report.** After `published`, run `metric run <name> --dry-run` with its required parameters: `metric.version` is the new version and `warnings` is empty.
