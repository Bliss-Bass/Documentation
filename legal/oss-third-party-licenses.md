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

Published catalogs live in **[Bliss-Bass/oss-licenses](https://github.com/Bliss-Bass/oss-licenses)** (stable link: [`products/lineout/latest`](https://github.com/Bliss-Bass/oss-licenses/blob/main/products/lineout/latest/README.md) once pushed). Historical pattern (Bliss OS): [BlissRoms-x86/oss-licenses](https://github.com/BlissRoms-x86/oss-licenses).

## Regenerating

From an AOSP workspace after `lunch` (and ideally a build that has installed `NOTICE.xml.gz`):

```bash
# Local only (gitignored reports/ tree):
vendor/ax86-lite/tools/generate-oss-license-docs.sh --no-ensure-notices

# Create/update Bliss-Bass/oss-licenses and push:
vendor/ax86-lite/tools/generate-oss-license-docs.sh --publish --ensure-notices

# Other GitHub org (same repo name oss-licenses):
vendor/ax86-lite/tools/generate-oss-license-docs.sh --publish --github-org MyOrg
```

The helper parses the same XML Settings uses, writes `README.md` / `licenses.md` / `NOTICE.html` / `sources.json`, and flags GPL/LGPL/AGPL/MPL/EPL-class texts under a **Restricted / share-alike** section.

See also the product [Licensing](licensing.md) overview.
