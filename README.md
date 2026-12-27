# Bylunch for Claude

[Bylunch](https://bylunch.ai) is an AI website builder. This plugin connects Claude to your Bylunch account, so you can change your website by asking for it.

Claude can read your pages, change words, pictures and layout, build new pages in your site's own colours and fonts, and see each page as a visitor would on a computer and a phone. Page changes wait in a draft. Claude asks before it publishes a page and before it deletes or replaces your work.

## What you need

A Bylunch account. Bylunch is in a free, invite-only beta with 100 places: [see how to join](https://bylunch.ai/beta/).

## Install it

In Claude Code:

```
/plugin marketplace add bylunch/plugin
/plugin install bylunch@bylunch
```

Then type `/mcp`, pick **bylunch** and sign in to your Bylunch account.

In Claude on the web or desktop, you can connect the same account without the plugin: add a custom connector with the address `https://mcp.bylunch.ai`. The steps are at [bylunch.ai/claude](https://bylunch.ai/claude/).

## Things to ask

- "Change the headline on my home page to 'Fresh bread by 7 a.m.' and show me how it looks on a phone."
- "Build a page for our spring workshop, in the same style as the rest of the site."
- "Check my pricing page before it goes live."

## What's inside

| Part | What it does |
| --- | --- |
| `edit-website` | Changes a page you already have |
| `build-page` | Builds a new page on your site |
| `check-page` | Reviews a page and lists what to fix, without changing it |
| Bylunch connector | The connection to your account at `https://mcp.bylunch.ai` |

## What it sends, and where

The plugin has no code that runs on your computer. Claude sends its requests to `https://mcp.bylunch.ai`: the page changes you ask for, and any small pictures you give it to upload. Bylunch sends back your site's pages, styles, forms' settings and pictures of your pages. You sign in on Bylunch's own page, so Claude never sees your password, and you choose which workspace it can use. You can disconnect it at any time in Bylunch under **Account**, then **Connect your AI**.

Read the [privacy policy](https://bylunch.ai/privacy/) and the [terms](https://bylunch.ai/terms/).

## Limits

- Claude edits sites that already exist. You create a site in the Bylunch app.
- Colours, fonts, forms and shared components have no draft, so changes to them are live as soon as they are saved. Claude tells you first.

## Help

Write to [support@bylunch.ai](mailto:support@bylunch.ai) or read the [help pages](https://bylunch.ai/help/).

## License

[MIT](LICENSE)
