# Migration Guide

This guide helps you migrate from the old Claude/Cursor-specific structure to the new agnostic structure.

## What Changed?

### Old Structure (DEPRECATED)
```
claude-sub-agents/
├── claude/
│   └── agents/
│       ├── clickup-refiner.md
│       ├── code-reviewer.md
│       └── ...
└── cursor/
    └── rules/
        ├── engineer-principles.md
        ├── security-standards.md
        └── ...
```

### New Structure (Current)
```
claude-sub-agents/
├── agents/                    # Agnostic agents (from claude/agents/)
│   ├── clickup-refiner.md
│   ├── code-reviewer.md
│   └── ...
├── rules/                     # Agnostic rules (from cursor/rules/)
│   ├── engineer-principles.md
│   ├── security-standards.md
│   └── ...
├── mcp/                       # Platform-agnostic MCP config
│   └── config.json
└── docs/                      # Platform-specific documentation
    ├── claude/
    │   └── setup.md
    └── cursor/
        └── setup.md
```

## Migration Steps

### For Claude Code Users

#### 1. Update Symlink

If you have an existing symlink pointing to the old location:

```bash
# Remove old symlink
rm ~/.claude/agents

# Create new symlink pointing to agnostic agents
cd /path/to/claude-sub-agents
ln -sf "$(pwd)/agents" ~/.claude/agents

# Verify
ls -la ~/.claude/agents
# Should show: agents -> /path/to/claude-sub-agents/agents
```

#### 2. Update MCP Configuration (Optional)

If you were using a custom MCP config:

```bash
# Backup existing config
cp ~/.claude/mcp.json ~/.claude/mcp.json.backup

# Use new template as reference
cat mcp/config.json
# Merge your custom settings with the new template
```

#### 3. Verify Agents Work

Test in Claude Code:

```
"Please refine this ClickUp task: https://app.clickup.com/t/12345678"
```

Claude should automatically use the `clickup-refiner` agent.

### For Cursor IDE Users

#### 1. Update .cursorrules References

If you were referencing the old structure:

**Old**:
```bash
cat cursor/rules/engineer-principles.md > .cursorrules
```

**New**:
```bash
cat rules/engineer-principles.md > .cursorrules
```

#### 2. Update Project-Specific Rules

If you have projects with rules:

```bash
# In your project directory
cd ~/your-project

# Update .cursorrules with new paths
cat ~/path/to/claude-sub-agents/rules/engineer-principles.md > .cursorrules
cat ~/path/to/claude-sub-agents/rules/security-standards.md >> .cursorrules
```

#### 3. Update Symlinks (If Using)

If you were symlinking rules:

```bash
# Remove old symlink
rm .cursor/rules

# Create new symlink
ln -sf ~/path/to/claude-sub-agents/rules .cursor/rules
```

### For Custom Integrations

If you built custom integrations:

#### 1. Update File Paths

**Old**:
```python
agent_path = os.path.expanduser("~/.claude/agents/claude/agents/code-reviewer.md")
```

**New**:
```python
agent_path = os.path.expanduser("~/.claude/agents/code-reviewer.md")
```

#### 2. Update Rule References

**Old**:
```javascript
const rulePath = path.join(__dirname, 'cursor/rules/engineer-principles.md');
```

**New**:
```javascript
const rulePath = path.join(__dirname, 'rules/engineer-principles.md');
```

## Backward Compatibility

### Legacy Directories Still Work

The old `claude/` and `cursor/` directories are still present for backward compatibility, but they are **DEPRECATED** and will be removed in a future version.

**DO NOT** create new files in these directories.

### Grace Period

We will maintain the old structure for **3 months** before removing it entirely:
- **Now - Month 1**: Both structures work, migration recommended
- **Month 1-2**: Warnings added to old structure
- **Month 2-3**: Final migration notices
- **Month 3+**: Old structure removed

## Troubleshooting

### Agents Not Found in Claude Code

**Problem**: Agent not found when using Task tool

**Solution**:
```bash
# Verify symlink exists and points to correct location
ls -la ~/.claude/agents

# Should show: agents -> /path/to/claude-sub-agents/agents

# If broken, recreate:
rm ~/.claude/agents
cd /path/to/claude-sub-agents
ln -sf "$(pwd)/agents" ~/.claude/agents
```

### Rules Not Applied in Cursor

**Problem**: Rules not being applied in Cursor IDE

**Solution**:
```bash
# Verify .cursorrules exists in project root
ls -la .cursorrules

# Recreate with new paths
cd ~/your-project
cat ~/path/to/claude-sub-agents/rules/engineer-principles.md > .cursorrules

# Restart Cursor IDE
```

### MCP Servers Not Loading

**Problem**: MCP servers fail to load

**Solution**:
```bash
# Verify MCP config exists
cat ~/.claude/mcp.json

# Check environment variables are set
echo $CLICKUP_API_KEY
echo $GITHUB_TOKEN

# Test MCP server manually
npx -y @modelcontextprotocol/server-clickup
```

### Old Paths in Documentation

**Problem**: Documentation references old paths

**Solution**: All documentation has been updated. If you find old paths:
1. Report via GitHub Issues
2. Use find/replace to update:
   ```bash
   # Replace old paths in your scripts
   sed -i 's/claude\/agents/agents/g' your-script.sh
   sed -i 's/cursor\/rules/rules/g' your-script.sh
   ```

## Benefits of Migration

### For Everyone
- ✅ Single source of truth for agents and rules
- ✅ Easier maintenance and updates
- ✅ Works across multiple platforms
- ✅ Better documentation structure
- ✅ Standardized configuration

### For Claude Code Users
- ✅ Simpler symlink setup
- ✅ Cleaner agent paths
- ✅ Better MCP configuration

### For Cursor IDE Users
- ✅ Easier rule management
- ✅ Can use agents as context
- ✅ Simplified project setup

### For Multi-Platform Users
- ✅ Same files work everywhere
- ✅ No duplication between platforms
- ✅ Consistent experience

## Validation Checklist

After migration, verify:

- [ ] Agents work in Claude Code
  ```bash
  # Test clickup-refiner
  "Refine this task: https://app.clickup.com/t/123"
  ```

- [ ] Rules work in Cursor
  ```bash
  # Verify .cursorrules exists
  cat .cursorrules | head -20
  ```

- [ ] MCP servers load correctly
  ```bash
  # Check Claude Code MCP status
  # Should show connected servers
  ```

- [ ] Symlinks point to new locations
  ```bash
  ls -la ~/.claude/agents
  # Should show: agents -> /path/to/claude-sub-agents/agents
  ```

- [ ] Documentation is updated
  ```bash
  # Check for old paths in your scripts
  grep -r "claude/agents" ~/your-scripts/
  grep -r "cursor/rules" ~/your-scripts/
  ```

## Getting Help

If you encounter issues during migration:

1. **Check Documentation**: See [docs/claude/setup.md](docs/claude/setup.md) or [docs/cursor/setup.md](docs/cursor/setup.md)
2. **Search Issues**: [GitHub Issues](https://github.com/your-org/claude-sub-agents/issues)
3. **Create Issue**: If problem persists, create a new issue with:
   - Your platform (Claude Code, Cursor, etc.)
   - Error messages
   - Steps you've taken
   - Current directory structure

## Next Steps

After successful migration:

1. **Update Your Projects**: Migrate all projects using the old structure
2. **Update Scripts**: Update any automation scripts with new paths
3. **Share with Team**: Inform team members about the migration
4. **Remove Old Symlinks**: Clean up old symlinks and references

## Timeline

| Date | Action |
|------|--------|
| Now | Migration guide released |
| Week 1-4 | Migration recommended |
| Week 5-8 | Deprecation warnings added |
| Week 9-12 | Final migration notices |
| Week 13+ | Old structure removed |

## Feedback

We value your feedback on the migration:

- **Easy?** Let us know what worked well
- **Difficult?** Tell us what was confusing
- **Missing?** Suggest improvements

[Create feedback issue](https://github.com/your-org/claude-sub-agents/issues/new?template=migration-feedback.md)

---

**Thank you for migrating to the new agnostic structure!** This change makes the repository more maintainable and accessible across different platforms.
