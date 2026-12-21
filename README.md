# Slidemill MCP server: make TikTok slideshows and Instagram carousels from your AI agent

[Slidemill](https://slidemill.co): Slidemill is an AI TikTok slideshow maker for businesses, founders and creators: it writes, designs and posts TikTok slideshows and Instagram carousels about your product. Its MCP server lets an AI agent such as Claude, ChatGPT, Cursor or Codex build and edit slideshows in your Slidemill workspace: you ask in plain words, the agent does the work, and the result appears in your Slidemill editor.

This repository is the documentation for that server. The server itself is hosted by Slidemill; there is nothing to install or run.

- **Server address:** `https://slidemill.co/api/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** OAuth (your agent opens a Slidemill sign-in page), or a personal token from Settings, MCP in Slidemill
- **You need:** a Slidemill workspace with an active plan or free trial ([pricing](https://slidemill.co/pricing))

## Connect your agent

### Claude (claude.ai and the desktop app)

1. Open Settings, Connectors, and add a custom connector.
2. Paste `https://slidemill.co/api/mcp`.
3. Sign in to Slidemill and press Allow.

### Claude Code

```bash
claude mcp add -s user -t http slidemill https://slidemill.co/api/mcp
```

Then type `/mcp`, pick `slidemill` and sign in.

### ChatGPT

1. Open Settings, Connectors, and create a connector (developer mode).
2. Paste `https://slidemill.co/api/mcp`.
3. Sign in to Slidemill and press Allow.

### Cursor

Add this to `~/.cursor/mcp.json` (or the project's `.cursor/mcp.json`), enable `slidemill` in Cursor's MCP settings, then sign in:

```json
{ "mcpServers": { "slidemill": { "url": "https://slidemill.co/api/mcp" } } }
```

### Codex

Create a personal token in Slidemill (Settings, MCP), set it as `SLIDEMILL_TOKEN` in your shell, and add this to `~/.codex/config.toml`:

```toml
[mcp_servers.slidemill]
url = "https://slidemill.co/api/mcp"
bearer_token_env_var = "SLIDEMILL_TOKEN"
```

### Any other MCP client

Point it at `https://slidemill.co/api/mcp`. Clients that support OAuth discover the sign-in flow automatically; otherwise send a personal token as `Authorization: Bearer <token>`.

## Tools

| Tool | What it does |
|---|---|
| `get_workspace` | The workspace's product brief, niche and brand kit (colours and fonts). Agents call this first so what they build fits the product. |
| `list_templates` | Slideshow templates to start from, and whether each works as a 4:5 Instagram carousel. |
| `list_slideshows` | Every slideshow in the workspace, newest first. |
| `get_slideshow` | One slideshow in full: every slide with its layers, text, fonts, colours and images. |
| `create_slideshow` | Create a slideshow (9:16 for TikTok or 4:5 for Instagram), optionally from a template, filled slide by slide. |
| `update_text` | Change the words on a slide. |
| `set_image` | Put a photo on a slide. |
| `update_layer` | Change any property of a layer: position, size, font, colour, image fit, opacity and more. |
| `add_layer` | Add a text, image, shape or fade layer to a slide. |
| `add_slide` | Add a slide that matches the rest of the deck. |
| `delete_slide` | Remove a slide. |
| `reorder_slides` | Put the slides in a new order. |
| `render_preview` | Render a slide to a PNG so the agent can check how it looks. |
| `search_photos` | Search free portrait stock photos. |
| `list_libraries` | The workspace's image libraries. |
| `list_campaigns` | The workspace's campaigns: name, status, topic, hooks and schedule. |
| `attach_to_campaign` | Make a slideshow a campaign's next post. |

## Things to ask

- "Read my Slidemill workspace and make a 6-slide TikTok slideshow about our most useful feature. Start with a hook."
- "Make an Instagram carousel version of my newest slideshow."
- "Change slide 3 to say ... and find a better photo for it."
- "Show me a preview of every slide, then fix anything where the text is hard to read."
- "Attach this slideshow to my main campaign so it goes out next."

## How posting works

Agents build and edit slideshows; Slidemill's campaigns post them on your schedule to TikTok (photo slideshows, to your profile or drafts) and Instagram (4:5 carousels). See [How Slidemill posts](https://slidemill.co/learn/how-slidemill-posts).

## Links

- [Slidemill](https://slidemill.co) · [Pricing](https://slidemill.co/pricing) · [About](https://slidemill.co/about)
- [Slideshow examples by niche](https://slidemill.co/examples) · [Weekly data studies](https://slidemill.co/research)
- [Viral slideshow dataset](https://github.com/azyryaev-ux/viral-slideshow-dataset)
- Help: support@slidemill.co
