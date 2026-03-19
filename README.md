# Markdown Agent Adventure

This is a simple choose-your-adventure framework that uses only `.md` files.

## Current Story Pack

The active story is adapted from **"a house with 14 rooms in it"** (Twine) by DJ Williams.
For web use, the title/start experience is served from `index.html` (human entrypoint), while `story/00_start.md` remains the agent start node.

## Goal

Let an agent run a branching story by:
1. Reading one node file.
2. Printing story text + choices in a standard format.
3. Waiting for a choice code.
4. Moving to the next `.md` file based on that code.

## Files

- `AGENT_LOOP.md`: exact loop for the agent to follow.
- `NODE_TEMPLATE.md`: standard format for every story node.
- `story/*.md`: playable house story nodes.

## Quick Start

1. Human entrypoint: open `index.html` on GitHub Pages (`https://fishbiscuit.github.io/14rooms/`).
2. Agent entrypoint: start at `https://fishbiscuit.github.io/14rooms/story/00_start.md`.
3. Tell the agent to follow `AGENT_LOOP.md`.
4. Player replies with a choice code like `A` or `B`.
5. Agent opens the `next_file` from the current node's choices table.
6. Repeat until an `ending` node is reached.

## Node Rules

- Every node must use the same headings as `NODE_TEMPLATE.md`.
- Choice codes should be short and unique per node (`A`, `B`, `C`).
- `next_file` should be a full URL on the deployed domain (for this project: `https://fishbiscuit.github.io/14rooms/...`).
- Ending nodes must set `node_type: ending` and have no choices table.
