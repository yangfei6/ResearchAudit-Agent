# ResearchAudit-Agent

ResearchAudit-Agent is a research-oriented AI agent built on top of OpenManus. It extends the original agent framework with custom tools for evidence reporting and task history tracking.

## Features

- Based on OpenManus.
- Integrated with GLM-4.7 through an OpenAI-compatible API.
- Added `EvidenceReportTool` to generate structured Markdown reports.
- Added `TaskHistoryTool` to save task execution records into JSONL.
- Supports reproducible task tracking, output review, and audit-friendly agent workflows.

## Custom Tools

### EvidenceReportTool

Generates a Markdown report including:

- Task summary
- Key evidence
- Risks and uncertainty
- Recommended next steps

### TaskHistoryTool

Appends task execution metadata to `workspace/task_history.jsonl`, including:

- Task name
- User prompt
- Status
- Summary
- Output files
- Risks
- Tags

## Security Notice

Do not commit API keys, `.env`, or `config/config.toml`.

Use `config/config.example.toml` as a template and create your own local `config/config.toml`.

## Acknowledgement

This project is built on top of OpenManus.
