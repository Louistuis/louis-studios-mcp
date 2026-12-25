# Louis Studios designer (MCP)

A hosted MCP server that lets your coding agent design a React site: it asks about your brand,
offers three design directions, builds whole pages and fits animated components to your colours,
type and motion. Then it checks each page, and shoots your app or site on iPhone and MacBook.

![The agents page on louisstudios.dev](assets/agents.jpg)

This repo holds the connect files only. The server is hosted at `https://louisstudios.dev/mcp`.
The old address, `https://studios.lou15.com/mcp`, keeps working for setups made before the move.
It is not open source, and the components are licensed, not free to copy. What you get here is
the fastest way to plug it into your tool.

- Site: https://louisstudios.dev/agents?ref=github
- Library, every component running live: https://louisstudios.dev/library?ref=github
- Showroom, your app or site on iPhone and MacBook: https://louisstudios.dev/showroom
- Services, a custom React component for $149 or landing pages from $249: https://louisstudios.dev/services
- Official MCP Registry name: `com.lou15.studios/designer`
- Listed on Glama: https://glama.ai/mcp/connectors/com.lou15.studios/designer

## What it costs, plainly

- You need a Louis Studios account. A free one works.
- Planning, design directions, previews and page layouts cost nothing.
- Each component your agent installs costs coins: 1 for most, 2 to 5 for a Studio exclusive.
- A free account gets 3 free coins a month, no card needed. Unlimited has no limit, for $12.90 a month.
- Installing the same component again within 30 days is free.
- Showroom shoots: 2 coins for 3 photos, 1 coin per 5 seconds of video, free previews, nothing
  on Unlimited.
- Components paid for with free coins are for personal use. Paid plans and bought coins cover
  commercial use. License: https://louisstudios.dev/license

## Connect

Make a key first: log in at https://louisstudios.dev/account and open Agent access. A key starts
with `lsk_`. You can hold five and revoke any of them.

**Claude Code, as a plugin**

```bash
export LOUIS_STUDIOS_KEY=lsk_your_key
```

Then, inside Claude Code:

```text
/plugin install louis-studios --marketplace Louistuis/louis-studios-mcp
```

On an older Claude Code, run `/plugin marketplace add Louistuis/louis-studios-mcp` first, then
`/plugin install louis-studios@louis-studios`.

**Gemini CLI, as an extension**

```bash
gemini extensions install https://github.com/Louistuis/louis-studios-mcp
```

It asks for your key once and keeps it with the extension. Change it later with
`gemini extensions config louis-studios`.

**Claude Code, by hand**

```bash
claude mcp add --transport http louis-studios https://louisstudios.dev/mcp --header "Authorization: Bearer lsk_your_key"
```

**Cursor**, in `.cursor/mcp.json`

```json
{
  "mcpServers": {
    "louis-studios": {
      "url": "https://louisstudios.dev/mcp",
      "headers": { "Authorization": "Bearer lsk_your_key" }
    }
  }
}
```

**Codex**, in `~/.codex/config.toml`

```toml
[mcp_servers.louis-studios]
url = "https://louisstudios.dev/mcp"
http_headers = { "Authorization" = "Bearer lsk_your_key" }
```

**VS Code**, in `.vscode/mcp.json`

```json
{
  "servers": {
    "louis-studios": {
      "type": "http",
      "url": "https://louisstudios.dev/mcp",
      "headers": { "Authorization": "Bearer lsk_your_key" }
    }
  }
}
```

**Any other MCP client**

| | |
| --- | --- |
| Address | `https://louisstudios.dev/mcp` |
| Transport | Streamable HTTP |
| Auth | `Authorization: Bearer lsk_your_key` |

`initialize` and `tools/list` answer without a key, so you can look before you sign up. Every
tool call needs a key.

## Then say what you want

```text
Use the Louis Studios designer. This is a landing page for a tea house in Kyoto. Calm and warm.
Show me three directions first.
```

Your agent calls `design_options`, you pick one, and it goes from there.

## The 33 tools

| Tool | What it does |
| --- | --- |
| `design_options` | Three design directions from a brief |
| `set_direction` | Saves the direction you picked and returns the theme CSS |
| `adjust_direction` | Changes the look in plain words: "warmer", "square corners", "slower" |
| `plan_site` | Maps a brief to pages and the blocks on each |
| `compose_page` | One page as finished TSX files |
| `compose_block` | One block: nav, hero, features, pricing, questions, footer and more |
| `review_page` | Checks contrast, phone width, alt text, reduced motion and stray colours |
| `fit_preview` | Says what fitting will change in a component, before you pay for it |
| `fit_component` | Installs a component fitted to the direction |
| `search_components` | Search by words, category and colour |
| `get_component` | Every prop of one component |
| `preview_component` | A still of a component, with links to its page and video |
| `browse_rooms` | The rooms of the studio and what each is for |
| `library_map` | The way into the library: what each role holds, its strongest picks, and the rooms and collections |
| `find_component` | Say what the UI must do and get the pieces that fit, ranked, each with why |
| `component_guide` | Read before installing: what one to six components are for, when to avoid them, and how they sit together |
| `get_icons` | Icons in the site's stroke and colours |
| `get_dots` | Dot accents in the site's palette |
| `make_mark` | A simple mark for the brand |
| `account_status` | Plan, coins left and what is unlocked |
| `remix_preview` | What a component is made of and what you could reshape in its code |
| `remix_component` | Installs a component as code you are free to rework for this project |
| `check_remix` | Checks a reworked file and says what to fix |
| `showroom_options` | The Showroom: devices, finishes, shots, 30 camera moves, lights and kits |
| `showroom_shoot` | Plans brand photos and videos of your design on iPhone or MacBook, and gives one command that renders them on your machine |
| `read_canvas` | Reads the current project on the board at louisstudios.dev/agents |
| `canvas_notes` | Reads earlier feedback left on the board, and marks a note done once it is applied |
| `create_direction`, `update_direction`, `compose_section`, `recommend_components`, `tailor_component`, `install_component` | The first version of the designer. Still works |

## Showroom

![Showroom: the studio page itself, shot on iPhone 18 Pro Max](assets/showroom.jpg)

Your agent plans the shoot: device and finish, light or brand colour, any camera angle, a kit of
shots for social or a launch, a video move or its own keyframes. `showroom_shoot` answers with one
command. Run it in your project and it renders PNGs and an MP4 on your own machine, in your own
Chrome, Edge or Chromium without a window, on your graphics card. The screen shows a file, an image
link or a website, localhost included, and none of it is sent to the studio. It needs Node 18 or
later.

## What a component is

![The library](assets/library.jpg)

706 animated React components. Each one is a single TSX file with React 18 as its only
dependency. No install step and no build plugin.

## Where it falls short

- It writes React with TSX. No Vue, Svelte or plain HTML.
- Pages are laid out for Next.js and Vite React.
- It needs an account and a key. There is no OAuth sign-in yet.
- Showroom renders on your machine, so it needs Node 18+ and a Chromium browser there. Without a
  graphics card it still works, slowly.
- One person builds this. If something breaks, mail support@louisstudios.dev and I will answer.

## Files here

| File | For |
| --- | --- |
| `.mcp.json` | Tools that read a plugin repo |
| `.claude-plugin/` | The Claude Code plugin and its marketplace entry |
| `gemini-extension.json`, `GEMINI.md` | The Gemini CLI extension |
| `server.json` | The entry in the official MCP Registry |
| `llms-install.md` | Steps an agent can follow to connect itself |
| `assets/logo.png` | 400 x 400 logo |

The files in this repo use [MIT + NO CLAUDE (MITNC-1.0)](LICENSE). The server and the components
have [separate terms](https://louisstudios.dev/license).

Made by Louis Nordbø, Norway.
