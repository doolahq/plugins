# doola

Form a US LLC or C-Corp with [doola](https://doola.com) from a conversation with your AI agent, in
any of the 50 states or DC. The plugin walks through entity type and state, company name, industry,
members or officers, ownership, payment and the state filing. It also answers questions about the
companies you already have with doola: formation and EIN status, documents, invoices, books,
compliance deadlines and tax filing status.

## What the plugin contains

One remote MCP server and nothing else. There are no hooks, commands, scripts or local binaries,
and the plugin runs no code on your machine.

| Server | URL | Transport |
|---|---|---|
| `doola` | `https://mcp.doola.com` | Streamable HTTP |

## What it sends and where

Every tool call goes to `https://mcp.doola.com`, doola's hosted MCP server. The plugin contacts no
other host. A call carries the arguments your agent passes to the tool, such as the company name,
the formation state, and the names, addresses and ownership of members or officers.

Two things never pass through the plugin or the chat:

- Card details. Payment happens on a Stripe checkout page that the server links to.
- Social Security Numbers. When one is needed for the EIN application, the server returns a link
  to a secure doola page where you type it yourself.

## Sign in

The server uses OAuth. The first tool call opens a browser where you sign in to your doola account
and approve access. Your agent stores and refreshes the tokens. To revoke access, remove the plugin
or disconnect it from your doola account settings.

## Install

```bash
claude plugin marketplace add doolahq/plugins
claude plugin install doola@doola
```

## Use

Ask your agent in plain language, for example:

- "Start a Wyoming LLC with doola."
- "Where is my EIN application?"
- "When is my annual report due?"

## Privacy and support

- Privacy policy: https://www.doola.com/privacy-policy/
- Support: support@doola.com
- Source: https://github.com/doolahq/plugins (MIT license)
