---
name: mcp-config-guard
description: Audit MCP client configs (.mcp.json, .cursor/mcp.json, .vscode/mcp.json, claude_desktop_config.json) and AI agent rule files (AGENTS.md, .cursorrules) for hardcoded secrets, unpinned npx/uvx supply-chain risks, SSRF, and prompt injection. Use when reviewing or hardening MCP configs or setting up CI SARIF scanning.
---

# MCP Config Guard

Run zero-dependency static security checks (`MCP001`-`MCP016`) across MCP client configurations and AI agent rule files using `CraftCamp1/mcp-config-guard` (MIT, Node.js >= 20).

## When to Use

- User adds or modifies `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, `claude_desktop_config.json`, or `mcp.yaml`
- User asks to audit `AGENTS.md` or `.cursorrules` for prompt injection or hidden Unicode characters
- User wants a GitHub Actions SARIF 2.1.0 security gate or pre-commit hook for MCP configs

## Instructions

1. Run the canonical GitHub CLI scan from the repository root:

```bash
npx -y github:CraftCamp1/mcp-config-guard .
```

2. For structured CI output or GitHub Code Scanning SARIF:

```bash
npx -y github:CraftCamp1/mcp-config-guard . --format json
npx -y github:CraftCamp1/mcp-config-guard . --format sarif > mcp-config-guard.sarif
```

3. Apply safe auto-fixes (missing timeouts, safer defaults) when requested:

```bash
npx -y github:CraftCamp1/mcp-config-guard . --fix
```

4. Add the GitHub Action to `.github/workflows/mcp-config-guard.yml`:

```yaml
name: MCP Config Security Audit
on: [push, pull_request]
permissions:
  contents: read
  security-events: write
jobs:
  mcp-config-guard:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: CraftCamp1/mcp-config-guard@v1
        with:
          path: .
          fail-on: error
          sarif-file: mcp-config-guard.sarif
```

5. Or add as a local `pre-commit` hook (`rev: v1.1.1`):

```yaml
repos:
  - repo: https://github.com/CraftCamp1/mcp-config-guard
    rev: v1.1.1
    hooks:
      - id: mcp-config-guard
```
