# claude-model-switcher

Switch between Anthropic Claude and MiniMax M2.7 in Claude Code with one command.

## Quick Start

1. Find your Claude binary path:
```bash
which claude
```

2. Add these to your `~/.bashrc`:
```bash
# Claude with Anthropic (default - OAuth session)
claude() {
    unset ANTHROPIC_BASE_URL
    unset ANTHROPIC_AUTH_TOKEN
    unset ANTHROPIC_MODEL
    unset ANTHROPIC_DEFAULT_OPUS_MODEL
    unset ANTHROPIC_DEFAULT_SONNET_MODEL
    unset API_TIMEOUT_MS
    unset CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC
    command claude "$@"
}

# Claude with MiniMax M2.7
claude-mm() {
    export ANTHROPIC_BASE_URL="https://api.minimax.io/anthropic"
    export ANTHROPIC_AUTH_TOKEN="$MINIMAX_API_KEY"
    export ANTHROPIC_MODEL="MiniMax-M2.7"
    export ANTHROPIC_DEFAULT_OPUS_MODEL="MiniMax-M2.7"
    export ANTHROPIC_DEFAULT_SONNET_MODEL="MiniMax-M2.7"
    export API_TIMEOUT_MS="3000000"
    export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC="1"
    command claude "$@"
}
```

3. Set `MINIMAX_API_KEY` in your environment

## Usage

```bash
claude                    # Use Anthropic Claude (OAuth)
claude-mm                 # Use MiniMax M2.7
claude-mm write a test    # MiniMax with args
```

## Requirements

- [MiniMax Token Plan](https://platform.minimax.io/subscribe/token-plan) API key
- Anthropic OAuth session for default Claude
- `claude` binary in PATH (auto-detected via `which claude`)