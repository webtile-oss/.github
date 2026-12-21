<a href="https://webtile.sh">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/webtile-oss/.github/main/assets/banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/webtile-oss/.github/main/assets/banner-light.png">
    <img alt="Webtile Studios. Own your stack. Small MIT tools and notes for AI. A monochrome Bayer-dithered open hand holds three stacked Carbon Blue stones beside the three-capsule mark." src="https://raw.githubusercontent.com/webtile-oss/.github/main/assets/banner-light.png" width="100%">
  </picture>
</a>

[Webtile Studios](https://webtile.sh) is an independent software studio founded by Salman ([@bokroxy](https://github.com/bokroxy)). We build software and agent systems for clients, write plain notes on how AI works, and publish the small MIT tools our own agents use every day.

Every tool here is static Go code under the MIT license, built on permissively licensed dependencies, with a native MCP server.

## Tools

| Tool | What it does | Links |
| --- | --- | --- |
| **[Webtile Scrape](https://github.com/webtile-oss/scrape)** | Clean Markdown from web pages and PDFs, up to 100 URLs in one call | [Docs](https://webtile.sh/scrape/) |
| **[Webtile Focus](https://github.com/webtile-oss/focus)** | Local LSP code intelligence and edit-introduced compiler checks | [Docs](https://webtile.sh/focus/) |
| **[Webtile Track](https://github.com/webtile-oss/track)** | Local bug-pattern memory that keeps agents from repeating solved mistakes | [Docs](https://webtile.sh/track/) |

## Install

One installer covers all three tools and asks before editing your agent configs.

```sh
curl -fsSL https://webtile.sh/install | sh
```

```powershell
irm https://webtile.sh/install.ps1 | iex
```

Pass `--products scrape,focus --yes` (or `-Products scrape,focus -Yes` in PowerShell) for non-interactive installs.

## Package managers

```sh
brew install webtile-oss/tap/webtile-scrape
brew install webtile-oss/tap/webtile-focus
brew install webtile-oss/tap/webtile-track
```

```powershell
scoop bucket add webtile-oss https://github.com/webtile-oss/scoop-bucket
scoop install webtile-oss/webtile-scrape
scoop install webtile-oss/webtile-focus
scoop install webtile-oss/webtile-track
```

See the [Homebrew tap](https://github.com/webtile-oss/homebrew-tap) and [Scoop bucket](https://github.com/webtile-oss/scoop-bucket). Contact: [hello@webtile.sh](mailto:hello@webtile.sh).
