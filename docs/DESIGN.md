# Design

## Goal

One pipeline that turns sports data into graded signals, and keeps the evidence
needed to trust them later.

## Stages

1. **Ingest** — pull schedules, live and closing odds, and final results from
   upstream feeds. Every pull is recorded as a run with its source, window, and
   outcome, so an empty table can be told apart from a failed fetch.
2. **Normalize** — map vendor team names and market names onto our own
   identifiers. Normalization is a table, not code branches, so a new alias is a
   row.
3. **Signal** — compute signals from normalized inputs. A signal is only
   eligible for grading if it carries its entry price and the time it was
   stamped.
4. **Grade** — resolve each signal against official results. A pick whose team
   does not appear in the named game is rejected, never silently graded.
5. **Ledger** — append-only record of signals, prices, and grades. Reporting
   reads the ledger; nothing reports from live feeds.

## Non-negotiables

- No signal without a stamped price.
- No grade against a game the pick does not belong to.
- No schema reset in place of a migration.
- Secrets from the environment only.

## Traces and audit

This follows the standard shared by all our agent apps (bot-hq `docs/TELEMETRY.md`).

- **The runs table is the audit log.** Every ingest, normalize, signal and grade run writes a row with its source, window, outcome and counts. It is local and always on, and never depends on an outside service.
- **Traces are OpenTelemetry**, exported over OTLP only when `LANGFUSE_HOST` + keys or `OTEL_EXPORTER_OTLP_ENDPOINT` is set (`OTEL_SERVICE_NAME=sportspipeline`). Each run gets one span per stage, and each span carries its run id so a trace and its row find each other. Tracing is per run, never per row or per odds tick.
- **If an LLM is added** (pick explanations, name matching), its calls are `chat <model>` spans with the `gen_ai.*` attributes, inside the stage that made them.
- **When a bot asks for a run,** the W3C `traceparent` header is passed through, so the run joins the bot's trace.

## First milestones

- [ ] Store schema: teams, aliases, games, odds snapshots, signals, grades, runs
- [ ] One ingest adapter end to end, with idempotent re-runs
- [ ] Normalizer with an alias table and a test for unknown names
- [ ] Grader that rejects out-of-game picks
- [ ] Ledger export for backtesting
- [ ] Runs table as audit log; OpenTelemetry span per stage (off unless configured)
