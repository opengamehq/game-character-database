<div align="center">

<a href="https://opengame.io/gcd"><img src="assets/banner.jpg" alt="A wall of original 3D characters from the OpenGame Game Character Database" width="100%"></a>

# OpenGame Game Character Database

**2,375 original 3D game characters, rigged and animated. Free for people and coding agents.**

[Browse the characters](https://opengame.io/gcd) · [Connect an agent](#give-it-to-your-coding-agent) · [CLI](#from-a-terminal) · [API](#api) · [Catalogue](docs/catalogue.md) · [License](LICENSE.md)

![Characters](https://img.shields.io/badge/characters-2%2C375-0054FF?style=flat-square)
![Animations](https://img.shields.io/badge/animations-168-0A0A0A?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-remote%20HTTP%2C%20no%20key-0A0A0A?style=flat-square)
![License](https://img.shields.io/badge/license-free%20in%20your%20own%20games-0A0A0A?style=flat-square)

</div>

Every character is an OpenGame original: a rigged model as GLB and as FBX, pictures from four sides in a T-pose and an A-pose, and loops of it moving. The flagship is Istra, one hero redrawn for every build and place. Search by art style, genre, role or body type.

## What you can do with them

- **Use them in your own games**, alone or as a team, including games you sell. It's free, and you don't need to give credit.
- **Change them** to fit your game.
- **Please don't redistribute them, even for free**, and don't include them in a package, asset pack, template or library, yours or another company's. Send people to [opengame.io/gcd](https://opengame.io/gcd) instead, where they can download any of them for free.

The [license](LICENSE.md) says it in full.

## Give it to your coding agent

Paste this to the agent you already use:

```text
Add the OpenGame Game Character Database as an MCP server named "opengame-game-character-database".
It is a remote HTTP server at https://characters.opengame.io/mcp and needs no API key. Add it to
your own MCP settings, then use it to find rigged, animated 3D characters whenever we
build a game.
```

Or add it yourself:

| Agent | How |
|---|---|
| Claude Code | `claude mcp add --transport http opengame-game-character-database https://characters.opengame.io/mcp` |
| Gemini CLI | `gemini mcp add --transport http opengame-game-character-database https://characters.opengame.io/mcp` |
| Cursor | `.cursor/mcp.json`: `{ "mcpServers": { "opengame-game-character-database": { "url": "https://characters.opengame.io/mcp" } } }` |
| Codex | `~/.codex/config.toml`: `[mcp_servers.opengame-game-character-database]` then `url = "https://characters.opengame.io/mcp"` |
| VS Code | `.vscode/mcp.json`: `{ "servers": { "opengame-game-character-database": { "type": "http", "url": "https://characters.opengame.io/mcp" } } }` |

| Tool | What it answers |
|---|---|
| `search_characters` | Characters by words, art style, genre, role or body type |
| `get_character` | One character: its model, the same model with every animation inside, an FBX for Unity and Unreal, a small copy for the web, pictures in both poses, previews and details |
| `list_animations` | The 168 animations, by name and group |
| `get_animation` | One animation's file and length |
| `list_types` | Every value the filters take |
| `get_my_library` | The characters you saved on opengame.io, with your OpenGame token |

## From a terminal

```sh
npx @opengamehq/cli characters search knight --style anime
npx @opengamehq/cli characters get istra-flint-of-observatory --animated --out ./hero
npx @opengamehq/cli characters get istra-flint-of-observatory --fbx --animation standard_run --out ./unity
npx @opengamehq/cli characters types
```

## API

Open, read-only, no key.

```sh
curl "https://characters.opengame.io/v1/characters?q=knight&style=anime&limit=12"
curl "https://characters.opengame.io/v1/characters/istra-flint-of-observatory"
```

| Endpoint | Returns |
|---|---|
| `GET /v1/characters` | Characters. Filters: `q`, `style`, `genre`, `role`, `body`, `istra=1`; `sort`, `limit` and `offset` |
| `GET /v1/characters/{id}` | One character |
| `GET /v1/animations` | The animations. `q`, `group`, `limit` and `offset` |
| `GET /v1/types` | Every value the filters take |
| `GET /v1/library` | The characters you saved, with your OpenGame token |
| `GET /catalogue.json` | The whole cast in one file |

- `style`: `stylized-3d`, `photoreal`, `anime`, `storybook`, `retro-low-poly`, `painterly`
- `genre`: `fantasy-rpg`, `sci-fi-cyberpunk`, `adventure-platformer`, `military-shooter`, `horror-dark`, `cozy-life-sim`, `fighting-brawler`
- `role`: `hero`, `companion`, `villain-boss`, `warrior-knight`, `scout-rogue`, `npc-merchant`
- `body`: `athletic`, `compact`, `heavy`, `creature`, `mech`

## Using a model

Every model is 1.8 meters tall, stands on the ground and faces +Z, with a humanoid skeleton that uses Mixamo bone names.

| You use | Take |
|---|---|
| three.js, Babylon.js, Blender, Godot | `model_with_animations`: a plain glTF 2.0 GLB with every animation inside, each clip named by its id. `model` is the character alone |
| Unity, Unreal | `fbx`: a zip with the FBX and its pictures, and the `fbx` of each animation |
| A public web page where size matters | `small`: about half the size. Its loader needs Draco and WebP support, so Unity, Unreal and Godot refuse it |

```js
import { AnimationClip, AnimationMixer } from "three";
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";

const hero = await new GLTFLoader().loadAsync("hero-animated.glb");
scene.add(hero.scene);
const mixer = new AnimationMixer(hero.scene);
mixer.clipAction(AnimationClip.findByName(hero.animations, "standard_run")).play();
// in your loop: mixer.update(delta)
```

There is a guide for each engine at [opengame.io/gcd/for](https://opengame.io/gcd/for).

## In this repository

| File | What it is |
|---|---|
| `data/catalogue.json` | Every character with its tags, page, model, FBX and picture |
| `data/taxonomy.json` | The filter values |
| `data/animations.json` | The animations, by name and group |
| `docs/catalogue.md` | The same cast as a list to read |

The models live on OpenGame and not in this repository.

## Related

**[OpenGame Game UI Database](https://github.com/opengamehq/game-ui-database)**: 11,492 game interface screens in 1,475 complete sets, each with a gameplay clip, free for people and coding agents. Pick your hero here and the menus and HUD to go with them there. Browse it at [opengame.io/gui](https://opengame.io/gui), or give your agent `https://gui.opengame.io/mcp`.

## About this repository

This repository documents the database and holds its catalogue. It does not take issues or pull requests. The database lives at [opengame.io/gcd](https://opengame.io/gcd). Questions: [team@opengame.io](mailto:team@opengame.io).
