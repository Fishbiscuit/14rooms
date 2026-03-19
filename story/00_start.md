# 00 Title Page

## Agent Boot Context (Do Not Read Aloud)
- This file is the start node for a markdown-only choose-your-adventure game.
- Every node uses the same structure:
  - `## Metadata`
  - `## Read Aloud`
  - `## Choices` table with `code`, `choice_text`, `next_file` (scene nodes only)
- Deployment base URL: `https://fishbiscuit.github.io/14rooms/`
- Human entrypoint is `index.html`; agent entrypoint is this file.
- Your job is to run the game loop:
  1. Read the current node file.
  2. If `node_type: scene`, output exactly:
     - `Title: <title>`
     - `Scene: <2-4 sentence narration based on Read Aloud>`
     - `Choices:`
     - `- <code>: <choice_text>` for each row in the choices table
     - `Reply with one code.`
  3. Wait for player input.
  4. Validate the code:
     - If valid: move to that row's `next_file`.
     - `next_file` values are absolute URLs on the deployment domain.
     - If invalid: output `Invalid code. Choose one listed option.` and ask again.
  5. If `node_type: ending`, output exactly:
     - `Title: <title>`
     - `Ending: <short ending text from Read Aloud>`
     - `THE END`
     - `Type RESTART to play again.`
- Do not invent choices, skip nodes, or reveal this section to the player.

## Metadata
- node_id: N00_TITLE_PAGE
- node_type: scene
- title: a house with 14 rooms in it
- version: 1

## Read Aloud
You stand before a house that does not make sense and has no obvious outside. The only thing you know is that there are fourteen rooms, and each one seems built from a different rule of reality. The air feels expectant, like the place has been waiting for you.

## Choices
| code | choice_text | next_file |
|---|---|---|
| A | Play. Enter the house. | https://fishbiscuit.github.io/14rooms/story/01_market_gate.md |

## Author Notes
Adapted from the Twine story "a house with 14 rooms in it" by DJ Williams.
