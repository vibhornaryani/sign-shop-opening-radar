# Sign Shop Opening Radar

**For sign shops.** Every new restaurant, gym, salon or clinic needs a storefront sign before opening day, and local news usually announces the opening weeks ahead. Every Monday this n8n workflow reads your local news sites and emails you the businesses that are about to open in your cities.

Pairs with [sign-shop-quote-desk](https://github.com/vibhornaryani/sign-shop-quote-desk): this finds the jobs, the quote desk answers them.

## What a real run looked like (Tampa Bay, 12 Dec 2026)

13 recent articles from Whatnow, St Pete Catalyst and Tampa Bay Business Journal.

**Kept (9):** Naz's Halal Food (2122 W Brandon Blvd, Brandon), Naked Farmer (2631 4th St N, St. Petersburg), Chill Bros. Scoop Shop (1122 Central Ave, St. Petersburg), Fly Dance Fitness (12722 Starkey Rd, Largo), JETSET Pilates (400 Central, St. Petersburg), Layla Coffee Co., Burn Boot Camp, 4:AM Club and Life Time Wesley Chapel (the last four flagged "no street address yet").

**Dropped (4):** a cafe in Naples, a restaurant in Pinellas Park and a studio in Apollo Beach (outside the city list), and a roundup article about 4 gyms (not one business).

## How it works

```
Mondays 7am ─► Settings ─► One news search per business type (Exa, your news sites, last 30 days)
   ─► Skip articles already checked ─► AI reads each article (facts only)
   ─► Gate in code: one new location, in your cities, not open yet
   ─┬─► Save every checked article (data table)
    └─► Only leads ─► One email: business, address, opening date, stage, link
```

## Set up

1. Create an n8n data table called `opening_signals` with these text columns:
   `url, business, business_type, address, city, opening, stage, status, published, reason`
2. In n8n: **Import from file** → `workflow.json`. Pick the table in the three data table nodes.
3. Edit **Settings**: `metro`, `cities` (the towns you install in), `business_types`, `news_domains` (your local news sites), `send_to`.
4. Connect Exa, OpenAI and Gmail. **Run Now** once, then activate.

## What to do with the list

Reach out while they are still in build-out. Lead with their opening date and a lead time you can actually hit. A business 3 weeks from opening with no sign is the warmest job you will get.

---

Built by [Vibhor Naryani](https://github.com/vibhornaryani), GTM Engineer. [Book 15 minutes](https://cal.com/vibhornaryani/15min).
