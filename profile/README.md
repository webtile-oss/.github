<a href="https://webtile.sh">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/webtile-oss/.github/main/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/webtile-oss/.github/main/assets/banner-light.svg">
    <img alt="Webtile. Small MIT-licensed tools from the Webtile studio. The four tiles of the Webtile mark in Scrape yellow, Search orange, Focus green, and Track pink." src="https://raw.githubusercontent.com/webtile-oss/.github/main/assets/banner-light.svg" width="100%">
  </picture>
</a>

[Webtile Studios](https://webtile.sh) is an independent software studio founded by Salman ([@bokroxy](https://github.com/bokroxy)). This organisation holds the open-source tools we publish for developers and AI agents. Client work and commercial software live in [webtile-sh](https://github.com/webtile-sh).

Every tool here is original Go code under the MIT license, built only on permissively licensed dependencies, and ships as a single static binary with a native MCP server.

## Tools

- **[Webtile Scrape](https://github.com/webtile-oss/scrape)** ([webtile.sh/scrape](https://webtile.sh/scrape/)): Single-binary web scraper and native MCP server. Fetches up to 100 URLs to clean Markdown.
- **[Webtile Focus](https://github.com/webtile-oss/focus)** ([webtile.sh/focus](https://webtile.sh/focus/)): Single-binary LSP code intelligence and native MCP server. Local definitions, references, and edit-introduced compiler diagnostics.
- **[Webtile Search](https://github.com/webtile-oss/search)** ([webtile.sh/search](https://webtile.sh/search/)): Single-binary web and vertical search engine and native MCP server. 13 zero-key primary sources plus open web search.
- **[Webtile Track](https://github.com/webtile-oss/track)** ([webtile.sh/track](https://webtile.sh/track/)): Single-binary codebase bug-pattern memory and native MCP server. Local SQLite Pattern Cards and silent-unless-hit hooks.

## Install

One installer covers all four tools and asks before editing your agent configs.

```sh
curl -fsSL https://webtile.sh/install | sh
```

```powershell
irm https://webtile.sh/install.ps1 | iex
```

For non-interactive installs, pass `--products <id> --yes` (for example `curl -fsSL https://webtile.sh/install | sh -s -- --products scrape,focus --yes`, or `-Products <id> -Yes` in PowerShell).

## Registries

The [Homebrew tap](https://github.com/webtile-oss/homebrew-tap) and the [Scoop bucket](https://github.com/webtile-oss/scoop-bucket) carry every tool from this organisation.

```sh
brew install webtile-oss/tap/webtile-scrape
brew install webtile-oss/tap/webtile-focus
brew install webtile-oss/tap/webtile-search
brew install webtile-oss/tap/webtile-track
```

```powershell
scoop bucket add webtile-oss https://github.com/webtile-oss/scoop-bucket
scoop install webtile-oss/webtile-scrape
scoop install webtile-oss/webtile-focus
scoop install webtile-oss/webtile-search
scoop install webtile-oss/webtile-track
```
