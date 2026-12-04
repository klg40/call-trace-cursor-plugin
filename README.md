# Call Trace for Cursor

Find a call in your Call Trace workspace, check whether its transcript is ready, and read the redacted text in Cursor.

## Install

To install the plugin locally, run these commands on macOS or Linux, then run **Developer: Reload Window** in Cursor.

```sh
mkdir -p ~/.cursor/plugins/local
git clone https://github.com/klg40/call-trace-cursor-plugin.git ~/.cursor/plugins/local/call-trace
```

You can also connect the same MCP server directly from the [Call Trace connection guide](https://www.call-trace.com/en/mcp). Choose **Cursor** and follow the install link.

When Cursor prompts you to connect, sign in to Call Trace as a workspace administrator. Confirm the company shown on the consent screen and approve read-only access.

## Available tools

| Tool | Purpose |
| --- | --- |
| `search_calls` | List calls by recording reference, processing status, queue, or date range. |
| `get_call` | Look up a call ID to see its status, queue, creation time, and transcript availability. |
| `get_transcript` | Read the text for a specific call ID. Call Trace redacts common email, phone, payment, government ID, and credential patterns before returning the text. |

## Example prompts

- “List my five most recent completed calls.”
- “Is the transcript available for call `<call ID>`?”
- “Show me the redacted transcript for that call.”

## Security

Cursor connects directly to `https://www.call-trace.com/mcp` using Streamable HTTP and OAuth with PKCE. The `analysis:read` scope permits reads only within the company that authorized the connection. A workspace administrator can revoke access in **Call Trace → Integrations**.

- [Privacy policy](https://www.call-trace.com/privacy)
- [Terms of service](https://www.call-trace.com/terms)
- [Support](mailto:support@call-trace.com)

## License

MIT
