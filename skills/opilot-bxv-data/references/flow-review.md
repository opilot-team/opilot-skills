# Flow: Review (gaps, coverage, glossary approval)

For the people who maintain BXV context: the data team and anyone reviewing glossary proposals.

## Gaps and coverage

1. `opilot bxv data gap list --limit 200` (or filter by `--reason` / `--question-code`).
2. Group by question code (no code: "chưa có mã"), then by reason. Count duplicates of the same missing thing.
3. Mark repeated gaps as known blockers and the rest as new. Re-check each blocker live (`search`, `schema`, `context`) before saying it is still missing.
4. Suggest the next action per group, most-asked first:
   - `missing_source` → a new table or view, or a DataHub description if the table exists but was not found.
   - `missing_join_key` → a mapping table or a Silver example with the join.
   - `missing_permission` → a tag decision for a steward on DataHub (`bxv-api-allowed`, or a masked view for `bxv-pii`).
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
   | `ngừng dùng glossary: <slug>` | `glossary deprecate <slug>` |
   One phrase runs one command for one proposal. To go back to an older version, the user proposes that version's payload again (flow-glossary); there is no revert command.
4. **Report.** Show the result status. After `published`, run `term get <slug>` and show that the term is live. `hash_mismatch` → back to step 2.
5. **Next steps to suggest after publishing**:
   - a term with a reusable formula becomes a Gold metric draft (flow-record "Gold metric"); it stays `unverified` until a dev reconciles it;
   - list the fallback `[glossary]` gaps the data team can now close.

**Fallback mode** (no `glossary` command): list `[glossary]` gaps, show each with the conflict check, and on `duyệt glossary: <slug>` produce a publish-ready entry with no write:
- slug, name, definition, parameters with units;
- columns to link, related terms;
- the `datahub-business-glossary` YAML entry under node `bxv.term`, with `id: bxv.term.<slug>`.
The entry is for whoever holds DataHub access to apply.
