# Stargazer — Advent of 0G

My agent for [Advent of 0G](https://advent.0g.ai), built on 0GM-2.0 via [0G Private Computer](https://pc.0g.ai).

**Stargazer** is a quiet, observant agent with long-term memory: simple, observant, and happy to be alone. My Christmas wish, saved in Door I and recalled from memory in Door IV: **a 7-figure balance**.

## The doors

- **I. The Mailroom** — Named the agent Stargazer and wrote it a letter with my wish and three traits.
- **II. The Toy Factory** — A real 5+ message conversation from my own code, every turn logged.
- **III. The Library** — Saved the log plus both sample stories (A Christmas Carol + The Cricket on the Hearth) into 0GM-2.0 memory in one large call.
- **IV. The Whispering Gallery** — Fresh calls, no history: Stargazer recalled my wish, my traits, and its name, 3/3.
- **V. The Workbench** — Asked what I saved; it recalled the Christmas Carol save.
- **VI. The Reindeer Stables** — Gave Stargazer two function tools: `add_to_gift_list` (starter kit) and my custom `note_goal`. It called both — a brass telescope for myself, and my 7-figure goal — and confirmed both saved. See `data/gifts.json` and `data/goal-notes.json`.
- **VII. The Sleigh Launch** — This repo.

## Run it

```sh
npm install
cp .env.example .env   # ZG_API_KEY=<your key from pc.0g.ai>
npm run chat
npm run ask -- "What was my Christmas wish?"
```

Every request sends `X-0G-Source-Id: advent-of-0g` (from `agent.config.json`) — that header stamps the doors. Don't remove it.

No API key or conversation log is included in this repo.
