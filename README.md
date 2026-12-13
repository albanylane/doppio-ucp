# Doppio UCP agent profile

Public agent profile for the Doppio iOS app, sent as `meta["ucp-agent"].profile`
in Shopify Catalog (UCP) requests. It declares catalog search/lookup only.
Checkout is handed off to Shopify via the product's `checkout_url`.

The app uses the jsDelivr URL pinned to a tag:

    https://cdn.jsdelivr.net/gh/albanylane/doppio-ucp@v1/ucp/agent-profile.json   (the Shop's roaster shelves)
    https://cdn.jsdelivr.net/gh/albanylane/doppio-ucp@v2/ucp/agent-profile.json   ("where to buy" searches)

`v2` adds the `dev.shopify.catalog.global` capability. Without it, Shopify's
Global Catalog leaves sellers and product links out of its answers.

GitHub Pages (`https://albanylane.github.io/doppio-ucp/ucp/agent-profile.json`)
is NOT used. Shopify rejects it ("Invalid cache control") because Pages serves
`cache-control: max-age=600` without `public`, and you can't change that header.

To change the profile: edit, commit, push, create a new tag (`v2`, …), then
update `ShopifyCatalogConfig.agentProfileURL` (the Shop) or
`GlobalCatalogConfig.publishedProfileURL` ("where to buy") in the app to the new tag.
