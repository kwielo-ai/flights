# AI Compatibility Guide

This project is designed to work with any AI tool. The Claude-specific commands are optional; the canonical, tool-agnostic sources are listed below.

## Canonical Sources

- Command registry: `commands.yaml`
- Prompt files: `prompts/commands/`
- Report template: `templates/report.md`
- Reports output directory: `reports/`

## How to Use

1. Read `commands.yaml` to select the correct command(s).
2. Use the matching prompt from `prompts/commands/` as the instruction set.
3. Produce a report using `templates/report.md`.
4. Save the report in `reports/` using the filename rules in `commands.yaml`.

## Slash Commands

Slash commands (e.g. `/hidden-route`) are aliases for convenience. Use the command id from `commands.yaml` as the canonical identifier.

## Inputs and Outputs

Required inputs:
- origin
- destination

Optional inputs:
- dates
- priorities

Required output sections are defined in `commands.yaml` and should be rendered using `templates/report.md`.

## Report Naming

```
YYYY-MM-DD_HHMM_ORIGIN-DEST_command.md
```

For single-command reports, use the `filename_token` from `commands.yaml`.

Examples:
- `2026-01-14_2230_JFK-LAX_timing.md`
- `2026-01-15_1400_BER-SYD_full-analysis.md`

## Claude Integration (Optional)

Claude-specific prompts are also kept in `.claude/commands/` for compatibility. These mirror `prompts/commands/`.
