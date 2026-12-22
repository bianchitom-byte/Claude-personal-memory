# Smart Home

## Goals

- Keep home network storage and backups reliable.

## Status

active

## Key Decisions

- WD MyBook Public and OldBackup shares copied and verified into BIA-NAS `Archive`; TimeMachine/SmartWare not needed.
- Weekly Claude memory backup to `Archive/Claude-backup/` from the Mac mini (Sundays 03:00).

## Current Focus

- BIA-NAS (UGREEN) is the only NAS since the WD MyBook was decommissioned on 2026-10-19.

## Open Questions / Next Steps

- NAS tidy-up: UGOS update, clear failed copy jobs, delete hidden temp file in Movies.
- Investigate NAS abnormal shutdown and Mac mini SMB drop-outs.
- See `chats/2026-10/2026-10-19-nas-migration-status-check.md`.
- Install the Overhead flight display on BIA-NAS (Docker, nginx port 8095, `/volume2/docker/overhead`); tablet kiosk setup. See `chats/2026-12/2026-12-12-overhead-flight-display.md`.
- Front gate tablet dashboard: built as a Home Assistant card, install paused by Tom on 2026-12-21. See `chats/2026-12/2026-12-21-front-gate-tablet-dashboard.md`.

---

Last updated: 2026-12-22
