# ai-visibility-tracker

Track whether AI assistants name your brand when buyers ask them real
questions. Keep a fixed bank of 25-50 buyer questions, run them across
ChatGPT, Claude, Gemini and Perplexity on a schedule, and log each answer. The
skill scores whether your brand was named, where it ranked, who won instead,
and which sites were cited. It then turns the cited domains into a prioritized
partnership, press and content to-do list, putting first the sites cited when a
competitor was named and you were not, and rolls results up by month, because
answers wobble from week to week.

Install:

```
npx skills add arm-pz/ai-visibility-tracker
```

## What you get

- **Tracker log:** one line per run with named or not, rank, winner, competitors named and cited domains.
- **Share of voice:** brand-named rate and wins per engine and overall, plus which competitor replaces you most.
- **Cited-domain to-do list:** domains ranked by gap citations, tagged as video, forum, review, publisher, docs, own site or other site, each with a suggested action.
- **Monthly trends:** brand-named and win rates per month with month-over-month change, flagging single-week snapshots as noisy.

## Quickstart

```
python3 scripts/visibility_tracker.py init tracker --brand "Acme" --alias "Acme CRM" --competitors "Beta:Beta Inc,Gamma" --questions questions.txt --brand-domain acme.com
python3 scripts/visibility_tracker.py template tracker
# fill tracker/runs/template.csv from real answers, or save runs as .jsonl
python3 scripts/visibility_tracker.py ingest tracker tracker/runs
python3 scripts/visibility_tracker.py report tracker -o tracker/reports/latest.md
```

## Script commands

`scripts/visibility_tracker.py` uses only the Python standard library and
prints compact tables, so an agent can run it without loading long outputs.

| Command | Does |
|---|---|
| `init DIR --brand NAME ...` | create the workspace, config and question bank |
| `template DIR` | write an empty CSV run sheet, one row per question and engine |
| `ingest DIR FILE ...` | validate and add logged runs (.jsonl, .csv or a folder) |
| `log DIR [--month YYYY-MM]` | compact tracker log |
| `sov DIR [--month YYYY-MM]` | share of voice and win matrix |
| `outreach DIR [--top N]` | cited-domain partnership and content to-do list |
| `trends DIR` | monthly rollups with month-over-month deltas |
| `report DIR [-o FILE]` | all three views in one markdown report |

`sov`, `outreach` and `trends` also take `--json`. Run fields and scoring
rules are in `references/schema.md`.

## Rules

- Only logged runs are scored. The skill never invents model runs, rankings, mentions or citations.
- Answers wobble week to week, so judge monthly trends, not single runs.
- The to-do list is a proposal. Nothing is contacted or published.

## Related skills

- [arm-pz/aeo-loss-diagnosis](https://github.com/arm-pz/aeo-loss-diagnosis): explains why specific buying questions were lost and proposes one fix per loss. Use it after the tracker shows which questions keep losing.
- [arm-pz/seo-crawl](https://github.com/arm-pz/seo-crawl): technical crawl of a site you own.
- verify-search-visibility: checks whether a shipped fix changed results.

## Credit

Inspired by Riya (@riyagrowth), slide 4 "The AI-visibility tracker" in
"7 systems marketing engineers build":
https://x.com/riyagrowth/status/2136756403494650073. Restated in our own words.

## Tests

- `scripts/test_visibility_tracker.py`: 30 tests pass.
- `check_skill.py`: 0 fail, 0 warn.
- 14 trigger cases in `evals/trigger-cases.md`, reviewed by hand, not run in a live session.

## License

MIT-0. Version 0.1.0.
