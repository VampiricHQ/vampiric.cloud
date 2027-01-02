<img src="brand/logo/nightfall-motion.svg" width="64" height="64" alt="">

# vampiric.cloud

[![Vampiric Cloud beside a floating castle with waterfalls cascading into the clouds](brand/previews/project.png)](https://vampiric.cloud/)

The public marketing site for Vampiric Cloud. [Vampiric Web](https://vampiric.dev/docs/) generates the site at build time from Blood templates. The hosting walkthrough and Hemocortex demo use HTML and CSS. All sample edits stay in the browser. The build needs no database, account, server application or deployment credentials.

## Products in the preview

Vampiric Cloud is in development. Developers can choose any of five proposed services or combine them. Cloud would own and manage the DigitalOcean resources and bill customers directly. Customers would need only a Cloud account. This public marketing site stays on Cloudflare.

| Service | What it does | Proposed monthly price in USD |
| --- | --- | --- |
| Static site hosting | Publish build output without a resident app process. | $7 per site |
| Server hosting | Run each Vampiric Web or Blood Web app on its own Basic VM with shared CPU. | $15 Starter (1 GiB, 1 vCPU), $25 Production (2 GiB, 1 vCPU) or $39 Performance (2 GiB, 2 vCPUs) per app |
| Embedded DB | Only authorized editors write in Hemocortex Studio. Apps read published snapshots. | $12 per project |
| Server backend | Connect clients to Hemocortex with user sign-in, policy-controlled reads and writes, and a REST API. | $35 per project |
| Vampiric Storage | Store and serve web assets for any stack, including apps hosted elsewhere. | $7 standalone for 25 GiB of assets and 100 GiB of monthly outbound transfer |

Hosting plans share Git builds, custom domains, HTTPS, release history and rollback. Both database options include Studio, schema tools, access controls, exports and backups. Cloud would handle automatic security updates for managed servers. Vampiric Storage would also be an optional add-on for Cloud projects. Keep web assets separate from internal release files and backup copies. Launch timing, add-on pricing and overage rates remain under review.

## Public pricing model

[Radically Transparent Pricing](https://vampiric.cloud/#pricing) presents proposed USD prices, estimated DigitalOcean and Stripe costs and the share for platform operations. The illustration assumes ten services share a $12 Toronto router and a $5 private Spaces subscription. Each standalone subscription uses domestic Canadian card fees, Billing and Tax Basic where applicable. The remaining revenue funds engineering, security, backups, support and other expenses before calculating net profit. Actual costs vary with utilization, region, exchange rates and account terms.

[Public catalog](app/pages/catalog.blood) supplies the amounts and fee calculation in whole cents. Tests reconcile each plan, allocation bar and total. Update the same catalog in the private cost model when proposals change. Verify all comparison prices against the linked provider terms and keep the review date accurate. Performance data and reproducible workloads have their own [method and source](benchmarks/README.md).

You can already try **Hemocortex Studio**, the open-source database GUI. In a Vampiric project, run `vamp db studio` for local tables or `vamp db studio --backend` for a separate database with a data API. Neither browser demo connects to your database.

## Roadmap

- [x] Publish the five-service preview, transparent proposed prices and reproducible local performance data. Group thousands in performance tables and preserve the raw observations.
- [ ] Validate cloud workload results on equivalent DigitalOcean configurations, then publish the environment, latency, error rates and variation alongside any new performance figures. See the [benchmark plan](benchmarks/README.md).
- [ ] Validate service prices and allowances against observed operating costs before launch. Review Storage integrations and bundle proposals as the corresponding services are qualified.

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
- Follow Pricing in the main navigation. Tab to the selected plan, use arrow keys to visit all five comparisons, and check the cost breakdown, features and source links at phone and desktop widths. Expand the assumptions and comparison details by keyboard. Verify the seven monthly allocations and three example totals when a price changes. The radio controls and charts work without JavaScript.
- [Skyfall](public/scene/) includes 12-second desktop and portrait loops and matching stills. The [Omarchy theme](https://github.com/VampiricHQ/omarchy/tree/main/backgrounds) has the 4K originals. Check the pause button, reduced motion and keyboard navigation at both sizes. Preserve the Voxel North credit.
- Review changes to the framework source with `vamp web update --dry-run`. Keep [the module digests](vamp-web.lock.json), [Web license](framework/vamp_web/LICENSE), [Vampiric license](brand/LICENSE-vampiric.txt) and [icon notices](brand/icons/NOTICES.txt) with their sources.

## Cloudflare publishing

[Deploy website](.github/workflows/deploy.yml) runs on pushes to `main` and manual runs on that branch in this repository. It checks the pinned tools, runs the tests, builds with Vampiric Web and compares the staged assets with `dist/`. Only those static files are published. The existing Worker serves [vampiric.cloud](https://vampiric.cloud/) and [www.vampiric.cloud](https://www.vampiric.cloud/). This workflow leaves domain bindings and DNS alone.

A maintainer can enable publishing by adding both `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN` as [repository Actions secrets](https://github.com/VampiricHQ/vampiric.cloud/settings/secrets/actions). Scope a dedicated token to publishing Worker versions and deployments in the intended account. Leave both values out of source, pull requests and logs. If either is missing, the workflow checks the build and skips publishing.

Before enabling publishing, confirm both hostnames, the current production version and the account's usage budget. Traffic and builds may incur charges under the applicable plans. Adding secrets alone does not start a run. The next push to `main` or manual run sends all traffic to the new version and checks both homepages. If a check fails after publication, disable the workflow, restore the previous version in the Cloudflare Workers dashboard and verify both URLs. To retire publishing, disable the workflow, revoke the dedicated token and remove both secrets.
