# Mad Dog Equity Data

Tools from the `mad-dog-equity-data` server read equity research data for a listed company by ticker: profile, prices, financial statements, analyst estimates, revenue segments, and the company's own SEC filings.

- Every tool takes `symbol`. Start with the tool that matches the question; `get_financial_statements` returns `latest` (name its `basis` when citing it) and `data_checks` where the vendor's fields contradict each other.
- For SEC filings: `get_sec_filings` lists them, `query_filing_facts` returns figures as tagged in XBRL (start with `concept_search`, then ask by `concept`), `read_filing_text` quotes a filing verbatim. When an XBRL figure and the filing's sentence disagree, the sentence governs.
- A result that says `status: "preparing"` means the company's data is being fetched: call the same tool again after `retry_after_seconds`.
- A result with `error` and `reason` is an answer (for example `no_sec_registrant`, or `QUOTA_EXCEEDED`). Report it; do not substitute figures from memory.
