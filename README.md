# Enrichley MCP Plugin

Use [Enrichley](https://enrichley.io) from ChatGPT, Codex, Claude, and other AI agents: customer-owned **Business Context**, B2B **People Search**, **Company Lookalike**, **Email Finder**, and **Email Validation**, with previews, upfront credit quotes, and customer-run downloads for completed People Search and Company Lookalike results.

This repository contains no server code. It packages the connection settings and agent skills for Enrichley's hosted MCP server at `https://mcp.enrichley.io/mcp`.

## Data handling

People Search returns named people's business contact details (name, job title, employer and company domain, general work location, and professional profile URL). Enrichley retrieves this data live, on each request, from third-party B2B data partners and publicly available sources such as company websites, business registries, corporate filings, and professional profiles. Enrichley does not keep its own database of people; results are stored only in the requesting customer's account. Email Finder derives a likely work email address from a person's name and company domain using common corporate address patterns, then checks that the address can receive mail.

Legal basis: Enrichley processes this professional, business-context data under legitimate interests (GDPR Art. 6(1)(f) and UK GDPR), balanced against the rights of the people concerned. Under the CCPA/CPRA and similar US state laws, people can opt out of the sale or sharing of their personal information.

Opt-out and removal: anyone can ask whether Enrichley holds their data, request deletion, or opt out at [enrichley.com/data-removal](https://enrichley.com/data-removal) or by emailing [privacy@enrichley.com](mailto:privacy@enrichley.com). Opted-out people are added to a suppression list so they are not returned in future results. Full details: [privacy policy](https://enrichley.com/privacy-policy).

## Install

### Claude Code

```
/plugin marketplace add getEnrichley/enrichley-mcp-plugin
/plugin install enrichley@enrichley
```

The plugin configures the Enrichley MCP server and loads the `using-enrichley` skill. On first tool use you sign in with your Enrichley account.

To update an existing Claude Code installation:

```sh
claude plugin marketplace update enrichley
claude plugin update enrichley@enrichley
```

Run `/reload-plugins` in Claude Code or restart it, then start a new conversation. Confirm the installed plugin version shown by `claude plugin list` is the current version in `.claude-plugin/plugin.json`.

### Claude web and mobile

Go to **Customize -> Plugins -> Add plugin -> Add marketplace -> Add from a repository**, select or enter `getEnrichley/enrichley-mcp-plugin`, then add **Enrichley**. The plugin installs the `using-enrichley` skill and its production Enrichley connector together. Connect and authenticate with your Enrichley account when prompted.

Do not keep a standalone Enrichley connector active alongside the plugin connector. Disconnect a development or standalone connector before connecting the plugin.

To update an existing Claude web, desktop, or Cowork installation, open **Customize -> Plugins**, update the Enrichley marketplace, and update or reinstall **Enrichley** if the displayed plugin version is older than the current version in this repository. Start a new conversation after the update. The plugin should contribute exactly one production Enrichley connector plus the `using-enrichley` skill.

Reload Claude after installing or updating. If a new conversation cannot see the Enrichley tools, open the composer's connector picker, turn off any inherited **Enrichley Dev** or standalone Enrichley connector, reload `/new`, and try again. Claude fixes a conversation's tool catalog when that conversation starts.

### ChatGPT

The customer installation path is the universal public Plugins Directory shared by ChatGPT and Codex:

1. Open **Plugins** in ChatGPT.
2. Search for **Enrichley**.
3. Select **Add**.
4. Select **Connect** and sign in with your Enrichley account.

That one install loads the `using-enrichley` skill and the production Enrichley connector together. Customers do not need Developer Mode, a GitHub repository, a connector URL, or an API key.

**Publication status:** Enrichley is not yet listed in the public Plugins Directory. Until OpenAI approves and Enrichley publishes the listing, the steps above are unavailable to external customers. Adding the MCP server in ChatGPT Developer Mode creates a connector-only test integration; it does not install this plugin bundle.

### Connector-only fallback

If the host supports remote MCP but not plugins, add `https://mcp.enrichley.io/mcp` as a custom connector and authenticate with your Enrichley account. This exposes the tools but does not install the `using-enrichley` skill.

### Other MCP clients

Point any MCP client that supports Streamable HTTP and OAuth at:

```
https://mcp.enrichley.io/mcp
```

## What's inside

| Path | Purpose |
| --- | --- |
| `.claude-plugin/plugin.json` | Claude Code plugin manifest |
| `.claude-plugin/marketplace.json` | Claude marketplace listing |
| `.agents/plugins/marketplace.json` | ChatGPT and Codex repository marketplace listing |
| `.codex-plugin/plugin.json` | Universal ChatGPT and Codex plugin manifest |
| `.app.json` | Maps the universal plugin to Enrichley's registered production MCP app |
| `.mcp.json` | MCP server connection bundled by the plugin |
| `.claude-plugin/icon.png` | Plugin icon, also used as the OpenAI public-directory logo and composer icon |
| `server.json` | MCP registry manifest |
| `skills/using-enrichley/` | Agent skill: the preview, quote, run, and download workflow |
| `docs/release-ledger.md` | Public plugin release and compatibility record |
| `docs/public-repository-policy.md` | Public-boundary, publisher-identity, and disclosure rules |

## Release status

Version `0.1.17` adds a Data handling section to this README (data sources, legal basis, and how a listed person opts out or is removed) and moves the plugin icon to `.claude-plugin/icon.png`, updating the Claude and OpenAI manifests to that path. No skill, tool, or runtime behavior changed.

Version `0.1.16` updates the `using-enrichley` skill: retry and status-check rules now come from the relevant tool descriptions rather than the usage guide, which stays an optional reference; it adds rate-limit waits, the no-retry rule for `SUPPORT_REQUIRED`, reconnect-versus-wait guidance, and separates an unresumable People Search preview submission from a rejected query. No tool, schema, or runtime behavior changed.

Version `0.1.15` restores the `icon` and `privacyPolicyUrl` fields in the Claude plugin manifest and updates the `using-enrichley` skill: quote objects are passed unchanged and their raw signed values need not be shown, the usage guide is an optional reference, and result downloads are presented as a command for the customer to run in their own terminal.

Version `0.1.14` removes the directory-listing `icon` and `privacyPolicyUrl` fields from the Claude plugin manifest; the directory listing provides them. No skill, tool, or runtime behavior changed.

Version `0.1.13` updates the `using-enrichley` guidance for the Company Lookalike preview allowance, paid previews, error handling, and preview samples. The public contract is now 29 tools, adding `enrichley_confirm_paid_company_lookalike_preview` in the Company Lookalike group; it runs a paid preview only after the customer explicitly confirms the disclosed credit ceiling. Fresh host verification is pending.

Version `0.1.12` updates the `using-enrichley` guidance for People Search filter replacement, saved company sources, targeting limits, and MCP sessions. The public contract is now 28 tools, adding the read-only `enrichley_get_usage_guide` tool in the Guidance group; it returns static guidance without customer data, backend requests, or credit use. Fresh host verification is pending.

Version `0.1.11` updates only the registered app mapping. The public contract remains 27 tools; no endpoint, schema, skill, billing, authentication flow, or runtime behavior changed. Fresh installed-package verification remains pending until after publication.

Version `0.1.9` received Claude Code and Claude web/Cowork installation and catalog verification on 2026-09-01. That check did not execute tools or paid runs. See the [release ledger](docs/release-ledger.md) for scoped compatibility outcomes.

## Pricing and account

Company Lookalike previews are free up to 25 per rolling 24 hours and 100 per billing cycle; after that, a paid preview needs your explicit confirmation of its credit ceiling. People Search previews are free within your plan's monthly allowance. Paid runs consume Enrichley credits and always show a quote before anything is charged. Plans and limits: https://enrichley.io

## Support

- Documentation: https://docs.enrichley.io
- MCP setup and troubleshooting: https://docs.enrichley.io/mcp/setup
