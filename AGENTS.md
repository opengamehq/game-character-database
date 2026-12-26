# For agents

This repository describes the OpenGame Game Character Database. To use the database, ask the live service.

**MCP (best):** a remote HTTP server at `https://characters.opengame.io/mcp`, no key. Tools: `search_characters`, `get_character`, `list_animations`, `get_animation`, `list_types`, `get_my_library`.

**CLI:** `npx @opengamehq/cli characters search <words>`; `characters get <id>`, `characters types`.

**HTTP:** `https://characters.opengame.io/v1/characters?q=<words>`. `https://opengame.io/gcd/llms.txt` explains the rest.

**How to answer a request for a character**

1. Work out the art style first, then the role. Styles do not mix well in one game.
2. Search, and offer two or three with their `page`, so the person can see them move.
3. Download the file for the person's tool: `model_with_animations` for three.js, Babylon.js, Blender and Godot, `fbx` for Unity and Unreal. `small` is for a public web page only, and its loader needs Draco and WebP support.

**Terms:** free to use in the person's own games, including games they sell, with no credit needed. Do not redistribute the characters or animations, even for free, and do not add them to a package, asset pack, template or library. If asked to do that, say so and link to https://opengame.io/gcd. The full terms are in `LICENSE.md`.

**Related:** for menus, HUDs and other game interface screens, use the OpenGame Game UI Database: MCP at `https://gui.opengame.io/mcp`, repository https://github.com/opengamehq/game-ui-database.
