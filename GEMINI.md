# Mad Dog Equity Data

Tools from the `mad-dog-equity-data` server read equity research data for a listed company by ticker: profile, prices, financial statements, analyst estimates, revenue segments, the company's own SEC filings, and its earnings call transcripts.

- Every tool takes `symbol`. Start with the tool that matches the question; `get_financial_statements` returns `latest` (name its `basis` when citing it) and `data_checks` where the vendor's fields contradict each other.
- For SEC filings: `get_sec_filings` lists them, `query_filing_facts` returns figures as tagged in XBRL (start with `concept_search`, then ask by `concept`), `read_filing_text` quotes a filing verbatim. When an XBRL figure and the filing's sentence disagree, the sentence governs.
- For earnings calls: `list_documents` with `kind: "earnings_call"` lists them (fiscal year, quarter, date); `read_filing_text` with `source: "earnings_call"` returns the newest call's speaker turns verbatim, or the one named by `fiscal_year` and `quarter`, narrowed by `section` (`prepared_remarks` or `qa`), `speaker` or `query`, a page at a time (`next_offset`). Mainland A-shares have no calls and the result says so.
- A result that says `status: "preparing"` means the company's data is being fetched: call the same tool again after `retry_after_seconds`.
- A result with `error` and `reason` is an answer (for example `no_sec_registrant`, or `QUOTA_EXCEEDED`). Report it; do not substitute figures from memory.
