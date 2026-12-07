# Usual MCP server

Connect Claude, Cursor or any MCP client to [Usual](https://usual.so/?utm_source=github&utm_campaign=mcp), client document collection for US tax and CPA firms (bookkeepers use it the same way). Your assistant can look up clients and checklists, send a request, and tell you exactly what a client still owes.

> "Send the Garcias the 1040 organizer, due February 15."
> "What is Dee still missing for October?"
> "Which requests have files waiting for my review?"

Once a request is sent, Usual does the rest: the client gets a link that opens on any phone with no login, can reply to the email with files attached, and gets reminders on your schedule until everything is in.

## Connect

It's a remote server. Nothing to install.

| | |
|---|---|
| URL | `https://api.usual.so/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth sign-in, or `Authorization: Bearer usl_…` |

In assistants that sign in (ChatGPT, Claude), add the URL as a connector: an owner or admin signs in, picks the firm and allows it. For clients that take a header:

1. In Usual, open **Settings › Developers**. Under **API tokens**, name it (for example "Claude") and press **Create token**. Copy it; it isn't shown again.
2. Add the server to your client.

**Claude Code**

```sh
claude mcp add --transport http usual https://api.usual.so/mcp --header "Authorization: Bearer usl_YOUR_TOKEN"
```

**Cursor** (`~/.cursor/mcp.json`) and other clients that take a URL and headers

```json
{
  "mcpServers": {
    "usual": {
      "url": "https://api.usual.so/mcp",
      "headers": { "Authorization": "Bearer usl_YOUR_TOKEN" }
    }
  }
}
```

**Clients that only run local servers** (Claude Desktop config, for example), through [mcp-remote](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "usual": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.usual.so/mcp", "--header", "Authorization: Bearer usl_YOUR_TOKEN"]
    }
  }
}
```

## Tools

| Tool | What it does | Changes anything |
| --- | --- | --- |
| `whoami` | The firm the token belongs to | No |
| `list_clients` | Clients that aren't archived, with their id, name and email; `search` narrows by name or email | No |
| `add_client` | Adds a person or business with the contact who gets requests | Yes |
| `list_checklists` | Your checklists and the built-in library; `search` narrows by name or category | No |
| `list_requests` | Requests with how many required items are in and how many wait for review; `scope` is `active`, `completed` or `archived` | No |
| `get_request` | One request, item by item: todo, submitted, approved, sent back and so on | No |
| `send_request` | Creates a request with a due date, from a checklist (`templateId`) or from items written for this client only (`items` and `name`); `send: true` emails the client now, `send: false` keeps a draft | Yes, and `send: true` emails your client |
| `get_checklist` | One checklist, item by item: title, type, step and whether it's required; `full: true` adds the complete structure with conditions | No |
| `create_checklist` | Saves a checklist from items, or copies one (`basedOn`, such as a built-in) for you to change | Yes |
| `update_checklist` | Renames a checklist or rewrites its items. Requests already sent keep the version they went out with | Yes |
| `delete_checklist` | Deletes one of your own checklists. Requests already sent from it stay | Yes, deletes |
| `add_items` | Adds items to a request already made; `notifyClient: true` emails the client that it changed | Yes |
| `review_item` | Accepts an item, or sends it back with a message the client is emailed | Yes, and a return emails your client |
| `remind_client` | Emails the client a reminder now for what's still missing | Yes, emails your client |

Full reference: [usual.so/docs/mcp](https://usual.so/docs/mcp/).

## Safety

- The token acts with its creator's access, through Usual's [public API](https://api.usual.so/v1/openapi.json). Revoke it in **Settings › Developers** and anything using it stops at once.
- The tools return names, statuses and dates. Client files, answers and tax IDs never go to the assistant.
- `send_request` with `send: true`, `add_items` with `notifyClient: true`, `review_item` returns and `remind_client` email your client. The server tells assistants to send only when you asked; keep your client's approval prompts on.
- The one tool that deletes is `delete_checklist`, which removes your own checklist. Requests already sent from it stay.

## Free

Usual is free for 10 active clients with unlimited requests, the API and this server included. There is no trial. Paid plans: [usual.so/pricing](https://usual.so/pricing/). [Start free](https://app.usual.so/sign-up?utm_source=github&utm_campaign=mcp).

The checklists themselves are open: [Usual-so/client-document-checklists](https://github.com/Usual-so/client-document-checklists).

Questions: support@usual.so
