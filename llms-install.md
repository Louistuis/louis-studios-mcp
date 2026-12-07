# Connecting the Louis Studios designer

This is a hosted MCP server. There is nothing to clone, build or run.

1. Ask the user for their Louis Studios agent key. It starts with `lsk_`. If they have none, send
   them to https://studios.lou15.com/account (Agent access). A free account works. Never invent a
   key.
2. Add a remote MCP server to the user's MCP settings:
   - Name: `louis-studios`
   - URL: `https://studios.lou15.com/mcp`
   - Transport: Streamable HTTP
   - Header: `Authorization: Bearer <the key>`
3. Check it: `tools/list` should return 26 tools, and `account_status` should name the account.
4. To design a site, call `design_options` with the brief and show the user the three directions.

Planning, directions, previews and page layouts cost nothing. Each installed component costs
coins from the user's account, so install only what the site will use and say the price first
when unsure.
