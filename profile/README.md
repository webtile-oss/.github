<a href="https://webtile.sh">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/webtile-oss/.github/main/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/webtile-oss/.github/main/assets/banner-light.svg">
    <img alt="Webtile. Small MIT-licensed tools from the Webtile studio. The Webtile tile mark, drawn large, with its first tile in Scrape yellow." src="https://raw.githubusercontent.com/webtile-oss/.github/main/assets/banner-light.svg" width="100%">
  </picture>
</a>

Webtile is an independent software studio founded by Salman ([@bokroxy](https://github.com/bokroxy)). This organisation holds the tools Webtile publishes as open source. Client work and commercial software live in [webtile-sh](https://github.com/webtile-sh).

Every tool here is original code under the MIT license, built only on permissively licensed dependencies.

## Tools

[Webtile Scrape](https://github.com/webtile-oss/scrape) turns web pages into clean Markdown for AI agents. It is one static Go binary with a built-in MCP server and handles up to 100 URLs in one call. More at [webtile.sh/scrape](https://webtile.sh/scrape/).

## Registries

The [Homebrew tap](https://github.com/webtile-oss/homebrew-tap) and the [Scoop bucket](https://github.com/webtile-oss/scoop-bucket) carry every tool from this organisation.

```sh
brew install webtile-oss/tap/webtile-scrape
```

```powershell
scoop bucket add webtile-oss https://github.com/webtile-oss/scoop-bucket
scoop install webtile-oss/webtile-scrape
```
