<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/frugale-lockup-reverse.svg">
    <img src="brand/frugale-lockup.svg" alt="Frugale" width="300">
  </picture>
</p>

<p align="center">Claude Code that spends fewer tokens on the same work. <a href="https://frugale.dev">frugale.dev</a></p>

<p align="center"><em>It works for you, not instead of you.</em></p>

Frugale was InkaNode's first product and is still its main one. This repository holds no code. Frugale has its own organization: **[github.com/frugale](https://github.com/frugale)**.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/frugale/plugin/main/docs/charts/how-it-works-dark.png">
  <img src="https://raw.githubusercontent.com/frugale/plugin/main/docs/charts/how-it-works-light.png" alt="Your request enters Claude Code with Frugale on the main account. Frugale keeps replies short, context small and calls few. Bounded work (search, edit, run) goes to secondary accounts: Claude, Codex, Grok, Antigravity, OpenCode or API keys. A summary and the diff come back to the main chat, so the main account's limits last longer." width="720">
</picture>

## Products

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="brand/frugale-lockup-reverse.svg">
  <img src="brand/frugale-lockup.svg" alt="Frugale" width="240">
</picture>

A low-token working mode for Claude Code. Type `/frugale` once and it stays on for the session: it keeps the context small, makes fewer calls and keeps replies short. On Opus it can hand larger changes to other accounts you own, so your main account's limits last longer. MIT license.

**[github.com/frugale/plugin](https://github.com/frugale/plugin)**

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="brand/deck-lockup-reverse.svg">
  <img src="brand/deck-lockup.svg" alt="Frugale Deck" width="240">
</picture>

An open-source Windows desktop client that wraps the official Claude Code CLI. It adds session history, attachments, voice, several accounts, usage limits and automatic handoffs with Frugale. Version 0.1.0 has a Windows installer in [Releases](https://github.com/frugale/deck/releases). MIT license.

**[github.com/frugale/deck](https://github.com/frugale/deck)**

## Results

On ponytail's benchmark, Frugale cost less per run than plain Claude Code on every model it was run on: 24% less on Haiku, 11% less on Sonnet and 42% less on Opus.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/frugale/plugin/main/docs/charts/tools-dark.png">
  <img src="https://raw.githubusercontent.com/frugale/plugin/main/docs/charts/tools-light.png" alt="Cost per run, plain Claude Code = 100%. Haiku 5.5: caveman 106% (estimate), ponytail 76%, Frugale 76%. Sonnet 5.5: caveman 124%, ponytail 90%, Frugale 89%. Opus 5.5: caveman 115% (estimate), ponytail 62%, Frugale 58%." width="720">
</picture>

The method and the full results are in the [Frugale README](https://github.com/frugale/plugin#results).

## Links

- Code, releases and issues: [github.com/frugale](https://github.com/frugale)
- Website: [frugale.dev](https://frugale.dev) (coming soon)
- InkaNode: [inkanode.com](https://inkanode.com)

---

<p align="center"><a href="https://inkanode.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/inkanode/.github/main/brand/powered-by-dark.svg"><img src="https://raw.githubusercontent.com/inkanode/.github/main/brand/powered-by-light.svg" width="184" height="40" alt="Powered by InkaNode"></picture></a></p>
