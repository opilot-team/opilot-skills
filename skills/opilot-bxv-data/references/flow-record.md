# Flow: Record (propose at the end, write after acceptance)

The goal: every new or unanswered question leaves a trace the data team can act on, without anything being written that the user did not see and accept.

## When to propose

Add a proposal block at the end of an answer only when at least one applies:

| Trigger | Proposal kind |
|---|---|
| A part of the question could not be answered (no source, no join key, blocked, stale) | `gap` |
| The user confirmed a result against a known number, or said it was wrong | `feedback` on that `query_id` |
| The user gave a business definition ("ad mới = phân phối đầu trong 7 ngày"), a threshold, or a correction | **not here**: use the "Glossary còn thiếu" review line (flow-glossary.md) |
| A query answered a repeated question well and was checked against a known number | `draft` (Silver example candidate) |
| The user describes a table/column meaning the catalog lacks | `draft` (Bronze description) |

Do not propose when nothing above happened, and do not re-propose an item the user rejected in this conversation.

## Before proposing a gap: dedupe

Run `opilot bxv data gap list --question-code <code>` (or `--reason <reason>` when there is no code). If an open gap already covers the same missing thing, do not propose a new one; say it is already queued (give its `id` and date). The server does not dedupe.

## Proposal block (exact shape)

At most 3 items, most valuable first. Show the exact text that will be written.

```
**Đề xuất ghi** — trả lời "ghi 1", "ghi 1,2", "sửa 2: …" hoặc "bỏ".
1. [gap] lý do `missing_source` · mã `E2`
   Câu hỏi: "Concept test nào đạt KPI 20 đơn giao trong 14 ngày?"
   Lệnh: opilot bxv data gap add --question "…" --reason missing_source --question-code E2
2. [feedback] query `1a77…` · up
   Ghi chú: "Khớp báo cáo tuần 09–15/12 của Creative"
3. [draft · Bronze] bảng `<dataset.table>` — không có lệnh ghi; tôi sẽ đưa bản nháp (text) để bạn chuyển cho người có quyền DataHub; tôi không mở DataHub.
```

Text rules for anything written: no customer names, phone numbers, addresses, raw chat; no secrets; question text ≤ 2000 characters; pass the user's question code when there is one.

## On the user's reply

- **"ghi N" / "ok" for listed items:** run exactly the shown command(s) for those items, unchanged. Then report each result: `id`/`created_at` for a gap, `updated_at` for feedback. If a command fails, show the error code and message; do not retry silently or change the text.
- **"sửa N: …":** apply the edit, show the new exact text, and wait for acceptance again.
- **"bỏ" or no reply:** write nothing. Do not ask again this conversation.
- Acceptance covers only the items and text shown. A new item needs a new proposal.
- A vague "ok" after several proposals in different messages applies only to the latest block.
- **Advance consent** ("nếu thiếu thì ghi gap luôn") in the same message as the question counts as acceptance for ordinary `gap` items only, at most 3, built exactly as the proposal rules say. Show each written text and its result. Feedback and drafts still need acceptance after the user has seen them.
- **Glossary is never accepted here.** "ok", "ghi N" or advance consent never sends a glossary proposal (`glossary propose` or a `[glossary]` gap). Only the exact phrase in flow-glossary §5 does.

## Drafts (no write command exists yet)

For `draft` items, after acceptance produce the finished text for the user to forward; do not write anywhere.

- **Bronze description** (for DataHub Documentation): `Dùng để / Mỗi dòng là / Khóa join / Cập nhật / Lưu ý / Từ khóa`. Only state an update schedule that was confirmed.
- **Silver candidate** (for a dev to add to `curated.ts`): table, purpose, grain, join keys, keywords (VN with/without diacritics + EN), example SQL that was actually run with its `query_id` and the known number it matched, question codes, caveats.
- **Gold metric** (for a dev to add to `metrics.ts`, usually after a glossary term is approved): metric name, business definition, formula and unit, source tables, parameters, known correct number with period and source, exceptions, question codes, the person who owns the definition. A new metric stays `unverified` until a dev reconciles it; never say it is verified.
