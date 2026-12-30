# Gumroad SEO Publisher: a Claude skill that works with Gumroad MCP

[![M8ven Verified Publisher](https://m8ven.ai/badge/mcp/osama-bin-abdullah/gumroad-seo-publisher?variant=verified)](https://m8ven.ai/mcp/osama-bin-abdullah/gumroad-seo-publisher?s=readme)

Give Claude one messy sentence about your digital product. Get back a complete, SEO-ready Gumroad listing, then have it saved as a draft in your store through the Gumroad MCP connector.

**Now in Claude's plugin directory.** In Claude, open **Plugins** and search for "Gumroad". Look for **SEO Publisher for Gumroad (unofficial)**.

## What it does

- Writes your title, URL slug, summary, 400 to 800 word sales page, FAQ, tags, price and image briefs
- Fills gaps in your idea and clearly marks each guess as an `[Assumption]`
- Creates an **unpublished draft** in your Gumroad store after you say yes
- Publishes only when you say "Publish [Product Name]"
- Writes Pinterest, X/Reddit and blog launch copy when you ask

## Why it works

**For Google:** one clear keyword goes in your title, URL, summary and opening lines. The FAQ uses the full questions buyers type into search.

**For Gumroad Discover:** each listing gets a specific category and 5 focused tags, which Gumroad uses to match products to shoppers.

**For buyers:** short paragraphs, exact deliverables and an honest "not for you" section answer doubts before checkout.

No tool can promise rankings or sales. This one gets the basics right every time.

## Free and paid versions

This skill is free and complete for writing one listing at a time. If you want help with your whole store, there is also a paid skill, **Growth Pro for Gumroad (unofficial)**.

| | This free version | Growth Pro (paid) |
|---|---|---|
| Write one full listing | Yes | Yes |
| Save it as a draft in Gumroad | Yes | Yes |
| Score your whole store out of 100 | No | Yes |
| Compare 10 or more similar products | One basic search | Yes |
| Bundles, price tiers and discount codes | No | Yes |
| Up to 10 listings in one batch | No | Yes |
| 14-day launch plan with 3 emails | No | Yes |
| Review your views and sales | No | Yes |

[See Growth Pro for Gumroad on Agensi](https://www.agensi.io/skills/growth-pro-for-gumroad-unofficial). It is a separate paid product by the same author, sold outside Claude's directory. You don't need it: this free version works fully on its own.

## Set up in 3 steps

### 1. Connect Gumroad MCP to Claude

1. In Claude, open **Settings > Connectors > Add custom connector**.
2. Paste `https://gumroad.com/claude/v1/mcp`
3. Sign in to Gumroad and approve access.

Gumroad's own guide is at [gumroad.com/claude](https://gumroad.com/claude). Menu names and custom connector access can vary by plan and organization.

### 2. Add the skill

**From the plugin directory (easiest)**

In Claude, open **Plugins**, search for "Gumroad" and add **SEO Publisher for Gumroad (unofficial)**.

**As a skill**

1. Download [`gumroad-seo-publisher.zip`](gumroad-seo-publisher.zip) from this page. Open it, then choose **Download raw file**. Don't unzip it.
2. In Claude, open **Plugins > Add > Upload plugin** and choose the ZIP. If you see **Customize > Skills** instead, choose **+ > Create skill > Upload a skill**.
3. Make sure the skill is switched on. Skills also need code execution to be enabled in your Claude settings.

**As a Project**

Create a Claude Project and paste the contents of `SKILL.md` into its instructions.

### 3. Give it one sentence

> Write a Gumroad listing for my budget spreadsheet for college students, $12

Review the listing, say yes to the draft, upload your files, then say "Publish [Product Name]".

See [EXAMPLES.md](EXAMPLES.md) for a full sample.

## FAQ

**Will it publish something by accident?**
The skill tells Claude to create drafts only and to wait for your approval. A draft is not for sale until you publish it. For extra control, keep Claude's approval prompts on for Gumroad.

**Does it work without the Gumroad connector?**
Yes. You get the full listing in chat to copy into Gumroad yourself.

**Can I replace a file after it is attached?**
The connector can add a file but not remove one. Attach the new version, then delete the old one in Gumroad's product editor.

**Do I still need to upload my files?**
Usually, yes. Claude cannot send a file from your chat to Gumroad. It can attach files (up to 250 MB each) and cover images from public https links. Upload thumbnails in Gumroad.

**Why can't I publish my draft?**
Gumroad needs a confirmed email address and payouts set up first. Claude will tell you what is missing.

**Can I trust the assumptions?**
Treat them as suggestions. Check each one before you publish, especially what is included, file formats and price.

**Does it work in other languages?**
Yes. Write to it in your language, or tell it which language to use.

---

## Licence

Free to use for yourself, your business and your clients. Please don't resell or redistribute it. See [LICENSE.md](LICENSE.md).

This is an independent community skill. It is not made or endorsed by Gumroad or Anthropic, and it is not the Gumroad MCP connector itself.
