# DocStar

DocStar turns your product's API into published docs that your users' AI assistants can read and call.
Your AI assistant can document each endpoint from your code, publish the docs, and give you one link to share. Your users' assistants then look up any endpoint and call your API with the exact URLs, fields and auth from your docs, so they don't guess.
Reading docs needs no account; changes need DocStar sign-in.

## MCP server

- URL: `https://mcp.docstar.io/mcp` (Streamable HTTP)
- Auth: OAuth 2.1 (PKCE, dynamic client registration); reading needs no account

When a tool needs a signed-in account, complete the browser sign-in that Gemini CLI opens. To sign in again, run `/mcp auth docstar`.

## Tools

The live tools from this server are:

- `search_docstar_docs`
- `get_docstar_api_docs`
- `call_any_api_of_docstar`
- `call_any_read_api_of_docstar`
- `list_collections`
- `get_mcp_server`
- `create_collection`
- `create_endpoint`
- `update_endpoint`
- `create_page`
- `publish_pages`
- `list_collection_pages`
- `send_feedback_to_docstar`
- `quickstart-docstar`

Use only these tools. Do not assume other capabilities.

## Links

- Website: https://docstar.io
- Product MCP repo: https://github.com/swayammaheshwari/docstar-mcp
