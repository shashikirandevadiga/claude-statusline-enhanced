# claude-statusline-enhanced

An enhanced statusline for [Claude Code](https://claude.ai/code), built on top of [kamranahmedse/claude-statusline](https://github.com/kamranahmedse/claude-statusline).

## What's New

On top of the original current/weekly rate limit display, this version adds:

- **Extra usage tracking** — shows your paid overage spend (`$5.71/$20.00`) with a color-coded bar
- **Color thresholds** — all bars transition green → yellow → red based on usage (configurable)
- **Context window bar** — visual `●●●○○○○○` bar alongside the context percentage
- **Cache hit ratio** — shows how efficiently your prompts are leveraging Claude's caching (e.g. `cache 92%`)
- **Reset countdown** — "in 47m (2:30pm)" instead of just an absolute time
- **YOLO mode indicator** — red `⚠ YOLO` warning when running with `--dangerously-skip-permissions`
- **2x usage indicator** — shows `2x` on the CURRENT line when your plan's multiplier is active
- **Offline indicator** — shows `⚠ usage data unavailable` instead of silent failure
- **Narrow terminal support** — hides optional segments (cache, session timer) when terminal is < 80 cols
- **Git lock safety** — uses `--no-optional-locks` to prevent hangs on network drives

## Setup

**1. Copy the script**

```bash
curl -fsSL https://raw.githubusercontent.com/shashikirandevadiga/claude-statusline-enhanced/main/bin/statusline.sh \
  -o ~/.claude/statusline.sh && chmod +x ~/.claude/statusline.sh
```

**2. Update your Claude Code settings**

Add this to `~/.claude/settings.json`:

```json
"statusLine": {
  "type": "command",
  "command": "bash \"$HOME/.claude/statusline.sh\""
}
```

**3. Restart Claude Code**

## Dependencies

- **[jq](https://jqlang.github.io/jq/)** — JSON parsing
- **[curl](https://curl.se/)** — fetches rate limit data from the Anthropic API
- **[git](https://git-scm.com/)** — reads branch and dirty state

Install on macOS: `brew install jq`

## Customizable Thresholds

By default, bars turn yellow at 50% and red at 80%. Override in `~/.claude/settings.json`:

```json
"statusLine": {
  "type": "command",
  "command": "bash \"$HOME/.claude/statusline.sh\"",
  "warnThreshold": 40,
  "dangerThreshold": 70
}
```

## Credits

Built on top of [kamranahmedse/claude-statusline](https://github.com/kamranahmedse/claude-statusline) by [@kamranahmedse](https://github.com/kamranahmedse).

Extended by [Shashikiran Devadiga](https://github.com/shashikirandevadiga).

## License

MIT
