# PublicTxt

**An experimental open ecosystem for collaboration built on plaintext and git.**

Your notes stay as plain Markdown in a git repo you own. PublicTxt adds the layer that lets wikis find, follow and search each other: no central server, no lock-in, no cost.

## Principles

- **Plaintext first:** content is portable Markdown, readable without any tool.
- **Git as infrastructure:** storage, history, sync and distribution come free.
- **Federated by default:** link and follow other people's repos rather than a central platform.
- **Tool-agnostic:** works with Obsidian today, with a static web view and libraries for other clients.

## Repositories

| Repo | What it does | Stack |
|---|---|---|
| [publictext](https://github.com/publictxt/publictext) | Core concept, spec and documentation | Markdown |
| [publictxt-pages](https://github.com/publictxt/publictxt-pages) | Static-site generator with faceted client-side search for PublicTxt/Obsidian repos | Python, Hugo, Pagefind |
| [obsidian-publictxt-remotes](https://github.com/publictxt/obsidian-publictxt-remotes) | Obsidian plugin to connect your vault to other PublicTxt wikis | TypeScript |
| [obsidian-publictxt-facets](https://github.com/publictxt/obsidian-publictxt-facets) | Obsidian faceted tag search, matching publictxt-pages | TypeScript |
| [publictxt.net](https://github.com/publictxt/publictxt.net) | .NET web app and libraries for PublicTxt | C# / .NET |
| [curated-commons](https://github.com/publictxt/curated-commons) | Decentralised, zero-cost curation aggregation using git | — |

## Status

Build in progress - phase 1 done, but interfaces will change. Issues, ideas and PRs are welcome.

Maintained by [@jaysen](https://github.com/jaysen).
