---
name: jira-integration
description: >
  Jira integration through Python CLI scripts. Supports Jira Cloud and Server/Data Center.

  TRIGGER when ANY of these conditions are met:
  - User provides a Jira URL (e.g. https://jira.example.com/browse/PROJ-123, https://company.atlassian.net/browse/ABC-45)
  - User references a Jira issue key matching the pattern [A-Z]+-[0-9]+ in a Jira context (e.g. "look up PROJ-123", "update NRS-4167 in Jira")
  - User explicitly asks to search, create, update, or transition Jira issues/tickets
  - User asks to log work, manage sprints/boards, or add comments in Jira
  - User asks to format content in Jira wiki markup

  NOT for:
  - Generic project management questions without a Jira URL or issue key (e.g. "how do I track tasks?")
  - GitHub Issues, Linear, Trello, Asana, or other non-Jira issue trackers
  - Strings that look like issue keys but appear in non-Jira contexts (e.g. variable names, Git branch names)
  - General Atlassian account or billing questions
---

# Jira Integration Skill

Comprehensive Jira integration through lightweight Python CLI scripts.

> **Note:** Run scripts from `skills/jira-communication/`, or use full paths from repo root.

## Trigger Patterns

Activate when user provides:
- **Jira URLs**: `https://jira.*/browse/*`, `https://*.atlassian.net/browse/*`
- **Issue keys in Jira context**: Pattern like `PROJ-123`, `NRS-4167`, `ABC-1` when the user is clearly referring to Jira
- **Explicit Jira requests**: "search Jira for...", "create a Jira ticket", "update the Jira issue"

## Authentication Failure Handling

**CRITICAL**: When authentication fails, DO NOT just display the error. Instead:

1. **Detect failure** - Look for "Missing required variable" or 401/403 responses
2. **Offer help** - Ask: "Would you like me to help configure Jira credentials?"
3. **Run interactive setup** - `uv run skills/jira-communication/scripts/core/jira-setup.py`

## Sub-Skills

| Skill | Purpose |
|-------|---------|
| `jira-communication` | API operations via Python CLI scripts |
| `jira-syntax` | Wiki markup syntax, templates, validation |

## Scripts Reference

### Core Operations
| Script | Purpose |
|--------|---------|
| `jira-setup.py` | Interactive credential setup |
| `jira-validate.py` | Verify connection |
| `jira-issue.py` | Get/update issue details |
| `jira-search.py` | Search with JQL |
| `jira-worklog.py` | Time tracking |
| `jira-attachment.py` | Download attachments |

### Workflow Operations
| Script | Purpose |
|--------|---------|
| `jira-create.py` | Create issues |
| `jira-transition.py` | Change status |
| `jira-comment.py` | Comments |
| `jira-link.py` | Issue links |
| `jira-sprint.py` | Sprint management |
| `jira-board.py` | Board operations |

## Syntax Note

Jira uses wiki markup, NOT Markdown. See `skills/jira-syntax/SKILL.md` for syntax guide.

---

> **Contributing:** https://github.com/netresearch/jira-skill
