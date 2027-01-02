<img src="brand/logo/nightfall-motion.svg" width="64" height="64" alt="">

# vampiric.cloud

[![Vampiric Cloud beside a floating castle with waterfalls cascading into the clouds](brand/previews/project.png)](https://vampiric.cloud/)

The public marketing site for Vampiric Cloud. [Vampiric Web](https://vampiric.dev/docs/) generates the site at build time from Blood templates. The hosting walkthrough and Hemocortex demo use HTML and CSS. All sample edits stay in the browser. The build needs no database, account, server application or deployment credentials.

## Products in the preview

Vampiric Cloud is in development. Developers can choose any of five proposed services or combine them. Cloud would own and manage the DigitalOcean resources and bill customers directly. Customers would need only a Cloud account. This public marketing site stays on Cloudflare.

| Service | What it does | Proposed monthly price in USD |
| --- | --- | --- |
| Static site hosting | Publish build output without a resident app process. | $5 per site |
| Server hosting | Run each Vampiric Web or Blood Web app on its own Basic VM with shared CPU. | $9 Starter (1 GiB, 1 vCPU), $19 Production (2 GiB, 1 vCPU) or $29 Performance (2 GiB, 2 vCPUs) per app |
| Embedded DB | Only authorized editors write in Hemocortex Studio. Apps read published snapshots. | $9 per project |
| Server backend | Connect clients to Hemocortex with user sign-in, policy-controlled reads and writes, and a REST API. | $25 per project |
| Vampiric Storage | Store and serve web assets for any stack, including apps hosted elsewhere. | $5 standalone for 25 GiB of assets and 100 GiB of monthly outbound transfer |

Hosting plans share Git builds, custom domains, HTTPS, release history and rollback. Both database options include Studio, schema tools, access controls, exports and backups. Cloud would handle automatic security updates for managed servers. Vampiric Storage would also be an optional add-on for Cloud projects. Keep web assets separate from internal release files and backup copies. Launch timing, add-on pricing and overage rates remain under review.

## Public pricing model

The [pricing preview](app/pages/pricing.blood) subtracts estimated infrastructure cost from the customer price in whole cents. It divides this gross markup by the infrastructure cost and rounds the percentage to one decimal place. A shortfall displays as a negative amount and percentage. A zero cost has no defined percentage. No plan is on sale. The example uses monthly DigitalOcean list prices in USD for [Toronto (TOR1)](https://docs.digitalocean.com/platform/regional-availability/). We would ask for consent before placing recovery copies in another region.

Assume ten paid services share one 2 GiB [Basic Droplet](https://www.digitalocean.com/pricing/droplets) for management and routing ($12) and one private [Spaces Standard subscription](https://docs.digitalocean.com/products/spaces/details/pricing/) ($5 for 250 GiB and 1,024 GiB of outbound transfer). That gives a $1.70 share per service, or $3.40 with only five services. Add the plan’s VM cost and [Standard volumes](https://docs.digitalocean.com/products/volumes/details/pricing/) at $0.10 per GiB-month where applicable.

| Plan | You pay | DigitalOcean | Stripe | Cloud keeps | Markup before Stripe |
| --- | ---: | ---: | ---: | ---: | ---: |
| Static site hosting | $5.00 | $1.70 | $0.44 | $2.86 | $3.30 (194.1%) |
| Starter · $6 VM | $9.00 | $7.70 | $0.59 | $0.71 | $1.30 (16.9%) |
| Production · $12 VM | $19.00 | $13.70 | $1.00 | $4.30 | $5.30 (38.7%) |
| Performance · $18 VM | $29.00 | $19.70 | $1.41 | $7.89 | $9.30 (47.2%) |
| Embedded DB · 5 GiB volume | $9.00 | $2.20 | $0.59 | $6.21 | $6.80 (309.1%) |
| Server backend · $12 VM and 20 GiB volume | $25.00 | $15.70 | $1.26 | $8.04 | $9.30 (59.2%) |
| Vampiric Storage | $5.00 | $1.70 | $0.44 | $2.86 | $3.30 (194.1%) |

“Cloud keeps” is the customer price less DigitalOcean and Stripe. It still has to cover build workers, extra transfer, backup growth, registry costs, support and taxes. At five paid services, Starter costs $9.40 in infrastructure and $0.59 in Stripe fees, leaving a $0.99 shortfall. Lower utilization does not automatically change the price.

**Stripe example, 1 January 2027.** Assume one standalone monthly subscription, domestic card payment and settlement in Canadian dollars. Show estimated fees in USD at an illustrative US$1 = CA$1.36. Convert the fixed CA$0.30 to US$0.22 and round each fee separately to the nearest US cent, with half cents rounding up. For Starter, [card processing](https://stripe.com/en-ca/payments/pricing) at 2.9% plus the fixed fee costs $0.48, [Billing](https://stripe.com/en-ca/billing/subscriptions/pricing) at 0.7% costs $0.06 and [Stripe Tax Basic](https://stripe.com/en-ca/tax/pricing) through Billing at 0.5% costs $0.05 where registered to collect tax.

The $0.59 is an estimate of our fees. Sales tax collected for the tax authority is separate. This illustration uses the service price before sales tax. Location, tax on the invoice, actual exchange rates, international cards, currency conversion and negotiated fees may change the result. For services on one invoice, calculate fees once on the combined amount. Reconcile against actual settlements before launch.

When changing a comparison, verify direct provider links, billing units and included usage. Update the review date after checking the sources. All chart bars share a $0–50 monthly scale. Label metered plans separately and omit their bars.

You can already try **Hemocortex Studio**, the open-source database GUI. In a Vampiric project, run `vamp db studio` for local tables or `vamp db studio --backend` for a separate database with a data API. Neither browser demo connects to your database.

## Build locally

Use [Blood 0.0.30](https://github.com/anomalyco/blood/tree/v0.0.30) and [Vamp CLI 0.0.19](https://github.com/VampiricHQ/cli/releases/tag/v0.0.19) with the vendored Vampiric Web 0.0.19 modules. Follow the [installation guide](https://vampiric.dev/cli/#install), then run these commands from the repository root.

Vamp CLI 0.0.19 still starts Blood with `BLOOD_TOOLCHAIN=0.0.24`. Put [`tools/blood`](tools/blood) first on `PATH` so that request uses the pinned 0.0.30 compiler.

```sh
export PATH="$PWD/tools:$PATH"
blood check --frozen
blood lint
blood test
blood test --engine native
vamp build --release
vamp preview --port 4180
```

Open [the preview](http://127.0.0.1:4180/). Rebuild after changes. Only the contents of `dist/` belong on a static host. The export includes one page, a root favicon and 27 files under `assets/`. Serve MP4 as `video/mp4` and WebP as `image/webp`.

## Cloud artwork

The [service marks](brand/services.md) pair each service with its own silhouette and four-second animation. The site's pause control and reduced-motion setting switch all five to stills. Keep Hemocortex's castle for the database demo.

The Cutout mark pairs a lilac cloud with a transparent bat, cyan North Star and pink drop. Use the [mark](brand/logo/mark.svg), [app icon](brand/logo/avatar.svg) or [wordmark](brand/logo/wordmark-on-dark.svg) on dark backgrounds. The [animated mark](brand/logo/nightfall-motion.svg), [animated icon](brand/logo/avatar-animated.svg) and [animated wordmark](brand/logo/wordmark-on-dark-animated.svg) respect reduced motion. The site's pause control switches both wordmarks and the wallpaper to stills.

The browser tab uses the same [transparent mark](brand/logo/mark.svg) as the header. The exporter keeps the old SVG URL working. To refresh the Apple touch icon and the 48, 32 and 16 px icons served at `/favicon.ico`, run these commands with librsvg and ImageMagick.

```sh
rsvg-convert -w 180 -h 180 brand/logo/mark.svg -o brand/logo/icon-180.png
rsvg-convert -w 256 -h 256 brand/logo/mark.svg | magick png:- -define icon:auto-resize=48,32,16 brand/logo/favicon.ico
```

## Editing

- [Routes](config/routes.blood) and [the static entry point](config/static.blood) select the public page. [The exporter](main.blood) writes an explicit list of assets and combines [brand tokens](brand/tokens.css) with [the stylesheet](app/assets/home.css).
- [The typed template](app/pages/landing_page.blood) contains the page and both demos. [The home page](app/pages/home.blood) inserts the local icons and their notices. Try the hosting rollback, open a trail in the database demo, compare Web and Mobile, then reset the sample data.
- Follow Pricing in the main navigation. Tab to the selected plan, use arrow keys to visit all five comparisons, and check the cost breakdown, features and source links at phone and desktop widths. Expand each Stripe total by keyboard. Verify the seven cost and markup calculations and three example totals when a price changes. The radio controls and charts work without JavaScript.
- [Skyfall](public/scene/) includes 12-second desktop and portrait loops and matching stills. The [Omarchy theme](https://github.com/VampiricHQ/omarchy/tree/main/backgrounds) has the 4K originals. Check the pause button, reduced motion and keyboard navigation at both sizes. Preserve the Voxel North credit.
- Review changes to the framework source with `vamp web update --dry-run`. Keep [the module digests](vamp-web.lock.json), [Web license](framework/vamp_web/LICENSE), [Vampiric license](brand/LICENSE-vampiric.txt) and [icon notices](brand/icons/NOTICES.txt) with their sources.

## Cloudflare publishing

[Deploy website](.github/workflows/deploy.yml) runs on pushes to `main` and manual runs on that branch in this repository. It checks the pinned tools, runs the tests, builds with Vampiric Web and compares the staged assets with `dist/`. Only those static files are published. The existing Worker serves [vampiric.cloud](https://vampiric.cloud/) and [www.vampiric.cloud](https://www.vampiric.cloud/). This workflow leaves domain bindings and DNS alone.

A maintainer can enable publishing by adding both `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN` as [repository Actions secrets](https://github.com/VampiricHQ/vampiric.cloud/settings/secrets/actions). Scope a dedicated token to publishing Worker versions and deployments in the intended account. Leave both values out of source, pull requests and logs. If either is missing, the workflow checks the build and skips publishing.

Before enabling publishing, confirm both hostnames, the current production version and the account's usage budget. Traffic and builds may incur charges under the applicable plans. Adding secrets alone does not start a run. The next push to `main` or manual run sends all traffic to the new version and checks both homepages. If a check fails after publication, disable the workflow, restore the previous version in the Cloudflare Workers dashboard and verify both URLs. To retire publishing, disable the workflow, revoke the dedicated token and remove both secrets.
