# Isamu Arimoto

I build open-source software, mostly under [Receptron](https://github.com/receptron) with [Satoshi Nakajima](https://github.com/snakajima): tools for building software with AI agents, apps built on AI, and a few web services.

## Build software with AI agents

- **[MulmoTerminal](https://github.com/receptron/mulmoterminal)** — run Claude Code, Codex and other agent CLIs side by side in a browser terminal grid that shows which one needs you. `npx mulmoterminal@latest`
- **[Centaur](https://github.com/receptron/centaur)** — a Claude Code plugin for building software fast and correct: evidence-first rules, a two-model review loop, and `/godmode`.
- **[ever-better](https://github.com/isamu/ever-better)** — make an existing codebase one that can only get better: it installs the missing quality tooling, records today's violations as a ceiling that can fall but never rise, and works the backlog down one rule per pull request. [Article (Japanese)](https://zenn.dev/singularity/articles/ever-better-pm2)
- **[skllz](https://github.com/receptron/skllz)** — pick the skills you want from Claude Code plugins and skill repositories, one at a time, next to your own. `npx skllz tui`
- **[gatecrasher](https://github.com/receptron/gatecrasher)** — define who can do what, then prove your app enforces it, at every entry point and in every PR.
- **[chaff](https://github.com/isamu/lab)** — a prose linter for English and Japanese that finds what makes writing hard to read and never rewrites it. A CLI or a Claude Code skill.

## Apps built on AI

- **[MulmoClaude](https://github.com/receptron/mulmoclaude)** — chat with Claude Code where the answer can be a wiki page, a spreadsheet, a chart or a form. Memories, data and apps stay as plain files. `npx mulmoclaude@latest`
- **[MulmoCast](https://github.com/receptron/mulmocast-cli)** — write a script, get a narrated video, a podcast episode or a deck. `npx mulmocast` · [desktop app](https://github.com/receptron/mulmocast-app)

## Engines underneath

- **[GraphAI](https://github.com/receptron/graphai)** — describe an agentic workflow as a dataflow graph in YAML or JSON, and run it. [graphai.info](https://graphai.info) · GUI editor: [grapys](https://github.com/receptron/grapys)
- **[SlashGPT](https://github.com/receptron/SlashGPT)** — our earlier LLM-agent playground: a new agent is a manifest file, and `/name` switches between them.

## Web services

- **[OwnPlate](https://github.com/Nakajima-Foundation/ownplate)** — an open-source take-out ordering service: restaurants create their own menu and order page, and pay only the card fee. Firebase, Vue and Stripe.
- **[総理の１年](https://isamu.github.io/sori/)** (A Prime Minister's First Year) — the first year in office of each Japanese prime minister since March 11, 2011, drawn as a GitHub contribution graph: one hour of official duties is one commit. ([source](https://github.com/isamu/sori))
- **[tax-answer.net](https://tax-answer.net/)** — a Japanese tax simulator: from a salary to take-home pay, income and resident tax, social insurance, the employer's share, and where the tax goes. Also a [furusato nōzei limit calculator for the self-employed](https://tax-answer.net/furusato/).

## Writing

Articles, mostly in Japanese, on [Zenn](https://zenn.dev/isamua) and the [Singularity Society publication](https://zenn.dev/singularity) there. I also write most of the [Singularity Society](https://singularitysociety.org) website and its [note](https://note.com/singsoc).
