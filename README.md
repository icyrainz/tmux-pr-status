# tmux-pr-status

A tmux plugin that shows GitHub PR status indicators in your status bar.

## Features

- Shows PR check status for the current branch (CI pass/fail/pending)
- Shows review decision (approved, changes requested)
- Supports git worktrees — each worktree window gets its own indicator
- Skips main/master/develop branches
- Runs as a background daemon with configurable poll interval

## Status indicators

| Indicator | Meaning |
|-----------|---------|
| `●` (blue) | PR open, checks running or no review yet |
| `✓` (green) | PR approved |
| `✗` (red) | Checks failed or changes requested |
| `⟳` (yellow) | Checks pending |
| `✓` (gray) | PR merged |

## Requirements

- [GitHub CLI (`gh`)](https://cli.github.com/) — authenticated
- tmux 3.0+

## Installation with TPM

Add to your `tmux.conf`:

```tmux
set -g @plugin 'icyrainz/tmux-pr-status'
```

Then press `prefix + I` to install.

## Usage in status bar

Use these format variables in your tmux status bar:

```tmux
# Session-level PR indicator (active window's branch)
#{E:@pr-session-indicator}

# Window-level PR indicator (for worktree windows)
#{E:@pr-indicator}
```

## Configuration

The daemon polls every 60 seconds by default. This is currently configured in `pr-status.tmux`.
