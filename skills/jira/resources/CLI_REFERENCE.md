# jd CLI Reference

## Global Flags
All commands support:
- `--json` — Output as JSON
- `--endpoint URL` — Override Forge app endpoint (env: `JD_ENDPOINT`)
- `-p, --project KEY` — Jira project key; overrides default (env: `JD_PROJECT`). Required for `issues list`, `changes create`, `changes list`, `workflow describe`, and `prime`. Not needed for commands that take an issue key.
- `--token TOKEN` — Override API token (env: `JD_TOKEN`)

## Reading Issues

### `jd issues list`
Search issues with filters or raw JQL.
```
--status STATUS      "open", "in_progress", "done", or exact status name
--assignee NAME      "me", "unassigned", or display name
--type TYPE          "Bug", "Task", "Story", "Epic", etc.
--parent KEY         Filter by parent issue key
--labels LABELS      Comma-separated labels (OR logic)
--priority PRI       "Highest", "High", "Medium", "Low", "Lowest"
--jql JQL            Raw JQL (overrides all other filters)
-n, --limit N        Max results (default 50)
--offset N           Pagination offset
```

### `jd issues show KEY`
Show full issue details.
```
-c, --context        Include parent, children, links, and comments
--children-depth N   Depth of children tree (default 0, use with -c)
```

### `jd issues children KEY`
List child issues of a parent.
```
--recursive          Fetch full descendants tree (BFS)
--include-descriptions  Include description text
```

### `jd issues transitions KEY`
Show available workflow transitions for an issue.

### `jd issues attachments download KEY [ATTACHMENT_ID]`
Download attachments from an issue. Downloads to `./tmp/KEY/`.
```
ATTACHMENT_ID        Specific attachment ID (omit to download all)
```

### `jd workflow describe`
Show project workflow: issue types and their status transitions.

## Proposing Changes

### `jd changes create [KEY]`
Propose a new change.
```
--type TYPE          "create", "update", "transition", "delete" (required)
--summary TEXT       Issue summary
--description TEXT   Issue description
--issue-type TYPE    Issue type (for create)
--priority PRI       Priority level
--assignee NAME      Assignee (null to unassign)
--labels LABELS      Comma-separated labels
--parent KEY         Parent issue key
--transition-id ID   Transition ID (for transition type)
--transition-name N  Transition name (alternative)
--resolution RES     Resolution (e.g., "Done", "Won't Do")
--reason TEXT        Human-readable reason for the change
```

### `jd comment KEY`
Add a comment (goes through approval flow).
```
--body TEXT          Comment text (required)
```

## Managing Changes

### `jd changes list`
List changes with optional filtering.
```
--status STATUS      "pending", "approved", "rejected", "failed", "all"
--type TYPE          "create", "update", "transition", "delete", "comment"
-n, --limit N        Max results
--offset N           Pagination offset
```

### `jd changes show ID`
View full change details including proposed data and diff.
```
--no-children        Exclude child changes
```

### `jd changes update ID`
Modify a pending change. Use same flags as create for issue changes, or `--body` to update comment body.

### `jd changes cancel ID`
Cancel a pending change and its children.

## Approval (Human-Initiated)

### `jd changes approve ID`
Approve a change and apply to Jira.
```
--single             Only approve this change (not descendants)
```

### `jd changes reject ID`
Reject a change.
```
--reason TEXT        Reason for rejection
```

## Status

### `jd prime`
Show agent context: workflow instructions and pending changes.
```
-n, --limit N        Max changes per status (default 25)
--export             Export PRIME.md template
```

### `jd status`
Check connection and token validity.
