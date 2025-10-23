# Homebrew CConductor Tap

This file should be used as README.md in the homebrew-cconductor tap repository.

Repository: https://github.com/yaniv-golan/homebrew-cconductor

---

# Homebrew CConductor

This tap provides the CConductor formula for Homebrew.

## Installation

```bash
# Add tap
brew tap yaniv-golan/cconductor

# Install CConductor
brew install cconductor

# Install Claude Code CLI (required)
npm install -g @anthropic-ai/claude-code

# Set up authentication
mkdir -p ~/.config/claude
cat > ~/.config/claude/config.json << 'EOF'
{
  "api_key": "your_anthropic_api_key_here"
}
EOF

# Start researching
cconductor "What is quantum computing?"
```

## Updating

```bash
brew update
brew upgrade cconductor
```

## Documentation

See the [main repository](https://github.com/yaniv-golan/cconductor) for complete documentation.

## Issues

For issues with the formula, please open an issue in this repository.

For issues with CConductor itself, please use the [main repository](https://github.com/yaniv-golan/cconductor/issues).

