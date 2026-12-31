# vampiric.cloud

[![Vampiric Cloud beneath a full moon](brand/previews/project.png)](https://vampiric.cloud/)

The public marketing site for Vampiric Cloud. [Vampiric Web](https://vampiric.dev/docs/) generates the site at build time from Blood templates. The hosting walkthrough and Hemocortex demo use HTML and CSS. All sample edits stay in the browser. The build needs no database, account, server application or deployment credentials.

## Build locally

Use [Blood 0.0.24](https://github.com/anomalyco/blood/tree/v0.0.24) and [vamp 0.0.4](https://github.com/VampiricHQ/cli). Run these commands from the repository root.

```sh
blood check --frozen
blood lint
blood test
blood test --engine native
vamp build --release
vamp preview --port 4180
```

Open [the preview](http://127.0.0.1:4180/). Rebuild after changes. Only the contents of `dist/` belong on a static host. The export consists of one page and ten assets. Serve MP4 as `video/mp4` and WebP as `image/webp`.

## Editing

- [Routes](config/routes.blood) and [the static entry point](config/static.blood) select the public page. [The exporter](main.blood) writes an explicit list of assets and combines [brand tokens](brand/tokens.css) with [the stylesheet](app/assets/home.css).
- [The typed template](app/views/landing_page.blood) contains the page and both demos. [The view](app/views/home.blood) inserts the local icons and their notices. Try the hosting rollback, change a post from draft to published, compare web and mobile, then reset the sample data.
- [Nightfall](public/scene/) includes desktop and portrait loops and matching stills. Check the pause button, reduced motion and keyboard navigation at both sizes. Preserve the Voxel North credit.
- Review changes to the vendored framework with `vamp web update --dry-run`. Keep [the module digests](vamp-web.lock.json), [Web license](vendor/vamp_web/LICENSE), [Vampiric license](brand/LICENSE-vampiric.txt) and [icon notices](brand/icons/NOTICES.txt) with their sources.
