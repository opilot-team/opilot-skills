# Flow: Metric (a calculation everyone reruns by name)

A glossary term says what a word means; a **metric** also holds the SQL that computes it. Once published, every question about that subject gets this metric's number. So it has the glossary lifecycle, each arrow on an exact phrase:

```
draft (chat) ─user: "gửi đề xuất metric: <name>"─▶ submitted ─reviewer: approve + hash─▶ published
```

Reviewer steps, reject and deprecate are in flow-review.md. This file covers the user's side.

**Metric mode:** run `opilot bxv data metric proposals --status submitted` when you enter this flow. If it returns a list, the server stores metrics. On `unknown command`, or an `http_error` with status 404, it does not: do §1–3, end the draft without the send phrase, and hand it over as text for the data team.

## 1. Settle the definition

Ask, one short question at a time, until none of these is a guess: numerator and denominator; which order status and which spend; what one result row is; unit, VAT and time zone; which values change per question (parameters) and their defaults.

Then look for the same thing under another name: `metric list`, `term search "<words>"`, and `metric proposals --status submitted --name <name>`. Same meaning → offer the existing metric. Same name → this is a new version that replaces it. An open proposal for the name blocks a new one.

## 2. Run it and reconcile

Write the SQL with real values where the parameters go and run it with `query` (dry run first) for one full period. Show the number and ask the user to compare it with one they already trust.

- It matches: period, number and source become `verification`, and the metric is published as `verified`.
- No number to compare with: leave `verification` out. The metric is published as `unverified` and answers call it provisional.
- It differs: go back to §1. A metric is not sent on a number the user disputes.

Done when the SQL has run and the user has answered about the number. A `blocked_pii` or `blocked_dataset` table cannot go into a metric: propose the gap (flow-record) and stop.

## 3. Show the full draft

```
**Bản nháp metric: `chi_phi_moi_don`** (metric mới | thay bản đang dùng v<N>)
Tên hiển thị: Chi phí mỗi đơn giao
Định nghĩa: <một câu nghiệp vụ>
Công thức: <tử số / mẫu số, bằng chữ>
Mỗi dòng là: <một ad trong cả kỳ>
Tham số: <tên (kiểu, mặc định): ý nghĩa>
SQL: <nguyên văn>
Từ đồng nghĩa: <các cụm người dùng hay gõ>
Lưu ý: <VAT, đơn chưa gắn được ad, …>
Đối chiếu: <kỳ, số, nguồn> | chưa đối chiếu
Đã chạy thử: query_id `…`
Ảnh hưởng: khi được duyệt, mọi câu hỏi nhắc tới các cụm trên sẽ dùng số của metric này.

Gửi đi duyệt: gõ đúng "gửi đề xuất metric: chi_phi_moi_don".
Sửa: "sửa nháp: …". Không gửi: "bỏ".
```

A synonym is a whole phrase that means this metric and nothing else: "chi phí mỗi đơn", not "đơn". On "sửa nháp: …", show the whole draft again; changed SQL goes through §2 first. Every edit needs a fresh send phrase.

## 4. Send (only after the exact phrase)

Send only when the user's whole latest message is `gửi đề xuất metric: <name>` and the name matches the draft shown last. For any other reply, "ok" and "ghi 1" included, repeat the phrase they would need.

Write the draft to a temp file and run `opilot bxv data metric propose --file draft.json`:

```json
{
  "name": "chi_phi_moi_don",
  "title": "Chi phí mỗi đơn giao",
  "definition": "…",
  "formula": "SUM(chi tiêu) / SUM(đơn đã giao), theo từng ad",
  "grain": "một ad trong cả kỳ",
  "params": [
    { "name": "date_from", "type": "DATE", "description": "Ngày đầu kỳ." },
    { "name": "date_to", "type": "DATE", "description": "Ngày cuối kỳ, tính cả ngày đó." },
    { "name": "min_spend", "type": "FLOAT64", "description": "Bỏ các ad chi ít hơn mức này.", "default": 0, "min": 0 }
  ],
  "sql": "SELECT … FROM `dataset.table` WHERE date BETWEEN @date_from AND @date_to GROUP BY 1 HAVING SUM(spend) >= @min_spend",
  "synonyms": ["chi phí mỗi đơn", "cost per order"],
  "caveats": ["Chi tiêu chưa gồm VAT."],
  "verification": "01–07/12/2026: 85.000đ, khớp báo cáo tuần của Ads",
  "question_codes": ["E1"],
  "source_query_ids": ["…"]
}
```

- `type` is `DATE`, `INT64`, `FLOAT64` or `STRING`. A number's `default` is a JSON number. A parameter without `default` is required on every run.
- The SQL uses each parameter as `@name`; every `@name` is declared and every declared one is used.
- `verification`, `caveats`, `question_codes` and `source_query_ids` are optional.

Show the command, then `id`, `version`, `payload_hash` and status `submitted`. The server dry-runs the SQL before it stores anything, so on `invalid_request`, `query_invalid` or a `blocked_*` code nothing was sent: show the message and go back to the step it concerns. `metric_conflict`: show the metric it names and go back to §1.

End with: "Đã gửi đề xuất. Chưa ai dùng metric này cho tới khi có người duyệt."

## 5. Follow up

"metric của tôi sao rồi" → `metric proposals --name <name>`. `rejected`: show the reviewer's note and offer a new draft with it applied. `published`: `metric run <name>` works for everyone, and `context` offers it when a question contains its title or a synonym.
