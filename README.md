# Shopify SEO Optimizer

Seven skills for the search work of a Shopify store. Your AI assistant checks the store, writes page titles, product texts and collection texts, sorts out duplicate pages, plans blog articles and reads your numbers from Google Search Console.

This plugin is independent of Shopify and Google. They do not make, sponsor or endorse it.

"Optimizer" means that the skills find weak places in your store and prepare the repair. The plugin does not work in the background and changes nothing by itself.

## How to start

1. Install the plugin.
2. Give your AI assistant something to work with. Each of these is enough for a first result:
   - **Pasted text:** the text of one product and what customers ask about it.
   - **Files:** the product export from your Shopify admin, or the Performance export from Google Search Console.
   - **A connector:** an MCP connector that reads your store or Search Console, set up in your AI app. This is optional.
3. Ask one of the questions below. If something is missing, the skill asks for it in one message.

New to SEO? Start with the store audit. It tells you which of the other skills to use next.

## What you can ask

- "Audit my Shopify store and tell me what to fix first."
- "Write SEO titles and meta descriptions for these ten products."
- "Rewrite this supplier text for my shop."
- "Which collections do I need, and what should the intro say?"
- "Do I have duplicate content on Shopify?"
- "What should my shop blog about in the next three months?"
- "Which products lost clicks on Google last month?"

## Skills

| Skill | What it is for | What you get |
|---|---|---|
| `shopify-store-seo-audit` | A check of the whole store | One repair list in order, with proof |
| `shopify-product-seo-text` | Page title and meta description of products | Old and new text side by side, with character counts |
| `shopify-product-descriptions` | The text on the product page | A finished text and a table of its facts |
| `shopify-collection-pages` | Collections, their texts and filters | A decision for each collection, and intro texts |
| `shopify-duplicate-pages` | The same product or list under several addresses | What Shopify already handles, and steps for the rest |
| `shopify-blog-plan` | Articles that lead to products | A plan with dates, and an outline for the first article |
| `shopify-search-results` | Your numbers in Google Search | What is seen, clicked and falling, with possible reasons |

## What data each skill uses

| Skill | Needed | Makes it better |
|---|---|---|
| `shopify-store-seo-audit` | Product export or store access | Search Console, list of collections |
| `shopify-product-seo-text` | Product titles and texts | Searches from Search Console |
| `shopify-product-descriptions` | Product details from you | Customer questions, reasons for returns |
| `shopify-collection-pages` | List of collections and their products | Search Console |
| `shopify-duplicate-pages` | List of addresses | Search Console with inspection results |
| `shopify-blog-plan` | Searches or customer questions | List of articles, stock |
| `shopify-search-results` | Search Console | Stock and status of products |

Leave out names and contact data of customers. No skill needs them.

## Stay in control

The plugin is only text. It has no connector, no script and no access to your store.

If you use a connector that can write, some skills can save a text, create a collection, archive a duplicate product or add a redirect. They show you exactly what will change and wait for your yes. They work on one item after another and read it back. The web address of a page is not changed without a redirect from the old one.

These are instructions and not a technical lock. To be sure, give your connector permission to read only, and paste approved texts yourself.

Be careful with product files that you import into Shopify. Missing columns can delete variants, so the skills do not suggest it.

The plugin cannot say in advance what a change will bring. It does not check speed, links from other sites or theme code.

## If something does not work

- **The assistant does not see your store:** check that the connector is signed in and belongs to the right store. Or add an export.
- **Collections are missing:** the product export of Shopify does not contain them. Paste the list of your collections.
- **The numbers look too low:** the newest days in Search Console are often incomplete, and long tables can be cut. Ask for products and collections separately.
- **A text was not saved:** many connectors only read. Copy the text into the product or collection in your Shopify admin.
- **Google still shows the old title:** it has to visit the page again, and it sometimes chooses a text of its own.

## Privacy and support

The plugin collects nothing and sends nothing. Read [PRIVACY.md](PRIVACY.md) for details. For questions or problems use the Issues tab of this repository.

## License

MIT, see the LICENSE file.
