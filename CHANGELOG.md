# Changelog

All notable changes to PineScript Agents will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- `.mcp.json` had hardcoded developer-machine Windows paths (`D:/its-spinal/...`) for the Pine docs MCP server, breaking it on any other machine. Removed the overrides so it uses its built-in defaults (`docs/manual`, `docs/docs`), which already ship in this repo.
- Added `.claude-plugin/marketplace.json` so the plugin (subagents in `agents/`, hooks in `hooks/hooks.json`) can be persistently installed via `/plugin marketplace add` + `/plugin install`, not just loaded per-session with `--plugin-dir`.
- Removed dead legacy config left over from before the plugin restructure: `.claude/hooks.json`, `.claude/hooks/`, `.claude/commands/`, `.claude/skills/`. These used a non-standard schema that never wired into Claude Code's real hook system and were fully superseded by the working root-level `agents/`, `skills/`, `hooks/`.
- Removed a stray cloud-sync conflict file (`CLAUDE (Tom Hartman's conflicted copy 2025-12-08).md`) that was never the active `CLAUDE.md`.
- Updated `README.md` Quick Start and Project Structure to describe the actual current setup (plugin install, root-level `skills/`/`agents/`/`hooks/`) instead of the stale pre-plugin instructions.

## [1.3.0] - 2025-12-18

### Added
- **YouTube Video Analysis**: Analyze trading strategy videos and auto-generate Pine Scripts
  - Uses YouTube captions (fast) with Whisper fallback
  - Extracts indicators, patterns, entry/exit conditions
  - Generates implementation specifications
  - Caches transcripts for instant re-analysis
- **Project Statusline**: Custom status bar showing version, project count, and skills
- **Requirements file**: `requirements.txt` for video analysis dependencies
- **Daily Bias + FVG Strategy**: Example strategy generated from video analysis

### Changed
- Migrated from `.claude/agents/` to `.claude/skills/` system
- Skills now auto-activate based on user request context
- Updated documentation with video analysis workflow
- Improved video-analyzer.py with better progress output

## [1.2.0] - 2025-12-18

### Changed
- Migrated to Claude Code Skills system
- Skills use `SKILL.md` format in `.claude/skills/` directory
- Auto-discovery and invocation based on request context

### Added
- 7 skill configurations:
  - `pine-developer` - Writes production Pine Script v6 code
  - `pine-visualizer` - Breaks down trading ideas into components
  - `pine-debugger` - Adds debugging tools and troubleshooting
  - `pine-backtester` - Implements backtesting and performance metrics
  - `pine-optimizer` - Optimizes performance and user experience
  - `pine-publisher` - Prepares scripts for TradingView publication
  - `pine-manager` - Orchestrates complex multi-step projects

### Removed
- `.claude/agents/` directory (replaced by skills)

## [1.1.0] - 2025-12-15

### Added
- Chained Linear Regression Reversal Strategy
- Market Speedometer indicator
- Midnight VWAP indicator
- Trading Discipline Checklist indicator

## [1.0.0] - 2025-12-01

### Added
- Initial release with 7 specialized Pine Script agents
- Agent-based architecture using `.claude/agents/` directory
- Claude Code hooks for deterministic agent routing
- Pine Script v6 documentation
- Template library for indicators, strategies, and utilities
- YouTube video analysis capability
- File protection system (lock/unlock commands)
- Interactive `start` command
- Example scripts

---

## Version History Summary

| Version | Date | Highlights |
|---------|------|------------|
| 1.3.0 | 2025-12-18 | YouTube video analysis, statusline |
| 1.2.0 | 2025-12-18 | Migrated to Skills system |
| 1.1.0 | 2025-12-15 | New indicators and strategies |
| 1.0.0 | 2025-12-01 | Initial release |
