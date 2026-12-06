---
name: session-archive
description: 'Archive recent Claude Code conversations before Claude Code deletes old transcripts. Use when the user says "archive sessions", "sync sessions", "back up Claude conversations", "save the recent conversations", "session archive status", "did the archive run?", or wants to make sure past sessions are not lost. It only archives (a digest + gzipped transcript per session); it does not summarize them into notes or a wiki.'
version: "0.3.0"
metadata:
  author: Lucas Saldanha Werneck <lucas@2olhares.com>
  tags: [archive, sessions, backup]
---

# session-archive

Keeps a searchable copy of past Claude Code sessions before Claude Code deletes old transcripts: per session, `YYYY-MM-DD_<slug>.digest.md` (metadata + conversation text, tool calls cut) and `YYYY-MM-DD_<slug>.jsonl.gz` (raw transcript). A session that kept going gets a `<slug>-cont-N` pair with only the new lines. Nothing is archived twice: the digests are the watermark.

The command is `session-archive` (on the Bash PATH while the plugin is enabled; else `python3 "${CLAUDE_PLUGIN_ROOT}/bin/session-archive"`). `--help` lists every option.

## Steps

1. **Plan.** `session-archive plan` lists new sessions, continuations and skips with a reason: `live` (written in the last 2 minutes, usually this session; next time), `trivial` (under 10 user turns or 50 KB), `subagent` (mostly sidechain). Show the user only warnings (`WARNING broken archive ...`); the rest goes in the final report.
2. **Run.** `session-archive run` (oldest first, at most 40 pairs; `--limit N`). Sessions left over the limit: run again until none is left, or tell the user how many remain. Each pair is read back from disk before it counts.
3. **TL;DR.** Each new digest has a `<!-- TLDR: not written yet -->` line under its TL;DR heading (heading text configurable). For each digest the run printed, read its conversation section and replace that line with up to 5 lines: what the session did and decided. Change nothing else in the digest. In a hurry or many digests: say how many TL;DRs are still open instead of writing them.
4. **Report** after `session-archive verify` passes: pairs written (names), skips with reasons, sessions left, where the archive is (`session-archive status`: folder, last run, retention warning).

Exit codes: 3 = another run holds the lock (wait, or check no run is active and delete the lock file it names). 4 = the user's `pre_command` refused to start (it prints why): report it, do not work around it. A `post_command exited N` message = pairs written but the follow-up command failed: report it.

## Settings the user may ask about

- Archive folder: `SESSION_ARCHIVE_DIR`, `out_dir` in `~/.config/session-archive/config.json`, or `--out`; default `~/claude-session-archive`.
- Thresholds: `--min-turns`, `--min-kb`, `--live-minutes` (or `min_turns`, `min_kb`, `live_minutes`, `exclude` in the config).
- Digest labels, index and log files, shared skip list, `pre_command`/`post_command`: keys in the same config file (the README lists them); it lives outside the plugin and survives updates. After a change, `session-archive plan` shows whether existing digests are still recognized (`already archived sessions`).
- Retention: Claude Code deletes transcripts older than `cleanupPeriodDays` (default 30, `~/.claude/settings.json`); `status` warns when the last successful run is close to that.
- A daily run without Claude: `./install.sh --schedule` from the repo (launchd on macOS, crontab on Linux).

Out of scope: summarizing sessions into notes or a wiki, deleting original transcripts, editing past digests other than filling the TL;DR.
