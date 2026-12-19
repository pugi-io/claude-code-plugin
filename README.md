# Pugi for Claude

Pugi builds, checks and publishes websites. This plugin connects Claude to your Pugi account and teaches it how to use it: describe a site in plain words and get a built website with a preview link, change it, put it live on its own address, check any public website or GitHub repository for security issues, and browse the Pugi catalogue of sites to start from.

## Install

In claude.ai or the Claude desktop app, add **Pugi** from the plugin directory and connect the Pugi connector on the plugin's **Connectors** tab. In Claude Code:

```sh
claude plugin marketplace add pugi-io/claude-code-plugin
claude plugin install pugi@pugi
```

The first tool call opens a Pugi sign-in page in your browser (OAuth). If you do not have a Pugi account yet, you can create one there. In Claude Code, `/mcp` shows the connection state. No API key or token is stored in the plugin.

## What it does

| Skill | What Claude does with it |
| --- | --- |
| `build-website` | Turns your brief into a built website with a preview link |
| `change-and-publish` | Edits a site Pugi built, publishes it on its public address, lists what is published |
| `security-check` | Grades a public website's HTTPS, headers, cookies and exposed keys; finds leaked secrets, vulnerable dependencies and risky code in a public GitHub repository |
| `start-from-template` | Searches the public Pugi catalogue for a site to start from |

In Claude Code the skills are also available as `/pugi:build-website`, `/pugi:change-and-publish`, `/pugi:security-check` and `/pugi:start-from-template`.

## Example prompts

- "Build a website for my yoga studio in Lisbon: home, schedule, prices, about, contact. Calm colours, English and Portuguese."
- "Is https://example.com secure? Check its headers and give me a grade."
- "Check github.com/acme/shop for leaked secrets and vulnerable dependencies."
- "Show me restaurant sites in the Pugi catalogue I could start from."
- "Change the hero text to 'Open daily 8–20' and then publish the site."

## How a build works

Claude collects a brief and starts the build. A build card in the chat shows progress and the preview as the build runs; a site usually takes several minutes. You review the preview, ask for changes, and publishing happens only when you ask for it. When a site needs a logo, Pugi designs it as part of the site. Web apps are built in the Pugi console, not through this plugin.

## Spending and publishing

**Spending is off until you switch it on in Pugi Settings → AI assistants; you set a daily limit (up to $50); each build or change asks first and reports what it charged.**

Three tools can spend money from your Pugi plan allowance or prepaid credit: `build_site`, `edit` and `scan_repo` (after 3 included repository checks a day), plus the build card's **Try again**.

- **The switch.** Turn on **Allow AI assistants to spend** at https://app.pugi.io/settings/integrations#ai-assistants. It is off for every new account; while it is off, those tools run nothing, charge nothing and answer with the address of that setting. The other tools keep working. Only you can switch it, signed in to Pugi.
- **Your daily limit**, from $1 to $50 (default $20, UTC day). Each started action counts toward the day at its ceiling.
- **At most $15 per action**, and never above your daily limit. On prepaid credit you pay the actual cost, usually less.
- Over a limit the tool runs nothing and charges nothing. Every answer from a spending tool states what was charged and how much of today's limit is left; `get_balance` shows it too.

These tools are marked as tools that change things, so Claude asks you before each call unless you set that tool to always allow. You can also set those tools to **Blocked** under Tool permissions on the Pugi connector's page in Claude (in Claude Code, deny them in `/permissions`).

Publishing: only `publish` and the build card's **Publish** button put a site on the public internet, at its pugi.app address, after Pugi's security check of that code. A build stays on a private preview until then. No tool sends email, deletes anything, takes a card payment or changes account access. `buy_credits_link` only returns a checkout link that you open and pay yourself.

Website checks, catalogue search, status and publishing are free. Current prices: https://pugi.io/pricing.

## Data and privacy

The plugin itself stores nothing and runs no code on your machine. The tools send what you give them to Pugi's API at `api.pugi.io` over HTTPS: your brief and change instructions, the URL or repository you ask to check, and your catalogue query. Pugi keeps the sites it builds and the check results on your account so you can come back to them. A website check's summary (host, grade and counts) can be opened by anyone with its share link. A contact or booking form on a site Pugi builds saves each visitor's message to the site owner's Pugi account and emails it to the owner. Nothing else from the conversation is sent. Authentication uses OAuth 2.1 with your Pugi account. To disconnect, remove the connector in Claude (in Claude Code, `/mcp`); to have Pugi end every access it gave, write to support@pugi.io. Details: [privacy policy](https://pugi.io/privacy) and [terms](https://pugi.io/terms).

## Support

Help centre: https://pugi.io/support. Email: support@pugi.io. Documentation: https://docs.pugi.io. Issues with the plugin files: https://github.com/pugi-io/claude-code-plugin/issues.

## License

MIT. See [LICENSE](LICENSE).
