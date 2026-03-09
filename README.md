# How to use it

## init

`uv install`

## start server

```bash
# start server in SSE mode which support authentication
fastmcp run main.py:mcp --transport http --port 3001
```

## start MCP Inspector

```bash
npx @modelcontextprotocol/inspector
```

copy the test token in server log, paste the token into then authentication 'Bearer' section in MCP Inspector