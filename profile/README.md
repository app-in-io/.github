<h1 align="center">
  <img src="https://raw.githubusercontent.com/app-in-io/.github/main/profile/logo.svg" alt="AppIn" width="80"><br>
  AppIn
</h1>

<h3 align="center">AI site search for online stores</h3>

<p align="center">
  Shoppers type what they mean. AppIn finds the right products.<br>
  WooCommerce plugin, Shopify app and REST API. Hosted in the EU.
</p>

<p align="center">
  <a href="https://app-in.io">Website</a> ·
  <a href="https://docs.app-in.io">Docs</a> ·
  <a href="https://my.app-in.io">Dashboard</a>
</p>

---

### What AppIn does

- **Finds products by meaning.** A search for "warm jacket for hiking" finds products that say "insulated outdoor parka".
- **Reads the query.** AppIn understands typos, product descriptions and a price limit in the query.
- **Works in 100+ languages.** You do not need a separate setup for each language.
- **Answers in a chat.** AppIn AI is a chat assistant that finds products and answers questions about your store.

### Get started

| Platform | Install |
|---|---|
| WooCommerce | [AppIn Search on WordPress.org](https://wordpress.org/plugins/appinio-search/) |
| Shopify | [AppIn Search on the Shopify App Store](https://apps.shopify.com/appinio-search) |
| WordPress chat | [AppIn AI chat on WordPress.org](https://wordpress.org/plugins/appinio-chat/) |
| Any site | [REST API](https://docs.app-in.io) |

You can start free. You do not need a card.

### Search with the API

```bash
curl -X POST https://api.app-in.io/v1/search/products \
  -H "X-API-Key: sk_live_your_key" \
  -H "Content-Type: application/json" \
  -d '{"query": "comfortable running shoes under 100 euro"}'
```

The response gives the matching products in order of relevance. Read the [API reference](https://docs.app-in.io) for all parameters.

### Open source

The WordPress plugins are open source (GPL-2.0):

- [appin-woocommerce](https://github.com/app-in-io/appin-woocommerce) — AppIn Search for WooCommerce
- [appin-chat](https://github.com/app-in-io/appin-chat) — AppIn AI chat for WordPress
