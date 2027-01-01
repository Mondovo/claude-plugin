# Mondovo

Build, edit and publish professional websites without leaving the conversation.

Describe your business to get a complete draft or compare three homepage
designs first. Preview the website, ask for changes in plain words ("make the hero darker",
"add a pricing page"), and publish to the web. Everything lands in your Mondovo
account with full version history, so any change can be undone.

## What's inside

- **Mondovo connector** — connects Claude to your Mondovo account at
  `https://app.mondovo.com/api/mcp/claude`. You sign in with your Mondovo account
  and choose which workspaces (one, or all of yours) and permissions to grant.
- **Skills** that teach Claude the workflow:
  - `onboarding` — answers explicit getting-started questions without opening a site gallery
  - `build-a-website` — gathers a strong brief, builds an editable draft or
    compares three homepage designs, and helps you publish
  - `edit-a-website` — picks the right way to change text, layout, styling or
    pages, and undoes changes

## Use it

1. Install the plugin, then connect the Mondovo connector from the plugin's
   **Connectors** tab and sign in.
2. Try a prompt:
   - "Build a website for my bakery in Austin"
   - "Show me my Mondovo sites"
   - "Make the hero on my site darker"

You need a Mondovo account. You can preview a draft before going live.
Ask Mondovo to check hosting for your site. If hosting is needed, Launch is a
one-time payment for that site with 500 visitors included. Pro is a subscription
with no visitor limit. Both support custom domains. Mondovo shows the local price
before you pay. Some existing accounts retain free publishing rights.

Logos and social copy packs use Creative Studio credits, and Claude
confirms with you before anything that costs credits.

## Data

The plugin itself runs no code and stores nothing. Its skills are instructions
for Claude, and its only network destination is the Mondovo connector above.
Through that connector, Claude sends the details you give it — business
description, requested changes, uploaded reference images, and publishing
choices — to your Mondovo account, and reads back your sites, designs, job
status and, if you use them, your Creative Studio brands, content calendar and
the contacts and form submissions your site has collected. Access is limited to the workspaces and permissions you
approve at sign-in, and to your own role in each workspace, and you can disconnect at any time from Mondovo →
Settings → Connected Apps.

Privacy policy: https://mondovo.com/privacy · Terms: https://mondovo.com/terms

## Support

Help center: https://mondovo.com/help-center · Email: support@mondovo.com


## Gemini CLI

This repository also includes `gemini-extension.json`. Gemini CLI uses that
manifest and the shared `skills/` directory; Claude uses `.claude-plugin/`
and `.mcp.json`.

Install from your terminal:

```sh
gemini extensions install https://github.com/Mondovo/claude-plugin
```

Restart Gemini CLI, then sign in to your Mondovo account when prompted.
If authentication is needed, run `/mcp auth mondovo`; use `/mcp list` to check
the connection. Gemini connects through Streamable HTTP to
`https://app.mondovo.com/api/mcp/sites`, using automatic OAuth discovery.
Choose the workspace and permissions to grant at sign-in. The same data and
permission disclosures above apply to Gemini; its connector endpoint is the
`/api/mcp/sites` URL.

Gallery discovery requires a public GitHub repository with the
`gemini-cli-extension` topic and this manifest at the repository root. Google
crawls tagged repositories daily and lists extensions that pass validation.

## Kimi

The same repository includes Kimi's native `kimi.plugin.json` manifest and
shares the website workflow skills. In Kimi Code, run:

```text
/plugins install https://github.com/Mondovo/claude-plugin
```

Run `/reload` or start a new session, then authorize Mondovo when prompted.
For browser-based authorization, use `/mcp-config login mondovo` if needed.
Kimi uses `https://app.mondovo.com/api/mcp/sites`; the data and permission
disclosures above also apply to this endpoint. In Kimi Work, Plugin Builder
can import the repository into the Personal tab. Marketplace publication is
a separate application after importing and testing the personal plugin.
