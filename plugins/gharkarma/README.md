# GharKarma plugin for ChatGPT and Claude

One folder that ChatGPT and Claude both install as the GharKarma plugin: the connection to
GharKarma's MCP server (`.mcp.json`, `https://mcp.gharkarma.com/mcp`, signed in
with OAuth: each app's client metadata document, no keys) and the skills that
show the model how GharKarma's tools are used together (`skills/`). The server
and its tools are `crm-service/internal/mcp`; see `crm-service/README.md`, "AI
apps (ChatGPT and Claude)".

| File | What it is |
| --- | --- |
| `.codex-plugin/plugin.json` | The manifest ChatGPT and Codex read: name, version, listing text, links, logos, and where the server and skills are. |
| `.claude-plugin/plugin.json` | The manifest Claude reads (claude.ai, the desktop app, Cowork and Claude Code): name, version, description and directory links. Skills and `.mcp.json` load from their default places. |
| `.mcp.json` | The MCP server, read by both apps; each finds how to sign in from the server itself (OAuth discovery). |
| `submission/review.json` | The 8 positive and 3 negative test cases for a directory review. |
| `skills/*/SKILL.md` | Workflows: getting started (with how GharKarma works), daily brief, new enquiry, after a client call, clear my follow-ups, weekly pipeline review, list a property, market a property, find a home for a buyer, reply to a client, plan my day, catch me up, chase every deal, hand over work, check on the team, keep the accounts, find a muhurta. Between them they use every tool. Six `*-playbook` skills (sales, inbox, property desk, projects and site, accounts, manager) say what each job looks at first and what may be done without asking. A playbook never limits what a person may do: permissions are set in the portal only. `how-deals-go` is background for judging a deal: what each stage should show, how long quiet is normal and who has to move next. `lead-chaser` is the first specialist: it is meant to run on a schedule in the person's own app, reads each deal's story and speaks only when something needs the person; on a scheduled run it changes nothing. `how-projects-go` and `project-watcher` are the same two for design and construction projects. |
| `assets/` | Logo (light and dark) and the composer icon, made from `admin-portal/public/gk-logo*.webp`. |

`.agents/plugins/marketplace.json` (ChatGPT and Codex) and `.claude-plugin/marketplace.json`
(Claude) at the repository root list this plugin, so the repository is a plugin
marketplace for both. Check the Claude side with `claude plugin validate .` here and
`claude plugin validate .claude-plugin/marketplace.json` at the root.

## Installing it

ChatGPT:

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

Claude:

- **claude.ai or the Claude desktop app (chat and Cowork):** Plugins ›
  Add › Add marketplace, enter `Vastu-Ghar-Karma/gharkarma-chatgpt`, add
  GharKarma, then connect its GharKarma connector and sign in. On Team and
  Enterprise plans an Owner may need to allow added marketplaces.
- **Claude Code:** `/plugin install gharkarma --marketplace Vastu-Ghar-Karma/gharkarma-chatgpt`.
- **Anthropic's plugin directory:** submit at claude.ai/directory/manage. It
  needs a `license` in `plugin.json` or a LICENSE file (`claude plugin validate`
  reports it), and goes through Anthropic's review.

## Changing it

This text is public: write by role, and use made-up names and amounts in examples, never a colleague's or a client's.

Tools change on the server and ChatGPT picks them up by itself. A change to
anything in this folder (text, skills, logos) needs `version` in `.codex-plugin/plugin.json`
and `.claude-plugin/plugin.json` raised, kept equal; a directory listing then needs a new upload and review. Keep the copy in the public `Vastu-Ghar-Karma/gharkarma-chatgpt` repository, which staff add as a marketplace, the same as this folder.
