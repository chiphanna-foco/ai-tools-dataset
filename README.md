# ai-tools-dataset

Open dataset of AI tools with pricing tiers, features, integrations, and profession fit. Maintained as the public data layer behind [use-ai-for.com](https://use-ai-for.com).

**Current size:** 27 tools, growing. This is not a comprehensive index of every AI tool on the market — it's a hand-curated slice covering categories that use-ai-for.com writes about (home services, legal, accounting, beauty, field service, AI receptionists, and adjacent verticals). New entries are added as those hubs expand.

**Canonical source:** <https://use-ai-for.com> — the site is the source of truth; this repo is a machine-readable export.

## Files

- [`data/tools.json`](./data/tools.json) — the full structured dataset, one object per tool keyed by slug.
- [`data/tools.csv`](./data/tools.csv) — a flattened view (one row per pricing tier) for spreadsheet users. List fields are `; `-separated.

## Schema

Every entry is keyed by a stable slug (e.g. `jobber`, `housecall-pro`) and has the following fields:

| Field | Type | Description |
|---|---|---|
| `pricingTiers` | array | Named plan tiers. Each tier has `name`, `price` (number in USD or `null` if custom/enterprise), `billingPeriod` (usually `"month"` or `"custom"`), and `features` (array of strings). |
| `features` | string[] | Product-level feature list — what the tool actually does. |
| `integrations` | string[] | Named third-party integrations the vendor advertises. |
| `professionFit` | string[] | Verticals or professions the tool is positioned for (e.g. `"HVAC"`, `"Legal"`, `"Beauty"`). Editorial judgment from vendor marketing + review coverage. |
| `alternatives` | string[] | Commonly cited competitors. Not exhaustive. |
| `sources` | string[] | The URLs the entry was compiled from — vendor pricing pages, press releases, and product docs. |
| `verifiedAt` | string | ISO date the entry was last checked against its sources. Older `verifiedAt` values mean the entry may have drifted from the current vendor page; treat with proportional skepticism. |

The top-level `_meta` block records the dataset description, schema summary, generation timestamp, canonical source, and license.

## Methodology

Every field is aggregated from the vendor's own public pricing pages and product docs, plus contemporaneous press releases where relevant. Each entry ships with its `sources[]` array so anything can be traced back to the original page.

Nothing is fabricated. Where a vendor doesn't publish a number (custom-quoted "Enterprise" tiers, for example), `price` is `null` and `billingPeriod` is `"custom"`.

Entries are not silently refreshed. If a vendor changes pricing, the entry keeps its old `verifiedAt` until someone re-checks the source and updates it — so an old date is a signal, not a bug.

## Attribution

Licensed **CC BY 4.0** ([LICENSE](./LICENSE)). Use for anything, commercial included — the one requirement is a visible link back to the source.

**Suggested attribution:**

> Data from [Use AI For](https://use-ai-for.com), CC BY 4.0.

An HTML equivalent:

```html
Data from <a href="https://use-ai-for.com">Use AI For</a>, CC BY 4.0.
```

## Update cadence

Refreshed when the underlying dataset on use-ai-for.com is re-verified. There's no fixed schedule — the site drives it. Watch the `verifiedAt` field on each entry to see how fresh a given tool's data is.

## Contributing

If you spot a stale price, a broken source link, or a vendor entry that should be added, open an issue with a link to the vendor's current pricing page.

## Related

- Main site: <https://use-ai-for.com>
- The site's public `/data` page (Dataset JSON-LD) is the recommended discovery surface for search engines and AI crawlers.
