# Workflow Patterns

## Standard Issue Lifecycle

### Reading Before Writing
Always gather context before proposing changes:
```bash
# Understand the issue
jd issues show PROJ-123 -c

# Check available transitions
jd issues transitions PROJ-123

# See project workflow
jd workflow describe
```

### Creating Issues with Hierarchy
Create parent + children atomically:
```bash
jd changes create --type create \
  --summary "Epic: User Authentication" \
  --issue-type Epic \
  --children '[
    {"summary": "Implement login flow", "issueType": "Story"},
    {"summary": "Add password reset", "issueType": "Story"},
    {"summary": "Write auth tests", "issueType": "Task"}
  ]'
```

### Transitioning Issues
```bash
# Get available transitions
jd issues transitions PROJ-123 --json

# Propose transition
jd changes create --type transition --issue PROJ-123 \
  --transition-id 31 \
  --reason "Implementation complete, ready for review"
```

### Updating Multiple Fields
```bash
jd changes create --type update --issue PROJ-123 \
  --summary "Updated title" \
  --priority High \
  --labels "backend,urgent" \
  --reason "Reprioritizing based on customer feedback"
```

## Compound Operations

### Move to In Progress + Assign
```bash
# Transition
jd changes create --type transition --issue PROJ-123 \
  --transition-name "In Progress"

# Update assignee
jd changes create --type update --issue PROJ-123 \
  --assignee "John Smith"
```

### Create Issue with Links
```bash
jd changes create --type create \
  --summary "Fix login timeout" \
  --issue-type Bug \
  --links '[
    {"type": "is blocked by", "direction": "inward", "targetKey": "PROJ-100"},
    {"type": "relates to", "direction": "outward", "targetKey": "PROJ-99"}
  ]'
```

## Checking Pending Work
```bash
# See what's pending approval
jd changes list --status pending

# Check a specific change
jd changes show CHG-abc123

# Cancel if wrong
jd changes cancel CHG-abc123
```

## Session Workflow
```
1. jd prime                          # Get context
2. jd issues show KEY -c             # Read issue
3. jd changes create ...             # Propose change
4. jd changes list --status pending  # Verify proposal
5. [Human approves in Review UI]
6. jd issues show KEY                # Verify applied
```
