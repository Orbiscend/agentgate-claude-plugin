# Approval Flow

## Overview

All Jira modifications go through a human-in-the-loop approval workflow. This ensures AI agents cannot make unauthorized changes to your Jira project.

## Flow Diagram

```
Agent proposes change
        │
        ▼
   ┌─────────┐
   │ PENDING  │  ← Change created, nothing in Jira yet
   └────┬─────┘
        │
   Human reviews
        │
   ┌────┴────┐
   │         │
   ▼         ▼
┌──────┐  ┌──────────┐
│APPROVED│ │ REJECTED │
└───┬───┘  └──────────┘
    │         Change discarded
    ▼         with reason
Applied to Jira
    │
    ├── Success → resultIssueKey set
    │
    └── Failure → FAILED status
                  (retriable)
```

## Change Statuses

| Status | Meaning |
|--------|---------|
| `pending` | Waiting for human review |
| `approved` | Applied to Jira successfully |
| `rejected` | Human rejected with reason |
| `failed` | Apply failed (retriable) |
| `cancelled` | Agent or human cancelled |

## Hierarchical Changes

Some changes have parent-child relationships:
- Creating an Epic with Stories creates a parent change + child changes
- Approving a parent **with descendants** approves the whole tree
- Rejecting a parent cascades rejection to all children
- Cancelling a parent cascades cancellation to all children

## Review Interfaces

### Review UI (Jira Panel)
- Built into Jira as a Custom UI panel
- Shows pending changes with diff view
- One-click approve/reject

### CLI (Human-Initiated)
```bash
jd changes approve CHG-id    # Approve and apply
jd changes reject CHG-id --reason "..."  # Reject
```

## Agent Best Practices

1. **Check before proposing**: Use `jd changes list --status pending` to avoid duplicates
2. **Provide reasons**: Include `--reason` to help reviewers understand intent
3. **Verify after approval**: Use `jd issues show KEY` to confirm changes applied
4. **Handle rejections**: Check `jd changes list --status rejected` and adjust approach
5. **Don't retry blindly**: If a change fails, investigate with `jd changes show ID` before re-proposing
