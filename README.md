# homebrew-mcp-desk

Homebrew tap for [MCP Desk](https://github.com/xprwx92k2k-commits/mcp-desk) — a native macOS control panel for MCP servers.

```bash
brew tap xprwx92k2k-commits/mcp-desk
brew install --cask mcp-desk
```

The build is ad-hoc signed, not notarized. On first launch use right-click → Open, or:

```bash
xattr -dr com.apple.quarantine /Applications/MCPDesk.app
```
