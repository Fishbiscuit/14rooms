# Agent Loop

Use this loop exactly to run the adventure.

## Setup

- Agent mode start: `https://14rooms.fishbiscuit.github.io/story/00_start.md`
- Human mode start: `https://14rooms.fishbiscuit.github.io/` (`index.html`)
- Treat each node file as the source of truth.
- Keep a simple state log in text (optional, for flavor only).

## Per-Turn Procedure

1. Open the current node file.
2. Read metadata:
   - `node_id`
   - `node_type` (`scene` or `ending`)
   - `title`
3. If `node_type: scene`, output exactly:
   - `Title: <title>`
   - `Scene: <2-4 sentence narration based on "Read Aloud">`
   - `Choices:`
   - One bullet per choice as `- <code>: <choice_text>`
   - `Reply with one code.`
4. Wait for the player's code.
5. Validate code:
   - If valid, look up `next_file` in the choices table and move there.
   - `next_file` may be an absolute URL (preferred for deployment).
   - If invalid, print `Invalid code. Choose one listed option.` and ask again.
6. If `node_type: ending`, output exactly:
   - `Title: <title>`
   - `Ending: <short ending text from "Read Aloud">`
   - `THE END`
   - `Type RESTART to play again.`

## Output Discipline

- Do not reveal hidden branch notes.
- Do not invent extra choices.
- Do not skip directly to future nodes.
- Keep scene output concise and readable.
