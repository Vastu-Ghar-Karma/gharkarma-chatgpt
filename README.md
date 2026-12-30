# GharKarma for ChatGPT and Claude

The GharKarma plugin: your day's follow-ups, clients and opportunities,
properties for sale and the buyers they fit, and draft replies to clients in
the inbox, from a chat in ChatGPT or Claude. People with Accounts access can
also look up the company's cashflow and record entries in it. It signs in with
your GharKarma login and can do only what that login allows.

## Before you connect

GharKarma holds client names, phone numbers and messages, and the company's own
accounts. Turn off model training first, so your chats with GharKarma aren't used to train the AI:

- ChatGPT: **Settings › Data controls**, turn off **Improve the model for everyone**.
- Claude: **Settings › Privacy**, turn off **Help improve Claude**.

## Say what you do

Start with "I'm in sales, what should I start with?" There is a playbook for
sales, the inbox, the property desk, projects and site, accounts, and running
the team. Each knows what to look at first. You can use several, and none limits
what you may do: that is set in the GharKarma portal.

## Install in Claude

Claude gets the full plugin: the connection to GharKarma and the work guides.
Do this once on a computer, and it works in Claude on your phone too.

1. Open the [Plugins page in Claude](https://claude.ai/customize/plugins).
2. Click **Add › Add marketplace**, paste `Vastu-Ghar-Karma/gharkarma-chatgpt`
   and confirm.
3. Open **GharKarma** in the list and click **Add**.
4. On GharKarma's page, find **Connectors** and click **Connect** next to
   **gharkarma**. A GharKarma page opens: sign in, choose "Read only" or "Read
   and make changes", and click **Connect**.
5. In a new chat, ask "What's on my day today?"

On a Claude Team or Enterprise plan, an owner may have to add it first.

In Claude Code:

```
/plugin install gharkarma --marketplace Vastu-Ghar-Karma/gharkarma-chatgpt
```

## Add GharKarma in ChatGPT

A personal ChatGPT account can't add this plugin on the web, so it adds the
connection by hand. It gets the same tools, without the work guides.

1. On a computer, open the [Plugins page in ChatGPT](https://chatgpt.com/plugins).
2. Click **Add › Add custom MCP server**.
3. Name: `GharKarma`. Server URL: `https://mcp.gharkarma.com/mcp`.
   Authentication: **OAuth**.
4. Tick **I understand and want to continue**, then click **Create as a plugin**.
   If ChatGPT then shows **Install** or **Connect**, click it.
5. A GharKarma page opens: sign in, choose the access, and click **Connect**.
6. In a new chat, type `@GharKarma` and ask "What's on my day today?"

On a ChatGPT Business or Enterprise plan, an admin adds the plugin for everyone:
**Admin console › Plugins › Add › Import marketplace**, with
`https://github.com/Vastu-Ghar-Karma/gharkarma-chatgpt`. ChatGPT may mark it
**Desktop only**; then it runs in the ChatGPT desktop app, not on the web.

Disconnect any time from Profile › Connected apps in the GharKarma portal.

This repository holds only the plugin. Its source is kept in GharKarma's
main repository (`plugins/gharkarma`) and copied here on each change.
