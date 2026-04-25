---
name: jira
description: Human-in-the-loop Jira integration. Use for reading issues, proposing changes, managing workflows, and tracking work in Jira projects.
allowed-tools:
  - Bash
  - Read
user-invocable: true
---

# AgentGate for Jira — Agent Skill

## When to Use This Skill

Use **jd** (CLI) or **MCP tools** when you need to:
- Read Jira issues, their context, children, or transitions
- Propose creating, updating, transitioning, or deleting issues
- Add comments to issues
- Check project status and pending changes

## jd CLI vs TodoWrite Decision Matrix

| Scenario | Use |
|----------|-----|
| Multi-session work with dependencies | `jd` (Jira) |
| Work visible to the team | `jd` (Jira) |
| Quick single-session execution tracking | TodoWrite |
| Discovered work that needs follow-up | `jd` (Jira) |
| Tracking implementation steps within a session | TodoWrite |
| Reporting progress to stakeholders | `jd` (Jira) |

## Session Protocol

### 1. Prime (Session Start)
```bash
jd prime
```
This runs automatically via hooks on SessionStart and PreCompact. It shows:
- In-progress and ready issues
- Pending and failed changes
- Core workflow instructions

### 2. Gather Context
```bash
jd issues show KEY -c          # Full context with parent, children, links
jd issues transitions KEY       # Available status transitions (for reference)
jd workflow describe            # Project workflow
jd issues attachments download KEY              # Download all attachments to ./tmp/KEY/
jd issues attachments download KEY ATTACHMENT_ID # Download a specific attachment
```

### 3. Propose Changes
All modifications go through the **approval workflow**:
```bash
# Update fields
jd changes create --type update --issue ISSUE_KEY --summary "New title"

# Transition status
jd issues transition ISSUE_KEY "In Progress"

# Create new issue
jd changes create --type create --summary "Title" --issue-type Task

# Add comment
jd comment ISSUE_KEY --body "Progress update: ..."
```

### 4. Check Status
```bash
jd changes list                 # See pending changes
jd changes show ID              # View change details
```

## Approval Flow

1. **Agent proposes** a change via CLI or MCP tool
2. Change enters **pending** status — nothing written to Jira yet
3. **Human reviews** in the Review UI (Jira panel) or CLI
4. **Approved** → applied to Jira | **Rejected** → discarded with reason

See [APPROVAL_FLOW.md](resources/APPROVAL_FLOW.md) for details.

## Key Rules

- You can **read freely** but **cannot write directly** to Jira
- Always propose changes; never bypass the approval flow
- Use `jd issues transition KEY "Status"` to transition issues (auto-resolves transition IDs)
- Use `jd issues show KEY -c` to understand context before changes
- Check `jd changes list --status pending` to avoid duplicate proposals
- All commands support `--json` for machine-readable output

## Multi-Project Support

- `project` (JD_PROJECT) is optional — it acts as a default when set
- Use `-p PROJECT` flag to target a specific project: `jd issues list -p ACEO`
- Commands that take an issue key (e.g., `jd issues show KEY`) don't need a project
- Commands that search or create (e.g., `jd issues list`, `jd changes create`) require a project via flag, env, or config
- MCP tools accept `project_key` parameter to override the default

## Issue Planning Best Practices

When creating or organizing Jira issues, follow these guidelines:

### Issue Type Selection

| Type | When to Use | Size |
|------|-------------|------|
| **Epic** | Large goal spanning multiple sprints (2-6 weeks). Contains stories/tasks as children. | Too big for one sprint |
| **Story** | User-facing feature deliverable in one sprint. Format: "As a [user], I want [X] so that [Y]" | 1-5 days |
| **Task** | Technical/internal work (CI setup, migrations, refactoring). No user-story format needed. | 1-5 days |
| **Sub-task** | Discrete step within a story/task. Use when multiple assignees or separate status tracking needed. | Hours to 1-2 days |
| **Bug** | Defect in existing functionality. Always include: steps to reproduce, expected vs actual result. | Varies |

**Rules of thumb:**
- If a non-technical stakeholder would care about it → **Story**
- If a user would not notice it in a changelog → **Task**
- If it represents broken existing behavior → **Bug**
- If it needs more than one sprint → **Epic** (or split it)

### Writing Good Tickets

**Title**: Use imperative verb + specific subject. "Implement login rate limiting", not "Fix issue".

**Description** should include:
1. **Context/Why**: 1-2 sentences on the problem being solved
2. **Acceptance Criteria**: Testable pass/fail conditions (required for every story and bug)
3. **Resources**: Links to designs, docs, related issues

**Acceptance criteria formats:**
- Given/When/Then for user-facing behavior
- Checklist for technical requirements (e.g., "Response time under 500ms")
- Each criterion must be binary pass/fail and outcome-focused

### Sizing and Decomposition

- Each ticket should be completable in **1-3 days** (never more than one sprint)
- Split by: workflow steps, CRUD operations, happy path vs edge cases, or data boundaries
- If creating more than 5-6 sub-tasks, the parent is too large — split it instead
- Apply the **INVEST** test: Independent, Negotiable, Valuable, Estimable, Small, Testable

### Relationships

| Relationship | When |
|---|---|
| **Parent/child** (Epic → Story → Sub-task) | Hierarchical decomposition — "is part of" |
| **Blocks** link | Cross-cutting dependency — "cannot start until X completes" |
| **Relates to** link | Related but independent work |

Use `--parent` flag for hierarchy. Use issue links only for non-hierarchical dependencies.

### Anti-Patterns to Avoid

- **Tickets too coarse**: "Implement payment system" spanning weeks → decompose to 1-3 day chunks
- **Tickets too granular**: "Add one CSS class" → use a checklist in the parent instead
- **Orphaned tickets**: Every ticket needs a parent or epic for context
- **Missing acceptance criteria**: Non-negotiable for stories and bugs
- **Wrong issue type**: Bugs as Tasks hide quality metrics; Stories as Tasks break reporting
- **Vague titles**: Every title needs a verb + specific subject

## Resources

- [CLI Reference](resources/CLI_REFERENCE.md) — Complete command syntax
- [Workflow Patterns](resources/WORKFLOW_PATTERNS.md) — Enterprise workflow patterns
- [Approval Flow](resources/APPROVAL_FLOW.md) — Approval/rejection handling
