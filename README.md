# fixture-b28-malformed-output

Boots and lists the `echo` tool, but the tool handler returns
a raw string instead of MCP content blocks. The harness sees
output that does not conform to the MCP content schema.

## Install
```
npm install && npm run build
```
