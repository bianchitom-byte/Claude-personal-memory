# Changelog

All sync runs are recorded here in reverse-chronological order.

---

## 2026-11-01 — Daily sync (failed: no session-listing tools)

- list_sessions, list_events and list_triggers were not available in this session, so Claude Code sessions and scheduled-task runs could not be read.
- Notion Memory is empty (no claude.ai/Cowork entries to collect).
- No Drive or summary writes made. `last_run_utc` left unchanged (2026-10-23T15:40:00Z), so the next run covers the gap.
- Needs fixing: add the Claude Code Remote connector to the scheduled task's settings.

## 2026-10-23 — Daily sync (manual test run, 4 sessions)

- Scheduled run at 04:46 UTC failed: no repo access (push 403) and no session-listing tools.
- Ran the sync by hand from the setup session, window 2026-10-18 → 2026-10-23.
- Sessions: Xbox app for macOS; NAS migration; Life OS / Jarvis status; memory sync setup.
- 4 cleaned transcripts uploaded to Drive `Claude/Transcripts-archive/2026-10/`.
- Summaries in `chats/2026-10/`; scheduled-task runs logged as one-liners.
- `memories/current.md` rewritten (old snapshot archived to `memories/archive/2026-05-13.md`);
  `personal-life-admin` and `smart-home` overviews filled in.
- Notion Memory empty: no claude.ai/Cowork summaries yet.
- Not done: September sessions (backfill listed in `sync-state.json`).
- `DAILY_SYNC_PROMPT.md`: paging by inner timestamp, condensed tool lines, scheduled runs as one-liners.

---

## 2026-10-19 — Automated daily sync

- Added `DAILY_SYNC_PROMPT.md` and `sync-state.json` for a daily scheduled sync at 05:45 UK.
- Raw transcripts go to Google Drive `Claude/Transcripts-archive/`; GitHub keeps summaries only.
- claude.ai and Cowork chats are collected via Notion Memory.
- Weekly NAS copy to BIA-NAS `/Volumes/Archive/Claude-backup/` from the Mac mini.
- Added `chats/` and `memories/archive/` directories; updated `CLAUDE.md` and `README.md`.

---

## 2026-05-13 — Prompt optimisation & repo fixes

- Added `SYNC_PROMPT.md` with optimised sync prompt (8 issues fixed vs original).
- Added `.gitkeep` to all `artifacts/` directories so they persist in git.
- Key prompt changes: always push on completion; read `memories/current.md` on startup;
  archive naming uses snapshot date field; no-op run guidance; slug convention specified;
  first-run now commits before asking for content; follow-up round allowed on partial answers.

---

## 2026-05-13 — Initial scaffold

- Created repo structure: `README.md`, `profile.md`, `memories/`, `projects/`, `chats/`, `CHANGELOG.md`.
- Created stub `profile.md` (awaiting user population).
- Created initial `memories/current.md`.
- No projects or chats recorded yet.

## 2026-10-23 — daily sync (partial, no sessions processed)

- Session-listing tools (`list_sessions`, `list_events`, `list_triggers`) were not available in this session (Claude Code Remote connector not attached), so Claude Code sessions and scheduled-task runs could not be read.
- Notion Memory was reachable but empty (no entries).
- No Drive or summary files written. `last_run_utc` left unchanged.
- Fix: add the Claude Code Remote connector to the "Claude memory — daily sync" task's settings.

## 2026-10-24 — daily sync (partial, no sessions processed)

- Same gap as 2026-10-23: `list_sessions`, `list_events` and `list_triggers` were not available (Claude Code Remote connector tools not exposed), so Claude Code sessions and scheduled-task runs could not be read.
- Notion Memory was reachable but still empty.
- No Drive or summary files written. `last_run_utc` left unchanged.
- Fix still outstanding: attach the Claude Code Remote connector in the task's settings.

## 2026-10-25 — daily sync (partial, no sessions processed)

- Third consecutive run without `list_sessions`, `list_events` or `list_triggers` (Claude Code Remote connector tools not exposed), so Claude Code sessions and scheduled-task runs could not be read.
- Notion Memory reachable but still empty.
- No Drive or summary files written. `last_run_utc` left unchanged.
- Fix still outstanding: attach the Claude Code Remote connector in the task's settings.

## 2026-10-26 — daily sync (partial, no sessions processed)

- Fourth consecutive run without `list_sessions`, `list_events` or `list_triggers` (Claude Code Remote connector tools not exposed), so Claude Code sessions and scheduled-task runs could not be read.
- Notion Memory reachable but still empty.
- No Drive or summary files written. `last_run_utc` left unchanged.
- Fix still outstanding: attach the Claude Code Remote connector in the task's settings.

## 2026-10-27 — daily sync (partial, no sessions processed)

- Fifth consecutive run without `list_sessions`, `list_events` or `list_triggers` (Claude Code Remote connector tools not exposed), so Claude Code sessions and scheduled-task runs could not be read.
- Notion Memory reachable but still empty.
- No Drive or summary files written. `last_run_utc` left unchanged.
- Fix still outstanding: attach the Claude Code Remote connector in the task's settings.

## 2026-10-28 — daily sync (partial, no sessions processed)

- Sixth consecutive run without `list_sessions`, `list_events` or `list_triggers` (Claude Code Remote connector tools not exposed), so Claude Code sessions and scheduled-task runs could not be read.
- Notion Memory reachable but still empty.
- No Drive or summary files written. `last_run_utc` left unchanged.
- Fix still outstanding: attach the Claude Code Remote connector in the task's settings.

## 2026-10-29 — daily sync (incomplete)

- Claude Code session-listing tools (`list_sessions`, `list_events`, `list_triggers`) were not available in this session, so no Claude Code sessions or scheduled-task runs could be read.
- Notion Memory is empty (no entries to collect).
- No summaries or Drive transcripts written. `last_run_utc` left unchanged (2026-10-23T15:40:00Z) so the next run covers this window.
- Likely fix: add the Claude Code Remote connector to the scheduled task's settings (already an open thread in `memories/current.md`).

## 2026-10-30 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) were not available in this run, so Claude Code sessions and scheduled-task runs were not read. `last_run_utc` left unchanged so the next run covers the window.
- Notion Memory: reachable, but empty (no entries to summarise).
- Drive: no writes this run.

## 2026-10-31 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) were again not available, so Claude Code sessions and scheduled-task runs were not read. Fourth consecutive incomplete run; `last_run_utc` left unchanged (2026-10-23T15:40:00Z).
- Notion Memory: reachable, but empty.
- Drive: no writes this run.
- Fix still outstanding: attach the Claude Code Remote connector in the task's settings.

## 2026-11-02 — daily sync (incomplete)

- No sessions processed. The Claude Code session tools (`list_sessions`, `list_events`, `list_triggers`) were not available in this run; the GitHub MCP server also failed to connect.
- Notion Memory is empty (no entries to collect).
- Drive not touched. `last_run_utc` left unchanged (2026-10-23T15:40:00Z), so the next run will cover the full gap.

## 2026-11-03 — daily sync (incomplete)

- No sessions processed. The Claude Code session tools (`list_sessions`, `list_events`, `list_triggers`) were again not available; scheduled-task runs not logged.
- Notion Memory is still empty (no entries to collect).
- Drive not touched. `last_run_utc` left unchanged (2026-10-23T15:40:00Z).
- Fix still outstanding: attach the Claude Code Remote connector (session tools) in the task's settings. Two consecutive runs have now missed.

## 2026-11-04 — daily sync (incomplete)

- No sessions processed. The Claude Code session tools (`list_sessions`, `list_events`, `list_triggers`) were not available again; scheduled-task runs not logged.
- Notion Memory is still empty (no entries to collect).
- Drive not touched. `last_run_utc` left unchanged (2026-10-23T15:40:00Z).
- Fix still outstanding: attach the Claude Code Remote connector (session tools) in the task's settings. Three consecutive runs have now missed.

## 2026-11-05 — daily sync (incomplete)

- Gap: Claude Code session-listing tools (`list_sessions`, `list_events`, `list_triggers`) were not available in this session (the Claude Code Remote connector exposed only add_repo and PR subscription tools). No Claude Code sessions or scheduled-task runs were read for 2026-10-23 → 2026-11-05.
- Notion Memory is empty (no entries saved), so no claude.ai/Cowork chats to add.
- `last_run_utc` left unchanged (2026-10-23T15:40:00Z) so the next run covers the full window. No Drive writes.

## 2026-11-06 — daily sync (incomplete)

- Gap: Claude Code session tools (`list_sessions`, `list_events`, `list_triggers`) not available again; only add_repo and PR subscription tools are exposed by the Claude Code Remote connector. No sessions or scheduled-task runs read for 2026-10-23 → 2026-11-06.
- Notion Memory still empty.
- `last_run_utc` left unchanged (2026-10-23T15:40:00Z). No Drive writes. Fifth consecutive missed run; fix is to attach the session-listing tools in the scheduled task's settings.

## 2026-11-07 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) were not available in this session, so Claude Code sessions and scheduled-task runs were not read.
- Notion Memory: reachable but empty (no memories saved), so no claude.ai/Cowork entries to process.
- Google Drive: no writes attempted (no sessions to archive).
- `last_run_utc` left unchanged (2026-10-23T15:40:00Z); next run will cover the full window.

## 2026-11-08 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: reachable but empty; nothing to process.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Seventh consecutive missed run; fix is to attach the Claude Code Remote session-listing tools in the scheduled task's settings.

## 2026-11-09 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; the Claude Code Remote server only exposes repo and PR tools. Sessions and scheduled-task runs not read.
- Notion Memory: reachable but empty; nothing to process.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Eighth consecutive missed run.

## 2026-11-10 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; sessions and scheduled-task runs not read.
- Notion Memory: reachable but empty; nothing to process.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Ninth consecutive missed run.

## 2026-11-11 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; sessions and scheduled-task runs not read.
- Notion Memory: reachable but empty; nothing to process.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Tenth consecutive missed run.

## 2026-11-12 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; sessions and scheduled-task runs not read.
- Notion Memory: reachable but empty; nothing to process.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Eleventh consecutive missed run.

## 2026-11-13 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; sessions and scheduled-task runs not read.
- Notion Memory: reachable but empty; nothing to process.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Twelfth consecutive missed run.

## 2026-11-14 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; sessions and scheduled-task runs not read.
- Notion Memory: reachable but empty; nothing to process.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Thirteenth consecutive missed run.

## 2026-11-15 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; sessions and scheduled-task runs not read.
- Notion Memory: reachable but empty; nothing to process.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Fourteenth consecutive missed run.

## 2026-11-16 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; sessions and scheduled-task runs not read.
- Notion Memory: reachable but empty; nothing to process.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Fifteenth consecutive missed run.

## 2026-11-17 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; sessions and scheduled-task runs not read.
- Notion Memory: reachable but empty; nothing to process.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Sixteenth consecutive missed run.

## 2026-11-18 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; sessions and scheduled-task runs not read.
- Notion Memory: reachable but empty; nothing to process.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Seventeenth consecutive missed run.

## 2026-11-19 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; sessions and scheduled-task runs not read.
- Notion Memory: reachable but empty; nothing to process.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Eighteenth consecutive missed run.

## 2026-11-20 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; sessions and scheduled-task runs not read.
- Notion Memory: reachable but empty; nothing to process.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Nineteenth consecutive missed run.

## 2026-11-21 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; sessions and scheduled-task runs not read.
- Notion Memory: reachable but empty; nothing to process.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Twentieth consecutive missed run.

## 2026-11-22 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; sessions and scheduled-task runs not read.
- Notion Memory: reachable but empty; nothing to process.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Twenty-first consecutive missed run.

## 2026-11-23 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; sessions and scheduled-task runs not read.
- Notion Memory: reachable but empty; nothing to process.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Twenty-second consecutive missed run.

## 2026-11-24 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; sessions and scheduled-task runs not read.
- Notion Memory: reachable but empty; nothing to process.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Twenty-third consecutive missed run.

## 2026-11-25 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; sessions and scheduled-task runs not read.
- Notion Memory: reachable but empty; nothing to process.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Twenty-fourth consecutive missed run.

## 2026-11-26 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: 1 new entry processed — "2025/26 tax return pack for Andy" (2026-11-24) → `chats/2026-11/2026-11-24-tax-return-pack-for-andy.md`.
- `memories/current.md` updated (previous archived to `memories/archive/2026-10-23.md`).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Twenty-fifth consecutive run without session tools.

## 2026-11-27 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-11-24 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Twenty-sixth consecutive run without session tools.

## 2026-11-28 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-11-24 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Twenty-seventh consecutive run without session tools.

## 2026-11-29 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-11-24 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Twenty-eighth consecutive run without session tools.

## 2026-11-30 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-11-24 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Twenty-ninth consecutive run without session tools.

## 2026-12-01 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-11-24 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Thirtieth consecutive run without session tools.

## 2026-12-02 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-11-24 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Thirty-first consecutive run without session tools.

## 2026-12-03 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-11-24 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Thirty-second consecutive run without session tools.

## 2026-12-04 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-11-24 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Thirty-third consecutive run without session tools.

## 2026-12-05 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-11-24 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Thirty-fourth consecutive run without session tools.

## 2026-12-06 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-11-24 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Thirty-fifth consecutive run without session tools.

## 2026-12-07 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-11-24 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Thirty-sixth consecutive run without session tools.

## 2026-12-08 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-11-24 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Thirty-seventh consecutive run without session tools.

## 2026-12-09 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-11-24 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Thirty-eighth consecutive run without session tools.

## 2026-12-10 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-11-24 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Thirty-ninth consecutive run without session tools.

## 2026-12-11 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-11-24 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Fortieth consecutive run without session tools.

## 2026-12-12 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-11-24 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Forty-first consecutive run without session tools.

## 2026-12-13 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: 1 new entry — "Overhead flight display (DIY Avioframe)" (2026-12-12) → `chats/2026-12/2026-12-12-overhead-flight-display.md`.
- Updated `memories/current.md` (previous archived to `memories/archive/2026-11-26.md`) and `projects/smart-home/overview.md`.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Forty-second consecutive run without session tools.

## 2026-12-14 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-12-12 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Forty-third consecutive run without session tools.

## 2026-12-15 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-12-12 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Forty-fourth consecutive run without session tools.

## 2026-12-16 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-12-12 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Forty-fifth consecutive run without session tools.

## 2026-12-17 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-12-12 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Forty-sixth consecutive run without session tools.

## 2026-12-18 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-12-12 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Forty-seventh consecutive run without session tools.

## 2026-12-19 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-12-12 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Forty-eighth consecutive run without session tools.

## 2026-12-20 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-12-12 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Forty-ninth consecutive run without session tools.

## 2026-12-21 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries since 2026-12-12 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Fiftieth consecutive run without session tools.

## 2026-12-22 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: 1 new entry — "Front gate tablet dashboard (Hearth)" (2026-12-21) → `chats/2026-12/2026-12-21-front-gate-tablet-dashboard.md`.
- Updated `memories/current.md` (previous archived to `memories/archive/2026-12-13.md`) and `projects/smart-home/overview.md`.
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Fifty-first consecutive run without session tools.

## 2026-12-23 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries or edits since 2026-12-21 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Fifty-second consecutive run without session tools.

## 2026-12-24 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- "Claude Code Remote" does not appear in the account's connector list, so the earlier suggested fix (attach that connector) may not be possible; the task may need redesigning around another source.
- Notion Memory: no new entries or edits since 2026-12-21 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Fifty-third consecutive run without session tools.

## 2026-12-25 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries or edits since 2026-12-21 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Fifty-fourth consecutive run without session tools.

## 2026-12-26 — daily sync (incomplete)

- Gap: session-listing tools (`list_sessions`, `list_events`, `list_triggers`) not available again; Claude Code sessions and scheduled-task runs not read.
- Notion Memory: no new entries or edits since 2026-12-21 (already processed).
- No Drive writes. `last_run_utc` left unchanged (2026-10-23T15:40:00Z). Fifty-fifth consecutive run without session tools.
