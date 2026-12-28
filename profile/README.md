# ValenGrid

**Production software, workflow automation, and client-owned AI systems.**

ValenGrid is a founder-led engineering team based in Pakistan working with organizations across the US, UK, Gulf, and international markets. We help operations, education, nonprofit, and service teams fix broken intake workflows, modernize websites for accessibility and multilingual use, and connect booking, payment, and CRM systems without vendor lock-in.

- **Website:** [https://valengrid.com](https://valengrid.com)
- **Email:** [arsalan@valengrid.com](mailto:arsalan@valengrid.com)
- **Founder & CEO:** Arsalan Khan ([LinkedIn](https://www.linkedin.com/in/arsalankhan06/)) — CS PhD scholar & lecturer, FAST University Islamabad
- **Company LinkedIn:** [ValenGrid](https://www.linkedin.com/company/valengrid)
- **YouTube:** [@valengrid](https://www.youtube.com/@valengrid)

## Public Reference Demos (MIT License, Synthetic Data Only)
- [**enrolment-idempotency-demo**](https://github.com/valengrid/enrolment-idempotency-demo) — Zero-dependency Python harness separating `event_id` from `booking_id` to stop duplicate welcome emails, double-counted instalments, and silent seat cancellations (`4/4` tests passing).
- [**intake-triage-boundary-demo**](https://github.com/valengrid/intake-triage-boundary-demo) — Fail-closed deterministic pre-LLM intake routing gate demo with crisis escalation, sensitive-document isolation, Arabic/Urdu script routing, and documented rule limits (`7/7` tests passing).
- [**multilingual-rtl-form-qa**](https://github.com/valengrid/multilingual-rtl-form-qa) — Zero-dependency HTML inspector separating real intake forms from search bars/rating widgets, verifying Arabic/Urdu `dir="rtl"` & `lang`, multi-year copyright ranges, and email regex hygiene (`6/6` tests passing).

- [**synthetic-dedup-benchmark**](https://github.com/valengrid/synthetic-dedup-benchmark) — Zero-dependency synthetic entity-resolution & deduplication benchmark comparing exact, token-Jaccard, and postcode-blocked trigram matchers on precision, recall, F1, and runtime (`6/6` tests passing).

## Engineering Principles
- **Client-owned from day one:** code, domains, DNS, hosting, and data stay under client admin control.
- **Deterministic boundaries:** explicit validation, human review gates, idempotency checks for payments/webhooks, and documented rollback paths.
- **Synthetic-first demos:** workflow tests use fictional or de-identified data before touching production systems.
