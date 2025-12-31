# .claude - Cross-Machine Configuration Sync

This Git repository synchronizes Claude Code configuration across machines using bash hooks.

**Features:**
- ✅ Pre-push hook: Syncs claude-code-projects changes before pushing
- ✅ Post-pull hook: Syncs .claude changes to claude-code-projects after pulling
- ✅ Git-based: Pure git sync, no iCloud/Google Drive dependencies
- ✅ Bidirectional: Changes sync both directions automatically

**Repository:** https://github.com/sellersessions/.claude

**Location:** `~/.claude/`

**Setup:**
```bash
git clone git@github.com:sellersessions/.claude.git ~/.claude
cd ~/.claude
chmod +x .git/hooks/*
```

**Configured Hooks:**
- `pre-push` - Syncs from claude-code-projects before push
- `post-pull` - Syncs to claude-code-projects after pull

See hook scripts for implementation details.

---
Created: 2025-12-31
Status: Active
