# Shopify SEO Optimizer

Seven skills for the search work of a Shopify store. Your AI assistant checks the store, writes page titles, product texts and collection texts, sorts out duplicate pages, plans blog articles and reads your numbers from Google Search Console.

This plugin is independent of Shopify and Google. They do not make, sponsor or endorse it.

"Optimizer" means that the skills find weak places in your store and prepare the repair. The plugin does not work in the background and changes nothing by itself.

## How to start

1. Install the plugin.
2. Give your AI assistant something to work with. Each of these is enough for a first result:
   - **Pasted text:** the text of one product and what customers ask about it.
   - **Files:** the product export from your Shopify admin, or the Performance export from Google Search Console.
   - **Live data:** the plugin includes a connector to Ryze. Open the connector settings of your AI app, sign in to `ryze`, and connect your Shopify store and Google Search Console. This is optional and needs a Ryze account with an active plan or trial. Another MCP connector that reads the same data works too.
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

## About the included connector

The plugin includes one remote server, `https://tools.get-ryze.ai/mcp`. It is run by Ryze. Ryze is our own product and has paid plans. You do not need it to use the skills.

When you use live data for the first time, your AI app asks you to sign in to Ryze and choose a workspace. You never paste a password or API key into the chat. The assistant then sends requests to the server, and the server reads from the accounts you connected in Ryze.

**For this plugin the server can:**

- read products, collections, blog articles and pages of your store, with their search titles and descriptions;
- read Search Console reports and inspect single addresses;
- after your approval, save search titles and descriptions of products, collections, pages and articles, product descriptions, and article texts.

**By hand in the Shopify admin:** texts on collection pages, new collections, archiving products, redirects, changes of an address, and everything in the theme.

Other plugins use the same server, so it has more tools than this plugin needs. The assistant can see them after you sign in. They work only on platforms you connected:

- **Read:** campaigns, spend and results from Google Ads, Meta Ads, Microsoft Ads, TikTok Ads and LinkedIn Ads; ads in the public Meta Ad Library; Google Analytics 4 reports; Google Drive files and sheets; order totals of a Shopify store; WordPress posts and pages.
- **Change ads:** turn campaigns, ad groups, ads and keywords on or off, change budgets and bids, add keywords, create and edit Google search ads, add images and texts to Google Ads, and apply or dismiss Google Ads recommendations.
- **Spend money:** turning on a campaign or raising a budget spends money on your ad account. The server can also launch and change campaigns that Ryze manages for you. They spend your ad budget and carry a Ryze fee. It can approve, reject or undo changes that Ryze suggests.
- **Publish and edit:** create, edit and publish WordPress posts and pages, submit a sitemap to Search Console, and create or edit Google Docs and Sheets.
- **Delete:** delete or archive campaigns, ad groups and ads on Meta, TikTok and LinkedIn, remove keywords and assets, move WordPress posts and pages to the trash, and delete sitemaps and scheduled reports. Some of these cannot be undone.
- **Schedule and connect:** create tasks that Ryze runs on its own and emails the result, and create a one-time link that connects another platform to your workspace.

It has no tools that control a web browser. The skills in this plugin use only the Shopify and Search Console part. In the settings of the connector you can block the tools you do not want, or have your assistant ask before it uses them.

## Stay in control

The plugin consists of text instructions and the address of the included connector. It has no scripts and no hooks. It can reach your store only after you sign in to a connector and connect the store there.

If your connector can write, some skills can save a text. With a connector that has these functions, they can also create a collection, archive a duplicate product or add a redirect. They show you exactly what will change and wait for your yes. They work on one item after another and read it back. The web address of a page is not changed without a redirect from the old one.

These are instructions and not a technical lock. To be sure, give your connector permission to read only, and paste approved texts yourself.

Be careful with product files that you import into Shopify. Missing columns can delete variants, so the skills do not suggest it.

The plugin cannot say in advance what a change will bring. It does not check speed, links from other sites or theme code.

## If something does not work

- **The assistant does not see your store:** check that the connector is signed in and that the right store is connected. Or add an export.
- **The connector says that a plan is needed:** live data through Ryze needs an active plan or trial. The skills also work with exports and pasted text.
- **Collections are missing:** the product export of Shopify does not contain them. Paste the list of your collections.
- **The numbers look too low:** the newest days in Search Console are often incomplete, and long tables can be cut. Ask for products and collections separately.
- **A text was not saved:** many connectors only read. Copy the text into the product or collection in your Shopify admin.
- **Google still shows the old title:** it has to visit the page again, and it sometimes chooses a text of its own.

## Privacy and support

The plugin itself collects nothing. With live data through the included connector, Ryze handles your data under its [privacy policy](https://www.get-ryze.ai/privacy) and [terms](https://www.get-ryze.ai/terms-of-use). Read [PRIVACY.md](PRIVACY.md) for details. For questions or problems use the Issues tab of this repository.

## License

MIT, see the LICENSE file.
