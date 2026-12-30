## Egg3901

I build large simulation games and the tooling that keeps them running. Most of my work is
one long project: **A House Divided**, a browser-based multiplayer political and economic
simulation where the world advances one turn per real hour and AI politicians fill every
seat a player does not. It is built by two of us.

Play it at [ahousedividedgame.com](https://www.ahousedividedgame.com). The rest of the
studio is at [lakesidegames.net](https://lakesidegames.net). Design and engineering
docs at [docs.lakesidegames.net](https://docs.lakesidegames.net).

### Games

| Project | What it is |
| --- | --- |
| [**AHDGame**](https://github.com/lakesidegamedev/AHDGame) | A House Divided. Persistent political MMO. Elections across seven electoral systems, full bill lifecycles, corporations competing for market share, central banks with rate corridors, per-country currencies, and a double-entry ledger reconciling all of it every turn. 24 countries in the world economy, hourly turns, 120+ turn phases. |
| [**MOVGame**](https://github.com/lakesidegamedev/MOVGame) | Electioneer. Turn-based campaign simulator. 34 historical elections across six countries. You get a budget, a staff, and eleven actions a week. Spend them well until election night. Play at [lakesidegames.net/games/electioneer](https://lakesidegames.net/games/electioneer/). |
| [**grand-century**](https://github.com/lakesidegamedev/grand-century) | Grand Century. Single-player browser grand strategy in the spirit of Victoria 2: take a nation in 1836 through a century of industry, reform, and conquest, on a world whose population and markets move without you. |
| [**Ink & Influence**](https://lakesidegames.net/games/ink-and-influence/) | Pixel-art media empire prototype. Run a local newspaper in 1895, then grow it across print, radio, television, and the internet. Source is not public. |

A House Divided, Grand Century, and Electioneer are source-available under
[PolyForm Noncommercial](https://polyformproject.org/licenses/noncommercial/1.0.0).
Read them, learn from them, run them yourself. Do not sell them.

### Supporting repos

| Project | What it is |
| --- | --- |
| [**AHDClient**](https://github.com/lakesidegamedev/AHDClient) | Native A House Divided client. Desktop (Windows, macOS, Linux) opens live multiplayer and runs the whole game locally for singleplayer. Android and iOS open the live game in-app, with briefing widgets. |
| [**ahd-docs**](https://github.com/lakesidegamedev/ahd-docs) | Public design and engineering documentation for A House Divided, published at [docs.lakesidegames.net](https://docs.lakesidegames.net). |
| [**adhd-bot**](https://github.com/lakesidegamedev/adhd-bot) | Discord companion for A House Divided: look up politicians, track elections, read in-game news. |

### Stack

**Applications.** TypeScript, Next.js App Router, React, Tailwind, MongoDB. AHDGame is
1,200+ API route handlers over 100+ document types, with the hourly turn processor running
as a separate cron workload. The smaller games are React and Vite over a pure TypeScript
engine with no DOM dependencies, which keeps them testable and runnable headless.

**Systems and clients.** Tauri for the A House Divided
desktop client, with Android and iOS shells in the same repo. Rust again for internal
services where a long-running process beats a request handler.

**Testing.** Vitest for unit and integration, Playwright for end to end, plus simulation
harnesses that run whole game worlds forward hundreds of turns to check economic and
electoral balance before a change ships.

**Infrastructure.** Railway, Docker, Cloudflare R2, self-hosted error tracking, and a
promotion pipeline from development to production.

### Currently

A House Divided is live. The native client is [AHDClient](https://github.com/lakesidegamedev/AHDClient):
desktop multiplayer and local singleplayer, plus Android and iOS for the live game.
Grand Century and Ink & Influence are still in development.

### Older work

Anything here from 2021 or earlier is archived PHP and Discord bot work, kept for history.
It is not maintained and it is not representative.
