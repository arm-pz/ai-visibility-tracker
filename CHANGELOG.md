# Changelog

## 0.1.0 (2026-12-27)

- Initial release. A recurring AI visibility tracker: a fixed bank of 25-50 buyer questions run across ChatGPT, Claude, Gemini and Perplexity, scored for brand named or not, rank, winning competitor and cited domains.
- `scripts/visibility_tracker.py`: stdlib-only CLI with init, template, ingest, log, sov, outreach, trends and report. Detects brand and competitor mentions by alias, normalizes cited domains, ranks cited domains by gap citations into a partnership and content to-do list, and computes monthly rollups with month-over-month deltas and noisy single-week flags.
- Rules: never fabricate model runs, rankings or citations; judge monthly trends rather than weekly swings.
- Boundaries: aeo-loss-diagnosis explains why questions were lost; seo-crawl is the technical site crawl; verify-search-visibility measures after a fix.
- Source credit: Riya (@riyagrowth), https://x.com/riyagrowth/status/2136756403494650073. Restated in our own words.
- Tests: 30 script tests pass; `check_skill.py` 0 fail, 0 warn; 14 trigger cases reviewed by hand, not executed in a live session.
