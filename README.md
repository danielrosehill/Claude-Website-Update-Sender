# Claude Website Update Sender

[![Claude Code](https://img.shields.io/badge/Claude_Code-Enabled-8A2BE2)](https://claude.com/claude-code)
[![Claude Code Projects](https://img.shields.io/badge/Claude_Code-Projects_Index-blue)](https://github.com/danielrosehill/Claude-Code-Repos-Index)
[![Master Index](https://img.shields.io/badge/GitHub-Master_Index-green)](https://github.com/danielrosehill/Github-Master-Index)

A Claude Code workflow for automatically sending polished update emails to colleagues about website changes and deployments.

## Purpose

This repository provides an automated workflow that:
- Transforms technical commit messages or freeform notes into non-technical update emails
- Uses HTML templates for consistent formatting
- Provides human-in-the-loop review before sending
- Sends emails via Resend MCP to configured recipients

## Usage

Use the subagent or slash command to draft, review, and send update emails based on recent work.

## Components

- **update.md**: Workflow instructions for the agent
- **.claude/agents/**: Subagent configuration for automated workflow
- **.claude/commands/**: Slash command for quick access
- **mgmt/templates/**: Email HTML templates (to be created)
- **outputs/hitl/email-drafts/**: Draft emails for review (to be created)

---

To view an index of my Claude Code related projects, [click here](https://github.com/danielrosehill/Claude-Code-Repos-Index)
