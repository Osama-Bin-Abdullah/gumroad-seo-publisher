# SEO Publisher for Gumroad (unofficial)

Give Claude one messy sentence about your digital product. Get back a complete Gumroad listing, then have it created as a draft in your store.

This is an independent community plugin. It is not made or endorsed by Gumroad or Anthropic.

## What it does

- Writes your title, URL slug, summary, sales page, FAQ, tags, price and image briefs
- Fills gaps in your idea and marks each guess as an `[Assumption]`
- Creates an **unpublished draft** in your Gumroad store after you say yes
- Publishes only when you ask it to publish that product
- Writes Pinterest, X, Reddit and blog launch copy when you ask. It never posts them.

It cannot promise rankings or sales.

## Set up

1. Add this plugin in Claude and make sure it is switched on.
2. To create drafts, connect Gumroad in Claude's connector settings and sign in. You can also add it as a custom connector with the address `https://gumroad.com/claude/v1/mcp`.
3. Start a chat and describe your product.

Without the Gumroad connector you still get the full listing to copy and paste.

## Example prompts

1. `Write a Gumroad listing for my budget spreadsheet for college students, $12.`
2. `I made a 40-page PDF meal prep guide for night-shift nurses. Write the listing and create it as a draft in my Gumroad store.`
3. `My Gumroad title is "Icon Pack v2" and nobody clicks it. Give me a better title, summary and 5 tags. It has 200 SVG icons for app designers.`
4. `Publish Budget Spreadsheet for Students` (after your files are uploaded)

A full sample is in `skills/gumroad-seo-publisher/EXAMPLES.md`.

## What it runs, sends and reads

- The plugin is written instructions only. It contains no code, hooks, servers or tracking.
- It does not collect or store any data, and the author receives nothing from your chats or store.
- If you connected Gumroad, Claude uses that connector to read your account status and product list, search public Gumroad products, and create, edit or publish the product you approve. Gumroad handles that data under its own privacy policy.
- Payments and buyers are handled by Gumroad. The plugin does not move money.

See [PRIVACY.md](PRIVACY.md).

## Troubleshooting

| Problem | What to do |
|---|---|
| Claude doesn't use the plugin | Check that it is switched on, or mention Gumroad in your request |
| No draft is created | Check that the Gumroad connector is connected and turned on in the chat |
| Your draft can't be published | Confirm your email and set up payouts in Gumroad |
| A chat attachment isn't on the product | Upload it in Gumroad, or share a public https link up to 250 MB |
| An old file is still attached | Delete it in Gumroad's product editor. The connector can add files but not remove them |

## Support

Open an issue at https://github.com/Osama-Bin-Abdullah/gumroad-seo-publisher/issues

## Licence

Free to use for yourself, your business and your clients. No resale. See [LICENSE](LICENSE).
