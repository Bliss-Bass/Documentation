# Third-party / OSS license catalogs

Bass ships the same partition `NOTICE.xml.gz` files that power **Settings → About → Legal information → Third-party licenses**. Those files are the source of truth for what is on a given image.

## Published catalogs

Catalogs are generated as markdown (plus an HTML mirror) and published to a shared **oss-licenses** repository, one product folder per unfold profile:

```text
products/<slug>/<YYYYMMDD>/   # history (image build date)
products/<slug>/latest/       # stable link for docs
```

The `<slug>` comes from the active vendor profile (`vendor_config.cfg`):

- `vendor_oss_licenses_product=…` when set (for example `lineout`, `waydroid_nt`)
- otherwise `vendor_release` (`lineout`, `submix`, …)

Build date is taken from the image (`ro.build.date.utc`) when present, so history lines up with the ISO/build, not only the moment the doc script ran.

Until a public Bass oss-licenses remote is published, regenerate locally into `vendor/ax86-lite/reports/oss-licenses/` (gitignored) and copy that tree into your publish clone.

Historical pattern (Bliss OS): [BlissRoms-x86/oss-licenses](https://github.com/BlissRoms-x86/oss-licenses).

## Regenerating

From an AOSP workspace after `lunch` (and ideally a build that has installed `NOTICE.xml.gz`):

```bash
vendor/ax86-lite/tools/generate-oss-license-docs.sh
# or force notice modules only:
vendor/ax86-lite/tools/generate-oss-license-docs.sh --ensure-notices
# publish into an existing clone:
vendor/ax86-lite/tools/generate-oss-license-docs.sh --repo-root /path/to/bass-oss-licenses
```

The helper parses the same XML Settings uses, writes `README.md` / `licenses.md` / `NOTICE.html` / `sources.json`, and flags GPL/LGPL/AGPL/MPL/EPL-class texts under a **Restricted / share-alike** section.

See also the product [Licensing](licensing.md) overview.
