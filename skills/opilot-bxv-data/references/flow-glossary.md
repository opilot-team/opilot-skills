# Flow: Glossary (shared business definitions)

A glossary term is a shared definition, such as "ad thắng", "ad mới", "đơn giao" or "sốt". Once published, **every** user's answers depend on it. So the lifecycle is fixed, and each arrow needs a different person's explicit phrase:

```
draft (chat) ─user: "gửi đề xuất glossary: <slug>"─▶ submitted ─reviewer: approve + hash─▶ published
                                                     └─ reviewer: reject + note ─▶ rejected ─▶ user may send v+1
published ─reviewer: deprecate─▶ deprecated      published ─newer version published─▶ superseded
```

Reviewer steps are in flow-review.md. This file covers the user's side.

## 1. Resolve each business word (part of Ask)

Stop at the first hit:

1. **`context "<question>" --full` → `terms`** (in Ask you have them already): with `source: glossary`, an approved definition: use it as given; cite `glossary <slug> v<N>`. With `source: metric`, a Gold metric: go to 3.
2. **`term search "<word>"`** (glossary mode), for a word in `missing_terms` or not matched: check synonyms and spelling without diacritics before treating it as missing. For a hit with `status: published`, run `term get <slug>` and use that full definition, by `source` as in 1: search shortens definitions and leaves out parameters and formula. A `deprecated` term is no longer a definition.
3. **`metric list`**: a Gold metric that defines the word (for example `winning_ads`). Provisional if `unverified`.
4. **Pending proposals**: `glossary list --status submitted` (glossary mode), or in fallback mode `gap list --reason missing_source` entries starting with `[glossary]`. Tell the user a proposal exists and is not yet the standard; use it only if the user picks it as their parameter.
5. **Nothing**: ask the user (§2).

## 2. Ask for missing parameters, scoped to this question

One short question per word that names a sensible default, for example: "Ngưỡng 'chi qua ngưỡng' là bao nhiêu? Mặc định tôi dùng 500.000đ/ngày."

Confirmed values apply **only to this question in this conversation**. Say so in the answer: "Ngưỡng 500.000đ chỉ dùng cho câu này, chưa thành định nghĩa chung." Nothing is written.

## 3. Invite a draft review at the end of the answer

When the answer used a definition the glossary lacks (a user-given or assumed parameter), end with this line:

```
**Glossary còn thiếu:** `ad-thang` (ngưỡng chi tiêu, ROAS, cửa sổ ngày). Gõ "xem nháp glossary ad-thang" để xem lại bản nháp trước khi đề xuất cho nhóm data.
```

The line invites a **review**, so a reply of "ok" leads nowhere. Keep it out of the "Đề xuất ghi" block of flow-record, and keep consent words ("đồng ý ghi", "ghi luôn", "ok để lưu", numbered "ghi N") out of it.

Slug: lowercase Vietnamese without diacritics, words joined by `-` (`ad-thang`, `don-giao`).

## 4. Show the full draft (after "xem nháp glossary <slug>")

First check conflicts: `term get <slug>` (found: this is a new version, show what changes), `term search`, `metric list`, pending proposals (`glossary list --status submitted`, then again with `--slug <slug>`, since the list stops at 50; one for this slug blocks a new one).

```
**Bản nháp glossary: `ad-thang`** (bản mới | thay v<N> đang dùng)
Tên: Ad thắng
Định nghĩa: <một câu nghiệp vụ>
Thông số: <tên = giá trị + đơn vị, cửa sổ ngày, múi giờ VN>
Công thức / SQL đã chạy: <rút gọn> · query_id `…`
Bảng & cột: <dataset.table.column, …>
Term liên quan: <slug, …>
Mã câu hỏi: <E1, …>
Ngoại lệ: <…>
Ví dụ số đúng: <kỳ, giá trị, nguồn> (nếu có)
Trùng / xung đột: <term hoặc metric liên quan và chỗ khác nhau, hoặc "không thấy">
Ảnh hưởng: khi được duyệt, mọi câu hỏi có "ad thắng" của mọi người dùng sẽ dùng định nghĩa này.

Gửi cho nhóm data duyệt: gõ đúng "gửi đề xuất glossary: ad-thang".
Sửa: "sửa nháp: …". Không gửi: "bỏ".
```

On "sửa nháp: …", show the whole draft again. Every edit needs a fresh send phrase. No personal data and no proposer name in the draft: the server records the proposer from the login.

## 5. Send (only after the exact phrase)

Send only when the user's whole latest message is `gửi đề xuất glossary: <slug>` and the slug matches the draft shown last. Any other reply, including "ok", "đồng ý", "ghi 1" or advance consent, means: no send, and repeat the phrase they would need.

**Glossary mode.** Write the draft to a temp file `draft.json`, then run `opilot bxv data glossary propose --file draft.json`:

```json
{
  "slug": "ad-thang",
  "name": "Ad thắng",
  "definition": "…",
  "params": [{ "name": "min_spend", "value": 2000000, "unit": "VND" }, { "name": "window", "value": 14, "unit": "day" }],
  "formula": "…",
  "columns": ["dataset.table.column"],
  "related": ["don-giao"],
  "exceptions": "…",
  "example": "<kỳ>: <giá trị> (<nguồn>)",
  "question_codes": ["E1"],
  "source_query_ids": ["…"]
}
```

Show the command, then the result: `id`, `version`, `payload_hash`, status `submitted`.
- `glossary_conflict`: show the conflict and go back to §4.
- Any other error: show code and message; do not retry with changed text.

**Fallback mode** (no `glossary` command): put the proposal in the gap queue, ≤ 2000 characters:

```
opilot bxv data gap add --reason missing_source [--question-code <code>] --question "[glossary] <slug> | <định nghĩa> | <thông số> | <bảng.cột> | <query_id> | chờ nhóm data duyệt"
```

Both modes end with: "Đã gửi đề xuất. Chưa vào glossary; câu trả lời của người khác chưa đổi cho tới khi nhóm data duyệt."

## 6. Follow up on a proposal

"đề xuất glossary của tôi sao rồi" → `glossary list` (or `glossary show <id>`), report the status:
- `rejected`: show the reviewer's note. If it says what to fix, offer "xem nháp glossary <slug>" with the note applied; the fixed draft goes through §4–5 again and becomes the next version.
- `published`: the term now appears in `context` → `terms`.
