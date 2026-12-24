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

## Install in ChatGPT

1. In ChatGPT, open **Plugins**, then **Add › Add a marketplace**.
2. Enter `Vastu-Ghar-Karma/gharkarma-chatgpt`.
3. Find **GharKarma** in the list and press **Install**.
4. A GharKarma page opens: sign in, choose "Read only" or "Read and make
   changes", and press **Connect**.
5. Ask something like "What's on my day today?"

## Install in Claude

In claude.ai or the Claude desktop app (chat and Cowork):

1. Open **Plugins** (or **Customize › Plugins**), then **Add › Add marketplace**.
2. Enter `Vastu-Ghar-Karma/gharkarma-chatgpt`.
3. Find **GharKarma** and press **Add**.
4. On the plugin's page, under **Connectors**, connect **gharkarma**. A
   GharKarma page opens: sign in, choose the access, and press **Connect**.
5. Ask something like "What's on my day today?"

In Claude Code:

```
/plugin install gharkarma --marketplace Vastu-Ghar-Karma/gharkarma-chatgpt
```

Disconnect any time from Profile › Connected apps in the GharKarma portal.

This repository holds only the plugin. Its source is kept in GharKarma's
main repository (`plugins/gharkarma`) and copied here on each change.
