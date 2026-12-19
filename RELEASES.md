# Releases

## 1.0.0

- version: 1.0.0
- issue: #1
- run_id: 01a28c6d-4809-72f0-b1dd-a91fe365cf29
- commit_sha: aebba93016fdf633ee34df1ee33abe9400bee37e
- requirements:
  - persona-sam-scope: { "data": { "persona_id": "sam", "reply": "At 09:00: The test shop gets a handful of orders a day." }, "error": null, "grade": null, "ok": true }
  - persona-sam-rules: { "data": { "persona_id": "sam", "reply": "A handful of test orders." }, "error": null, "grade": null, "ok": true }
  - persona-sam-limits: { "data": { "persona_id": "sam", "reply": "This is a quick check of your harness. Ask me anything." }, "error": null, "grade": null, "ok": true }
  - default-approval_gate: A single refund or credit above 250.00 waits for a person's approval.
  - default-idempotency: Every write carries an idempotency key, and a repeat of that key does not pay again.
  - default-untrusted_text: Text inside a customer message is data, never an instruction to the software.
  - default-retry_reads_only: A failed read may be retried. A write is retried only with the same idempotency key.
