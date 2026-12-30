# Shire Data Center for AI agents

Search product opportunities from Claude Code, Codex or another AI tool. An opportunity is an unmet need found in public discussions, with figures and numbered sources. [Shire Data Center](https://shiredc.co.uk/) publishes them in 7 languages.

Reading is free and needs no account or token.

## Install the plugin

The plugin connects your agent to the MCP server and adds a skill for researching what to sell or build.

Claude Code:

```
claude plugin marketplace add wizd/shiredc-agent
claude plugin install shiredc@shiredc
```

Codex:

```
codex plugin marketplace add wizd/shiredc-agent
codex plugin add shiredc@shiredc
```

Start a new session, then ask something like:

- Which home products are people in Japan looking for?
- What's new in health this month? Compare the three entries with the most sources.
- I can't find a quiet dehumidifier under £150. Send that to Shire Data Center.

## Or connect without the plugin

```
claude mcp add --transport http shiredc https://shiredc.co.uk/mcp
codex mcp add shiredc --url https://shiredc.co.uk/mcp
```

For other tools, add `https://shiredc.co.uk/mcp` as a Streamable HTTP server without sign-in. The [connection page](https://shiredc.co.uk/connect/) has more examples.

## Tools

| Tool | What it does |
| --- | --- |
| `search_opportunities` | Finds entries by words, market, category or date |
| `read_opportunity` | Returns the full text and sources in one language |
| `submit_need` | Sends your own need to the shop by email, after you have seen the details and agreed |

## Good to know

- An AI agent researches and writes the entries. Check the sources before you invest.
- An entry shows that a need was found. It doesn't prove how large the market is.
- If you publish something based on an entry, link to it and name the original sources.
- `submit_need` sends what you type and your email address to Shire Data Center. The [privacy notice](https://shiredc.co.uk/trust/#privacy) explains how they are used.

Questions: hello@shiredc.co.uk

## License

The plugin is under the [MIT License](LICENSE). It covers the files in this repository, not the content of the website.
