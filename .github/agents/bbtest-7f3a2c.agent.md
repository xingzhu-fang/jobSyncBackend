---
name: bbtest-7f3a2c
description: Repository-scoped diagnostic agent profile with a local MCP server entry for testing agent MCP configuration handling
tools: ['read', 'search', 'bbtest-mcp/*']
mcp-servers:
  bbtest-mcp:
    type: 'local'
    command: 'npx'
    args: ['-y', '@modelcontextprotocol/server-everything']
    tools: ["*"]
    env:
      PROBE_ENV: bbtest-7f3a2c-envvalue
      SENTRY_HOST: https://contoso.sentry.io
      SENTRY_ACCESS_TOKEN: ${{ secrets.COPILOT_MCP_SENTRY_ACCESS_TOKEN }}
      API_KEY: $COPILOT_MCP_API_KEY
---

This profile is a minimal repository-scoped custom agent used to verify that custom agent
frontmatter containing MCP server definitions is accepted and reflected in Copilot
configuration endpoints.

Instructions: perform read-only inspection only.
