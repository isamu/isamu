# Isamu Arimoto

I build open-source tools for working with AI agents, mostly under [Receptron](https://github.com/receptron) with [Satoshi Nakajima](https://github.com/snakajima). Everything below is TypeScript and runs on your own machine. Pick by what you want to do.

## Build software with coding agents

- **[MulmoTerminal](https://github.com/receptron/mulmoterminal)** — run Claude Code, Codex and other agent CLIs side by side in a browser terminal grid that shows which one needs you. `npx mulmoterminal@latest`
- **[Centaur](https://github.com/receptron/centaur)** — a Claude Code plugin for building software fast and correct: evidence-first rules, a two-model review loop, and `/godmode`.
- **[skllz](https://github.com/receptron/skllz)** — pick the skills you want from Claude Code plugins and skill repositories, one at a time, next to your own. `npx skllz tui`
- **[ever-better](https://github.com/isamu/ever-better)** — make an existing codebase one that can only get better: it installs the missing quality tooling, records today's violations as a ceiling that can fall but never rise, and works the backlog down one rule per pull request. [Article (Japanese)](https://zenn.dev/singularity/articles/ever-better-pm2)
- **[gatecrasher](https://github.com/receptron/gatecrasher)** — define who can do what, then prove your app enforces it, at every entry point and in every PR.
- **[chaff](https://github.com/isamu/lab)** — a prose linter for English and Japanese that finds what makes writing hard to read and never rewrites it. A CLI or a Claude Code skill.

## Keep an AI assistant on your own computer

- **[MulmoClaude](https://github.com/receptron/mulmoclaude)** — chat with Claude Code where the answer can be a wiki page, a spreadsheet, a chart or a form. Memories, data and apps stay as plain files. `npx mulmoclaude@latest`
- **[MulmoChat](https://github.com/receptron/MulmoChat)** — chat that is not a text stream: keep talking while images, maps and games appear. Each kind of answer is a plugin on the [GUI Chat Protocol](https://github.com/receptron/gui-chat-protocol).

## Make video, audio and games from a script an AI writes

- **[MulmoCast](https://github.com/receptron/mulmocast-cli)** — write a script, get a narrated video, a podcast episode or a deck. `npx mulmocast` · [desktop app](https://github.com/receptron/mulmocast-app)
- **[avatarscript](https://github.com/receptron/avatarscript)** — turn an avatar and text into a lip-synced, acted video.
- **[jinglescript](https://github.com/receptron/jinglescript)** — a score language for jingles and sound effects, rendered to audio with a timing map.
- **[MulmoGames](https://github.com/receptron/MulmoGames)** — a script language for games, and a browser engine that plays it.

## Engines underneath

- **[GraphAI](https://github.com/receptron/graphai)** — describe an agentic workflow as a dataflow graph in YAML or JSON, and run it. [graphai.info](https://graphai.info) · GUI editor: [grapys](https://github.com/receptron/grapys)
- **[@receptron/laya](https://github.com/receptron/laya)** — run Laya, an open-source System-1 decision model, from Node.js via ONNX Runtime.
- **[SlashGPT](https://github.com/receptron/SlashGPT)** — our earlier LLM-agent playground: a new agent is a manifest file, and `/name` switches between them.

## Beyond AI

- **[OwnPlate](https://github.com/Nakajima-Foundation/ownplate)** — an open-source take-out ordering service: restaurants create their own menu and order page, and pay only the card fee. Firebase, Vue and Stripe.
- **[総理の１年](https://isamu.github.io/sori/)** (A Prime Minister's First Year) — the first year in office of each Japanese prime minister since March 11, 2011, drawn as a GitHub contribution graph: one hour of official duties is one commit. ([source](https://github.com/isamu/sori))
- **[tax-answer.net](https://tax-answer.net/)** — a Japanese tax simulator: from a salary to take-home pay, income and resident tax, social insurance, the employer's share, and where the tax goes. Also a [furusato nōzei limit calculator for the self-employed](https://tax-answer.net/furusato/).

## Writing

Articles, mostly in Japanese, on [Zenn](https://zenn.dev/isamua), and as a member of the [Singularity Society](https://singularitysociety.org) on its [Zenn publication](https://zenn.dev/singularity) and [note](https://note.com/singsoc).
