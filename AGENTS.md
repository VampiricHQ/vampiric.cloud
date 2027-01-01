# Working on vampiric.cloud

- This is a standalone Vampiric Web static site. Use Blood 0.0.30 and vamp 0.0.19. Put `tools/blood` first on `PATH` so Vamp's Blood 0.0.24 request uses the 0.0.30 compiler. Follow the [framework conventions](https://github.com/VampiricHQ/web/blob/main/roadmap/CONVENTIONS.md). Use `bfd`, `bgrep`, `bbat` and `blood show` for Blood lookups. Skip JetBrains for this Blood workspace.
- Keep all build inputs in this repository. Use fictional demo content. Keep customer data, platform internals, provider credentials and account identifiers out of the source and the export.
- Run `blood check --frozen`, `blood lint`, `blood test` and `vamp build --release`. Use `vamp preview` for local checks. Building and previewing do not publish the site.
