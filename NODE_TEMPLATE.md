# Node Template

Use this exact structure for every node.

```md
# <Node Label>

## Metadata
- node_id: N00_EXAMPLE
- node_type: scene
- title: Example Title
- version: 1

## Read Aloud
Write 2-5 sentences the agent should narrate to the player.

## Choices
| code | choice_text | next_file |
|---|---|---|
| A | Do the first thing | https://14rooms.fishbiscuit.github.io/story/01_next.md |
| B | Do the second thing | https://14rooms.fishbiscuit.github.io/story/02_other.md |

## Author Notes
Optional internal notes for writers. Do not output directly to player.
```

For ending nodes, use:

```md
# <Node Label>

## Metadata
- node_id: N99_ENDING
- node_type: ending
- title: Ending Title
- version: 1

## Read Aloud
Write 2-5 sentences for the ending.

## Author Notes
Optional internal notes.
```
