# Troubleshooting

## Connection Issues

### Error: Missing endpoint or endpoint unreachable

**Cause:** `JD_ENDPOINT` environment variable is not set, or the URL is incorrect.

**Check:**
```bash
echo $JD_ENDPOINT
jd status
```

**Fix:**
```bash
export JD_ENDPOINT=https://your-jira-instance.atlassian.net/jira-for-ai
jd status  # Should return "ok"
```

The endpoint must point to your Jira instance where the Forge app is deployed. Verify with your admin if unsure.

### Error: Connection timeout or HTTP error

**Cause:** The Forge app is not deployed, or the endpoint is correct but unreachable from your network.

**Fix:**
1. Confirm Forge app is deployed:
   ```bash
   forge list  # Shows deployed environments
   ```
2. Check your network/firewall
3. Verify endpoint URL matches your deployment:
   ```bash
   echo $JD_ENDPOINT
   ```

## Authentication Issues

### Error: HTTP 401 Unauthorized or "authentication failed"

**Cause:** `JD_TOKEN` is not set, expired, or malformed.

**Check:**
```bash
echo $JD_TOKEN
# Should output a token starting with jfa_
```

**Fix:**
1. Ensure token is set:
   ```bash
   export JD_TOKEN=jfa_your_token_here
   ```
2. If token is expired, regenerate it from the Jira app UI
3. Verify token format—must start with `jfa_`

### Error: HTTP 403 Forbidden

**Cause:** Token is valid but lacks permissions in the project.

**Fix:**
- Confirm your account has **Browse** and **Create** permissions
- If proposing transitions, ensure you have **Transition Issues** permission
- Contact your Jira admin to grant missing permissions

## Project Issues

### Error: HTTP 404 or "project not found"

**Cause:** `JD_PROJECT` is not set or the project key is wrong.

**Check:**
```bash
echo $JD_PROJECT
jd issues list  # Without -p, uses JD_PROJECT env var
```

**Fix:**
```bash
# List available projects
jd issues list --jql "project is not EMPTY" --limit 5

# Set correct project key
export JD_PROJECT=MYKEY
```

Project keys are case-sensitive and visible in Jira URLs (e.g., `https://jira.com/browse/MYKEY-123`).

### Error: Invalid project key

**Cause:** Project key contains invalid characters or doesn't exist.

**Fix:**
- Project keys must be alphanumeric and uppercase
- Verify the key in Jira under **Project Settings > Details**

## Change Errors

### Error: HTTP 409 Conflict

**Cause:** Issue was modified by someone else while you were proposing a change, or the change conflicts with the current state.

**Fix:**
1. Check the issue's current state:
   ```bash
   jd issues show KEY
   ```
2. Verify your proposed change is still valid
3. Cancel the conflicted change and create a new one:
   ```bash
   jd changes cancel CHG-id
   jd changes create --type update --issue KEY --summary "Updated value"
   ```

### Error: HTTP 429 Rate Limited

**Cause:** Too many API requests in a short time.

**Fix:**
- Wait a few seconds and retry
- Avoid making multiple CLI commands in rapid succession
- Batch operations when possible (create compound changes via Review UI)

### Error: HTTP 400 Bad Request with validation error

**Cause:** Invalid field value or malformed request.

**Examples:**
```bash
# Invalid transition ID
jd changes create --type transition --issue KEY --transition-id INVALID

# Missing required fields
jd changes create --type create  # Missing --summary

# Invalid priority
jd changes create --type update --issue KEY --priority "Ultra High"
```

**Fix:**
1. Check available values:
   ```bash
   jd issues transitions KEY      # For valid transition IDs
   jd workflow describe           # For valid priorities, issue types
   ```
2. Use exact values from the workflow
3. Verify field format (e.g., labels must be comma-separated without spaces)

### Error: Change apply failed (HTTP 500 or "internal error")

**Cause:** Rare backend issue, often temporary.

**Check:**
```bash
jd changes show CHG-id
```

**Fix:**
- Retry the approval after a few seconds
- If persistent, check Forge app logs
- Contact admin with the change ID for investigation

## MCP Server Issues

### Error: Server won't start or "command not found: jd"

**Cause:** CLI not installed or not in PATH.

**Fix:**
```bash
# Install CLI globally
npm install -g jd-cli

# Or use from project
cd jd-cli && npm link

# Verify
jd --version
```

### Error: "Missing environment variables" when starting MCP server

**Cause:** Required env vars (`JD_ENDPOINT`, `JD_TOKEN`, `JD_PROJECT`) are not set in the MCP server environment.

**Fix:**
1. Add to your shell profile (`.zshrc`, `.bashrc`, etc.):
   ```bash
   export JD_ENDPOINT=https://your-jira-instance.atlassian.net/jira-for-ai
   export JD_TOKEN=jfa_your_token
   export JD_PROJECT=MYKEY
   ```
2. Restart your terminal
3. Restart Claude Desktop

### Error: Claude Desktop shows "jd: command not found" in MCP logs

**Cause:** The `jd` command is not found in Claude Desktop's environment.

**Fix:**
1. Ensure CLI is installed globally:
   ```bash
   npm install -g jd-cli
   ```
2. Find the full path:
   ```bash
   which jd
   ```
3. Update Claude Desktop config (`~/.claude/claude_desktop_config.json`):
   ```json
   {
     "mcpServers": {
       "jd": {
         "command": "/usr/local/bin/jd",
         "args": ["mcp"]
       }
     }
   }
   ```
4. Restart Claude Desktop

### Error: "stdio transport error" or "broken pipe"

**Cause:** MCP server crashed or lost connection.

**Fix:**
1. Check for errors in Claude Desktop's MCP server logs
2. Verify env vars are set correctly
3. Restart Claude Desktop
4. If persistent, try reinstalling:
   ```bash
   npm uninstall -g jd-cli
   npm install -g jd-cli
   ```

## Common Mistakes

### Trying to write directly with `--summary` on non-existent issue

**Mistake:**
```bash
jd changes create --type create --summary "New issue"
# Without -p or JD_PROJECT set
```

**Fix:** Must specify project:
```bash
jd changes create -p MYKEY --type create --summary "New issue"
```

### Using `--json` but not parsing the output

**Mistake:**
```bash
jd changes create --type update --issue KEY --summary "Test" --json
# Output is JSON but you're grepping or cutting manually
```

**Fix:** Parse with proper JSON tools:
```bash
id=$(jd changes create --type update --issue KEY --summary "Test" --json | jq -r '.id')
echo "Created: $id"
```

### Forgetting to check available transitions before proposing

**Mistake:**
```bash
jd changes create --type transition --issue KEY --transition-id INVALID_ID
```

**Fix:** Always check first:
```bash
jd issues transitions KEY
# Then use the ID from the output
jd changes create --type transition --issue KEY --transition-id "11"
```

### Assuming changes apply immediately

**Mistake:**
```bash
jd changes create --type update --issue KEY --summary "Updated"
jd issues show KEY  # Still shows old summary
```

**Fix:** Changes require approval:
```bash
jd changes create --type update --issue KEY --summary "Updated"
jd changes list --status pending  # See pending changes
# (Human approves in Review UI or via CLI)
jd changes approve CHG-id
jd issues show KEY  # Now shows updated summary
```

### Passing multiple labels with spaces

**Mistake:**
```bash
jd changes create --type update --issue KEY --labels "bug, enhancement, help wanted"
```

**Fix:** Use no spaces in comma-separated list:
```bash
jd changes create --type update --issue KEY --labels "bug,enhancement,help-wanted"
```

### Not providing `--reason` for changes

**Mistake:**
```bash
jd changes create --type update --issue KEY --summary "Fixed typo"
# Reviewer doesn't know why
```

**Fix:** Always explain intent:
```bash
jd changes create --type update --issue KEY --summary "Fixed typo" --reason "Corrected spelling error in issue description"
```

## Getting Help

- Check `jd --help` or `jd COMMAND --help` for all available options
- Use `jd status` to verify connection and token
- Use `jd issues show KEY -c` to inspect issue state before proposing changes
- Review pending changes: `jd changes list --status pending`
- Check CLI logs for detailed error messages
