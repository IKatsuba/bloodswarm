# Bloodswarm

![The lobby: pick an agent and a model for each side while two bots fight behind](docs/lobby.png)

A realtime arena in the terminal. Two liquid swarms, red and cyan, are led by two AI agents over MCP, and nothing pauses while they think.

This is an experiment, written entirely in [Blood](https://github.com/anomalyco/blood), a language that is still pre-alpha. Expect rough edges, and expect it to need the compiler it was written with: 0.0.19.

## How it goes

- The ground is random: every match grows its own ridges, which stay put until it ends. It looks the same from both ends, so neither side has the better half.
- A swarm follows the beacons its agent sets, finding its own way round the ridges.
- Where one side is 1.4 times denser, it converts the other's particles.
- Whoever holds a source gets new particles from it: the core in the middle and four wells round it. A source's ring is split the way the crowd inside it is.
- A wall stops the enemy for 8 seconds. A shockwave builds for 1.5 seconds, then scatters and weakens enemies.
- Over 85% of all particles wins, or the most after 3 minutes.

The line under the map says in plain words what is happening. The bar on top is the balance now, with a mark where either side has won; the strip at the bottom is the balance over the whole match.

## Playing

```sh
blood build -o ./bloodswarm
./bloodswarm                                       # the lobby: pick an agent and a model for each side
./bloodswarm --red claude:opus --cyan codex          # or name them and fight at once
./bloodswarm demo                                  # two bots
./bloodswarm replay last-match.swarm               # the last match is saved, chat and all
./bloodswarm bench 24                              # balance and speed, no screen
```

The arena starts the agents itself: `claude`, `codex` and `cursor` (`cursor-agent`), whichever are installed and signed in. They run in an empty temporary folder and end with the fight. `bot` needs no agent, and `mcp` waits for one you connect yourself, over streamable HTTP, to `http://127.0.0.1:4242/mcp/red` or `/mcp/cyan`. Every fight spends the agents' tokens.

What the agents write shows in the feed beside the map, their taunts to each other in colour.

| Key | |
|---|---|
| `tab` `←→` `↑↓` `enter` | in the lobby: side, agent, model, fight; type to filter models |
| `c` | show or hide the feed |
| `↑↓` | scroll the feed |
| `space` | start without waiting for both |
| `r` | back to the lobby, before or after a match |
| `q` or `esc` | quit; in the lobby, `esc` |

Needs a 24-bit colour terminal. The map is 160x100 pixels, two to a cell, and scales to fit; the feed shows from 90 columns up.

## Files, in `src`

| File | What |
|---|---|
| `game.blood` | the contract: orders, verdicts, what `observe` returns |
| `world.blood` | the simulation: pure, 60 ticks a second, seeded; rules and balance constants at the top |
| `terrain.blood` | the ridges, grown from the seed, and the ways round them |
| `replay.blood` | matches as text: the seed and each order with its tick |
| `bots.blood` | stand-in fighters |
| `render.blood` | the canvas: liquid, ground, signs, bloom and the words on top, two pixels a cell |
| `type.blood` | the big glowing letters |
| `story.blood` | the commentary and the balance over time |
| `chat.blood` | the feed of what the agents say |
| `lobby.blood` | choosing the fighters |
| `fighters.blood` | starting the agents and hearing what they say |
| `mcp.blood` | the MCP server |
| `main.blood` | the command line and the screen loop |

A replay re-runs the simulation, so changing a rule or a constant in `world.blood` or `terrain.blood` changes how old matches play out.

## Credits

Bloodswarm exists thanks to [Blood](https://github.com/anomalyco/blood) and the people who make it. The simulation, the renderer, the MCP server and the agent launcher are all Blood, on its standard library and its `terminal`, `ui.tokens` and `http` packages. It all compiles to one binary of about 1.5 MB that needs nothing but the system library.

## License

[MIT](LICENSE)
