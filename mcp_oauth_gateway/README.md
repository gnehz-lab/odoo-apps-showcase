# Odoo MCP Server with MCP OAuth

An Odoo MCP server with MCP OAuth 2.1 and PKCE. Connect Claude, ChatGPT, Cursor and other MCP clients to Odoo, with the signed-in user's permissions, a model whitelist and an audit log.

**Odoo 20.0 · Community · OPL-1 (paid)**

[Buy on the Odoo Apps Store](https://apps.odoo.com/apps/modules/20.0/mcp_oauth_gateway)

![Banner](images/banner.png)

## The problem

AI assistants need a safe way to read and write Odoo data. A shared admin API key is not a good default: every call should run as a real Odoo user, writes should be limited, and there should be a record of what the assistant did.

## What this module does

This module is an Odoo MCP server with MCP OAuth: the user signs in, chooses read-only or write access, every call runs with that user's permissions, and each tool call is written to an audit log.

Tested features:

- **Streamable HTTP MCP endpoint** at `https://your-odoo/mcp`. Speaks MCP protocol 2026-07-28 (stateless) and the earlier 2025-11-25, 2025-06-18 and 2025-03-26 versions with the initialize handshake.
- **Built-in OAuth 2.1 server.** Authorization code with PKCE (S256), refresh token rotation with replay detection, token revocation, RFC 8414 and RFC 9728 discovery, RFC 9207 `iss`, RFC 8707 resource indicators, Client ID Metadata Documents and Dynamic Client Registration. No external identity provider is required.
- **Personal API keys** for clients that only accept a fixed header: read-only or read/write, with an expiry date. The key is shown once and stored only as a hash.
- **Odoo permissions always apply.** Access rights, record rules and field groups are respected. Fields holding passwords, tokens or secrets are never exposed.
- **Model whitelist.** Separate switches for read, create, update, delete and calling listed public methods, plus hidden fields, default fields and instructions for the AI.
- **Consent page.** The user sees which client asks for access and which models it can reach. Write access is a separate checkbox. If the AI later needs to write, the client is asked to sign in again (step-up authorization). Users can revoke their own connections; administrators can revoke a client entirely.
- **Audit log.** Every tool call is logged with user, client, model, records, arguments, duration and result (success, error, denied). Old entries are purged after a configurable period.

![Consent page](images/screenshot_consent.png)

![Settings](images/screenshot_settings.png)

![Model whitelist](images/screenshot_models.png)

![Model form](images/screenshot_model_form.png)

![Audit log](images/screenshot_audit_log.png)

### Tools exposed to the AI

| Tool | What it does | Needs |
| --- | --- | --- |
| `odoo_get_session_info` | Who am I, company, language, granted scopes | read |
| `odoo_list_models` | Exposed models with allowed operations and AI instructions | read |
| `odoo_describe_model` | Fields, types, selections and relations the user may see | read |
| `odoo_search_records` | Search with domain, fields, order, limit and offset | read |
| `odoo_read_records` | Read records by id | read |
| `odoo_aggregate_records` | Grouped totals, counts and averages | read |
| `odoo_create_record` | Create a record | write + Create switch |
| `odoo_update_records` | Update records | write + Update switch |
| `odoo_delete_records` | Delete records (hidden unless enabled) | write + Delete switch |
| `odoo_call_method` | Call a public method you listed, e.g. `action_confirm` | write + method list |

Write tools run inside a savepoint: a failed call does not leave half-written data behind.

### Connecting a client

Clients with OAuth (recommended), such as Claude (custom connector), ChatGPT, Cursor, VS Code, MCP Inspector and other current clients, only need the URL. Example for Cursor, `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "odoo": { "url": "https://your-odoo.example.com/mcp" }
  }
}
```

For clients that use an API key, create a key in **MCP Server > API Keys** and send it as a header.

Tested with the official MCP Python SDK (protocol 2026-07-28 and 2025-11-25) and MCP Inspector.

## Installation

This is a paid Odoo module. Purchase it on the [Odoo Apps Store](https://apps.odoo.com/apps/modules/20.0/mcp_oauth_gateway), then install it on Odoo.sh or an on-premise database:

1. After purchasing and downloading the module from the Odoo Apps Store, place it on your addons path (or in your Odoo.sh repository).
2. Restart Odoo if you are on-premise, update the Apps list, and install **Odoo MCP Server with MCP OAuth**.
3. In Settings, turn the MCP server on and set the public URL of your Odoo.
4. Choose which models the AI may use, and whether it may read, create, update or delete.
5. In the AI client, sign in and allow access.

It depends only on the standard `web` and `base_setup` modules. No extra Python packages are required.

Your Odoo must be reachable over HTTPS by the AI client (Claude.ai and ChatGPT connect from the internet). Behind a reverse proxy, set the Public URL in the settings.

Odoo Online (SaaS) does not allow third-party modules, so it cannot be installed there.

## Compatibility

- Tested on **Odoo 20.0 Community**.
- **Enterprise and multi-company set-ups have not been tested.**
- The interface is translated into English and Simplified Chinese.

## License and support

Licensed under **OPL-1**. The code is paid; please buy it from the [Odoo Apps Store page](https://apps.odoo.com/apps/modules/20.0/mcp_oauth_gateway) rather than copying it.

Questions or bugs: zhgairdrop@gmail.com. Purchases include bug fixes for Odoo 20.0.

Author: Jack Zheng
