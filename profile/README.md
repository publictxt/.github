# PublicTxt

An open ecosystem for federated public knowledge infrastructure built on plaintext and git.

Your notes stay as plain Markdown in a git repo you own. PublicTxt publishes them for free as a static site with client-side faceted search, and lets wikis find, follow, mirror and fork each other. No central platform, no lock-in, no cost.

## Principles

- **Plaintext first:** content is portable Markdown, readable without any tool.
- **Git as infrastructure:** storage, history, sync and distribution come free.
- **Federated by design:** link to and follow other people's repos rather than a central platform.
- **Tool-agnostic:** works with Obsidian today, with a static web view and libraries for other clients.

## Repositories

| Repo | What it does | Stack |
|---|---|---|
| [publictxt-pages](https://github.com/publictxt/publictxt-pages) | Static-site generator with client-side faceted search for PublicTxt and Obsidian repos | Python, Hugo, Pagefind |
| [obsidian-markdown-remotes](https://github.com/publictxt/obsidian-markdown-remotes) | Obsidian plugin that connects your vault to other Markdown wikis; mirror and fork content from any Markdown git repo | TypeScript |
| [obsidian-publictxt-facets](https://github.com/publictxt/obsidian-publictxt-facets) | Faceted tag search inside Obsidian, matching publictxt-pages | TypeScript |
| [publictext](https://github.com/publictxt/publictext) | Core concept, spec and documentation | Markdown |
| [publictxt.net](https://github.com/publictxt/publictxt.net) | .NET libraries; home of the planned web app, discovery node and aggregator | C#, .NET |

## Where things stand

**Works today:**

- Publishing a Markdown wiki as a searchable site
- Following, mirroring and forking other repos. For now this is through Obsidian on desktop, in an early-release plugin

**Next:**

- Polished releases of the two Obsidian plugins, working well together.
- A custom schema configured per repo, to follow wikis that organise folders and bookmarks differently.

**Later:**

- **PublicTxt Web:** follow and browse wikis in your browser, without Obsidian
- **Discovery node and aggregator:** find wikis beyond the ones you follow, through [aggregators](wiki/publictxt/projects/publictxt-web/PublicTxt%20Aggregator.md) (discovery nodes) that anyone can run. Each follows many repos and publishes an index of them as a Git repo. Early prototype in progress. Optional; any repo works without it.
- **ActivityPub integration:** take part in the wider fediverse.
- **Knowledge graph output:** export linked content as a queryable graph.

## Status

Phase 1 is done: publishing, faceted search, and following and mirroring remote repos work. Interfaces will change. Issues, ideas and PRs are welcome.

Maintained by [@jaysen](https://github.com/jaysen). Support this work by funding me at [ko-fi.com/jaysennaidoo](https://ko-fi.com/jaysennaidoo)
