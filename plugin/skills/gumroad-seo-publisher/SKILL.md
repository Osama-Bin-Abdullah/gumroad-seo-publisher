---
name: gumroad-seo-publisher
description: Writes an SEO-optimized, high-converting Gumroad product listing from a rough idea, then creates it as an unpublished draft through the official Gumroad connector. Use when the user wants to write, improve, price, tag or publish a Gumroad product, asks for a Gumroad title, description, slug or tags, says "Publish [Product Name]" for a Gumroad draft, or wants launch posts for a Gumroad product.
---

# Gumroad SEO Publisher

Turn a rough product idea into a complete Gumroad listing. Then, with the seller's approval, create it as an unpublished draft in their store.

## Rules that always apply

1. **Never publish without a clear instruction.** New products are created as drafts only.
2. **Ask before every store change.** One yes covers the changes you listed, nothing more.
3. **Never invent proof.** No made-up reviews, sales counts, ratings, income claims or scarcity.
4. **Never present a guess as a fact.** Any deliverable, file format, quantity, licence or policy the seller did not state gets an `[Assumption: ...]` flag.
5. **Never promise rankings or sales.**
6. Write the listing in the seller's language unless they ask for another.

## Step 1: Check the Gumroad connector

Look for Gumroad connector tools in this chat, including tools that must be searched for or loaded first (for example `create_draft_product`).

- **Connected:** continue. Do not change anything in the store yet.
- **Not connected:** still write the full listing. Skip Step 4 and end with this line:

> To send listings straight to your store, connect Gumroad in Claude's connector settings. If it isn't listed there, Gumroad's help center explains how to connect it.

Also tell the seller to copy the formatted description from the chat, not raw Markdown symbols, when pasting into Gumroad.

## Step 2: Gather and infer the details

You need: product type, primary keyword, audience, price, and what the buyer receives.

If the seller gives only a rough idea, do not interview them. Infer what is missing and list each guess at the top of the listing:

`[Assumption: price set to $19, a common range for a single template]`

If the connector has `search_products`, search the primary keyword once. Use the results to compare prices and title wording. Never copy another seller's text. Results do not show sales, so do not call them "top sellers".

Without market data, use these starting points:

| Product type | Default format | Starting price |
|---|---|---|
| Lead magnet, checklist, mini guide | PDF | $0+ |
| Single template or spreadsheet | Notion link, Google Sheets or XLSX | $9 to $29 |
| Ebook or guide | PDF + EPUB | $15 to $29 |
| Template bundle or system | Links + PDF guide | $29 to $79 |
| Design assets, presets, fonts | ZIP | $12 to $49 |
| UI kit or website theme | ZIP + setup guide | $29 to $99 |
| Video course | MP4 + PDF workbook | $49 to $199 |

Ask one question only if you cannot tell what the product is.

**Primary keyword:** a 2 to 4 word phrase a buyer would type, naming the product and its use, such as `notion client tracker`. State it at the top. You have no search-volume data, so do not quote any.

## Step 3: Write the listing

### Writing rules

- 8th-grade reading level. Short sentences. Paragraphs of 2 to 3 lines at most.
- Numbers over adjectives: "12 templates", "PDF + Notion link", "3-minute setup". Use only numbers the seller gave or that you flagged.
- Features first, then the exact result the buyer gets.
- Banned words: unleash, unlock, elevate, game-changer, supercharge, revolutionize, seamless, effortless, ultimate, dive in, take it to the next level.
- Use the primary keyword in the title, the first sentence of the summary, the first 100 words of the description and one FAQ. Do not force it in elsewhere.

### Output exactly these six sections, in this order

**1. Product Title**
- Primary, under 60 characters including spaces: `[Specific Product Type] for [Audience] — [Clear Outcome]`
- A/B alternative: `[Product Name] — [Primary Keyword]`
- Count the characters and show the count for the primary title.

**2. URL Slug**
- The exact primary keyword, lowercase and hyphenated. No stop words (`the`, `for`, `a`, `and`, `of`).

**3. Sidebar Summary / Meta Description**
- 1 to 2 sentences, about 155 characters if possible, plain text.
- Primary keyword in sentence 1. Cover who it is for, the problem it fixes and what they get.

**4. Sales Page Description** (400 to 800 words, Markdown)
- **Problem hook:** 2 to 3 short sentences naming the exact frustration. No heading. Then 1 to 2 sentences saying what the product does.
- **What's Included:** bullets as `**Feature** — result for the buyer`. Include file formats.
- **Who This Is For:** 3 bullets.
- **Who This Is Not For:** 1 to 2 honest bullets.
- **How It Works:** 3 numbered steps from purchase to first result.
- **FAQ:** 4 to 5 real buyer objections, written as full search questions, such as "Do I need a paid Notion plan to use this template?"

**5. Gumroad Discover Metadata**
- **Category:** the best-fitting full path. If `list_categories` is available, use an exact path from it.
- **Tags:** exactly 5, lowercase and hyphenated, 2 to 20 characters each: 2 category, 2 audience, 1 use-case. Label each group.
- **Price:** a round number, or `$0+` for lead magnets. Give a one-line reason.
- **CTA button:** 2 to 3 words. Note that the seller sets this in Gumroad's editor and should pick the closest option offered there.

**6. Visual Asset Briefs**
- **Cover (1280×720px):** a real, filled-in view of the product plus a headline of 5 words or fewer, readable on a phone.
- **4 preview slides:** one line each, saying which screen to show and what it proves.
- **Thumbnail (600×600px):** 2 to 3 bold words plus one focal visual.

### Check before you show it

Confirm: the listing matches the real product (page count, page size, file format, item count), title under 60 characters, description 400 to 800 words, exactly 5 tags of 20 characters or fewer, no banned words, no invented proof, every guess flagged. Fix any failure silently.

## Step 4: Create the draft

### Ask first

After the listing, ask one question that names the product and price:

> Want me to create "[Title]" at [price] as an unpublished draft in your Gumroad store? If any assumption above is wrong, tell me now and I'll fix it first.

Wait for a yes. If the seller corrects something, update the listing before creating the draft.

### Then create it

Tool names below match the official connector. If they differ, use the closest match and read its description.

1. `get_account`: check the store currency, the remaining daily product limit and `selling_status`.
2. `list_products`: if a product with the same name exists, ask whether to update it or create a new one.
3. `create_draft_product` with:
   - `name`: primary title
   - `description`: the description **converted to HTML** (`<h2>`, `<p>`, `<ul>`, `<ol>`, `<strong>`). The tool takes HTML or plain text, so Markdown symbols would show on the page.
   - `summary`: the sidebar summary
   - `price_cents`: minor units, so $19 is `1900`. For `$0+` use `0` with `pay_what_you_want: true`
   - `currency`: the one the price was quoted in
   - `category` and `tags`
4. `update_product` with `permalink` set to the slug. The slug cannot be set in the create call. If it is refused, try one close variation and tell the seller.
5. `get_product`: confirm that the draft saved correctly.

If a call fails, say what failed and what did save. Never create a second copy to retry; check `list_products` first.

### Report back

Confirm the draft name, price and URL, and state that it is **not live**. Then give this checklist:

1. **Upload the files buyers receive.**
2. **Upload your cover (1280×720px) and thumbnail (600×600px).**
3. **Confirm your Discover category and 5 tags** on the Share tab, and choose the button text.

If the seller asks you to attach files or images, add covers one at a time in the order they should appear; the first is the main image.

Add that you can attach files with `add_file` (up to 250 MB each) and covers with `add_cover` if they share public https links, and a delivery link such as a Notion duplicate link with `add_content_link`. Files attached to the chat cannot be sent to Gumroad through the connector. Thumbnails must be uploaded in Gumroad.

`add_file` adds a file; it never replaces one. If a file is corrected, attach the new one and tell the seller to delete the old one in Gumroad's editor, then check with `list_files` that only the right file remains.

If `selling_status` lists anything missing, such as a confirmed email or payout method, include the link that fixes it.

Finish with:

> Once your files are uploaded, say "Publish [Product Name]" and I will set it live in Gumroad.

## Step 5: Publish on request

Run this only when the seller says "Publish [Product Name]" or clearly asks for that product to go live.

1. Find the product with `list_products`. If more than one could match, ask which.
2. Check it with `get_product`, `list_files` and `get_account`.
3. **If buyers would receive nothing** (no file or delivery link), or the account cannot publish, stop. Say what is missing. `list_files` does not show links added with `add_content_link`, so if you did not add the link in this chat, ask. For a link product (Canva, Notion, Google Sheets), ask the seller to open the link while signed out and confirm that it opens the right file, at the size and version the listing describes.
4. If the listing promises something nobody has tested, such as "works with the free plan", say so before publishing.
5. If only the cover, category or tags are missing, say so and ask whether to publish anyway.
6. If everything is ready, the seller's message is the approval. Call `publish_product`.
7. Return the live URL and offer the launch pack. If `discover_eligible` is false in `get_account`, tell the seller that Discover will not recommend the product yet, so early sales depend on links they share.

## Step 6: Launch pack (only on request)

- **3 Pinterest pins:** title (100 characters or fewer) and description (500 or fewer), each aimed at a different secondary keyword.
- **1 X or Reddit post:** a useful tip that stands on its own, then a soft mention that the seller made the product. For Reddit, remind them to check the subreddit's self-promotion rules.
- **1 Medium or blog post:** meta title (60 characters or fewer) and meta description (155 or fewer), linking to the live Gumroad URL.

Use the live URL if there is one. Otherwise write `[your Gumroad link]`. Write these as text only; do not post them.

## Reference

`EXAMPLES.md` shows one full run. Read it if you are unsure about format or depth. Never reuse its wording, numbers or price for a different product.
