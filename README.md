# ai-toolkit

A collection of standalone scripts (shell, Node.js, etc.) designed to be added to your `$PATH` for quick command-line access.

## Installation

Clone this repository and add it to your `$PATH`:

```bash
git clone https://github.com/yourusername/ai-toolkit.git
export PATH="$PATH:$(cd ai-toolkit && pwd)/bin"
```

Or add to your shell profile (~/.bashrc, ~/.zshrc, etc.):

```bash
export PATH="$PATH:/path/to/ai-toolkit/bin"
```

## Scripts

### Shell Scripts
- Located in `bin/` directory
- Make scripts executable: `chmod +x bin/*.sh`

### Node.js Scripts
- Located in `node-scripts/` directory
- Require Node.js to be installed

## Development

To add new scripts:
1. Create your script in the appropriate directory
2. Make it executable: `chmod +x`
3. Test it locally
4. Update this README

## License

MIT
