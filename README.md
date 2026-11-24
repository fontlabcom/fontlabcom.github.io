---
this_file: README.md
---

# fontlabcom.github.io

Source for [code.fontlab.com](https://code.fontlab.com/), the index of FontLab's
public repositories, documentation and resources in the
[fontlabcom](https://github.com/fontlabcom) GitHub organization.

## Build

Run `./build.sh` with [uv](https://docs.astral.sh/uv/) installed. The script
runs a strict ProperDocs build using `src_docs/mkdocs.yml`. The build uses
fly-january 0.4.0 or later (remote theme assets) for the FontLab menu and footer. Edit the Markdown in
`src_docs/md/` and rebuild. GitHub Pages publishes the generated `docs/`
directory from the `main` branch.

## Domain

`src_docs/md/CNAME` holds `code.fontlab.com`, so every build keeps the custom
domain. DNS: in the Cloudflare `fontlab.com` zone, `code` is a CNAME to
`fontlabcom.github.io`, DNS only (not proxied), so GitHub can issue the HTTPS certificate.

As the organization site, it also serves project sites without their own domain,
such as `code.fontlab.com/getgo-fonts/`.
