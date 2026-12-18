# GharKarma plugin for ChatGPT

One folder that ChatGPT installs as the GharKarma plugin: the connection to
GharKarma's MCP server (`.mcp.json`, `https://mcp.gharkarma.com/mcp`, signed in
with OAuth: ChatGPT's client metadata document, no keys) and the skills that
show the model how GharKarma's tools are used together (`skills/`). The server
and its tools are `crm-service/internal/mcp`; see `crm-service/README.md`, "AI
apps (ChatGPT and Claude)".

| File | What it is |
| --- | --- |
| `.codex-plugin/plugin.json` | The manifest ChatGPT and Codex read: name, version, listing text, links, logos, and where the server and skills are. |
| `.mcp.json` | The MCP server; ChatGPT finds how to sign in from the server itself (OAuth discovery). |
| `submission/review.json` | The 5 positive and 3 negative test cases for a directory review. |
| `skills/*/SKILL.md` | Workflows: getting started (with how GharKarma works), daily brief, new enquiry, after a client call, weekly pipeline review, list a property, market a property, find a home for a buyer. Between them they use every tool. |
| `assets/` | Logo (light and dark) and the composer icon, made from `admin-portal/public/gk-logo*.webp`. |

`.agents/plugins/marketplace.json` at the repository root lists this plugin, so
the repository is a plugin marketplace.

## Installing it

- **A ChatGPT Business or Enterprise workspace (no review):** a workspace admin
  opens Admin › Plugins › Add › Import marketplace, picks this GitHub
  repository, and makes GharKarma available to the roles that should have it.
  It syncs daily. Staff then press Install and sign in to GharKarma once.
- **To try it on one computer:** in the ChatGPT desktop app or Codex, add this
  repository's `.agents/plugins/marketplace.json` as a local marketplace (or
  `codex plugin marketplace add Vastu-Ghar-Karma/gk-os`) and restart the app.
- **The public ChatGPT directory:** zip this folder (it must be the zip's only
  top-level folder), upload it in the OpenAI Platform's plugin submission, and
  complete the review: a verified organization, real website, support, privacy
  and terms pages in the manifest, the test cases in `submission/review.json`, a demo
  video, a test login without two-step sign-in, and the domain challenge at
  `https://mcp.gharkarma.com/.well-known/openai-apps-challenge`.

## Changing it

Tools change on the server and ChatGPT picks them up by itself. A change to
anything in this folder (text, skills, logos) needs `version` in `.codex-plugin/plugin.json`
raised; a directory listing then needs a new upload and review. Keep the copy in the public `Vastu-Ghar-Karma/gharkarma-chatgpt` repository, which staff add as a marketplace, the same as this folder.
