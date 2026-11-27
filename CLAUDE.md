# unwritten

The designs for this repo live in Folio (https://usefolio.sh), in the project "AI-Generated RPG Intro Sequence".

## Working with the designs

- `.mcp.json` adds Folio's MCP server as `folio`. The first time it connects, a browser window opens to sign in to Folio. If it doesn't, run `/mcp` and pick folio.
- The Folio tools act on whichever file is open in Folio. Keep "AI-Generated RPG Intro Sequence" open in a Folio tab, and check that `get_basic_info` shows it before changing anything.
- Start with `get_basic_info` to list the frames, then `get_tree`, `get_html` or `get_screenshot` to read one. `export_react` turns a frame into a React component.
- Call `finish_working` when done so Folio clears its Working indicator.
- All tools: https://usefolio.sh/docs/mcp-tools
