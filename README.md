<p align="center">
  <img src="assets/journal-logo-home-288.webp" alt="Journal Scout" width="112">
</p>

<div align="center">

# Journal Scout Site

[简体中文](./README.zh-CN.md) · **English**

**[Open Journal Scout](https://journal.scansci.com/)** to search journal metrics and conference rankings by name, abbreviation or ISSN. For filtering papers in your library, use the separate [Zotero plugin](https://github.com/Rimagination/journal-scout-zotero).

[Institutional catalogs](https://journal.scansci.com/catalogs.html) · [Install extensions](https://journal.scansci.com/extension-install.html) · [Updates](https://journal.scansci.com/updates.html)

</div>

## Quick start

Search for the ISSN printed on a paper. Open the result and check the full journal name, ISSN and year of the metrics. If you have only an abbreviation, compare full names to distinguish similarly named journals or conferences.

## Examples

| Goal | Action | Result |
| --- | --- | --- |
| Check a target journal | Look up the name or ISSN. | Review available metrics such as impact factor and JCR quartile. |
| Match an institutional ranking | Browse the [catalog library](https://journal.scansci.com/catalogs.html) by institution or category. | Download an available Excel catalog or preview a local spreadsheet. |
| See metrics while browsing | Choose a browser and channel on the [installation page](https://journal.scansci.com/extension-install.html). | View journal and conference labels on supported sites. |
| Filter a Zotero library | Install [Journal Scout for Zotero](https://github.com/Rimagination/journal-scout-zotero). | View metrics in the item list and sidebar, then filter archived values in Advanced Search. |

## Files and limits

The catalog page requires no login. Local spreadsheets use three columns for name, rank and type, with limits of 5,000 rows and 1 MB. Replace or remove the example rows, check the preview and download the standard Excel file. The browser processes your file locally. Online submissions, review and subscriptions are disabled. The public page makes no catalog API requests. University emblems reuse published ScanSci Logos WebP files. See [catalog operation and rollout](docs/catalogs.md).

Browser extensions and the Zotero plugin have separate release schedules. Edge and Chrome users can install from [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/journal-scout-%E6%9C%9F%E5%88%8A%E5%88%86%E5%8C%BA%E4%B8%8E%E5%BD%B1%E5%93%8D%E5%9B%A0%E5%AD%90/jehpajedcihlfkcichdodghfigadcmbk) or the [Chrome Web Store](https://chromewebstore.google.com/detail/journal-scout-%E6%9C%9F%E5%88%8A%E5%88%86%E5%8C%BA%E4%B8%8E%E5%BD%B1%E5%93%8D%E5%9B%A0%E5%AD%90/mnoflinhlbochdphhmjogjfnokncpoec), or choose a manual package. Stores distribute updates after review. Disable the old installation when switching channels to prevent duplicate badges. Settings do not automatically transfer between extension IDs.

This revision's installation page lists v0.1.14 for manual Chromium downloads and the Safari Mac test package, v0.1.11 for the signed Firefox package and v0.1.3.1 for Zotero. The temporary Safari package targets macOS Safari 18.4 or later and awaits testing on a physical device. Check each channel on the installation page before downloading.

## Site and data maintenance

This repository publishes static pages, installation packages and public aggregates. The full journal database, private sources and related build pipeline stay in the private `Rimagination/journal-scout` repository and the ScanSci D1-backed service. Keep row-level data such as `data/journals.json`, `data/search_index.json`, `data/related_index.json`, `data/journal_chunks/` and the full maintenance catalog `data/official_apc_prices.json` out of this repository.

The service supplies search, detail and metrics data through these endpoints.

- `GET https://www.scansci.com/api/journals/search`
- `GET https://www.scansci.com/api/journals/detail?id=...`
- `GET https://www.scansci.com/api/journals/metrics?issn=...`

The public article processing charge (APC) index includes `data/official_apc_issns.json`, `data/official_apc_lookup_index.json` and `data/official_apc_records/`. The [scheduled workflow](.github/workflows/update-apc.yml) refreshes data from publisher price lists each Monday. Commits to the runtime assets trigger GitHub Pages deployment.

## Plugin release guide

### Browser extensions

1. Update the published files in `downloads/` together with their links, displayed versions and `journal-scout-manual-version` in the [install page](extension-install.html). The extension uses this metadata to check manual releases. Keep earlier release entries. Record browser and Zotero changes separately. Add only dated, released milestones to [updates.html](updates.html).
2. Check each public store listing before updating `data-channel-version` and the visible version together. Exclude pending reviews. The script compares numeric components and marks only the newer channel with NEW. Matching or unknown versions have no badge.
3. The installation page loads [site coverage](data/extension-site-coverage.json) on demand. Check Chinese and English sites, list adapters and metadata recognition against the published package's manifest and implementation. Update the coverage version and cache key together. Omit unreleased sites.
4. Run the following checks.

```bash
node --test tests/extension-version.test.mjs
node --test tests/browser-install-options.test.mjs
```

### Zotero plugin and data updates

The [Zotero entry page](zotero.html) redirects to a dedicated installation section. Publish only the standard build without private ranking lists. Update the XPI, download links, compatibility notes and displayed version together. The 256 px desktop application icon in `assets/zotero-icon.png` identifies Zotero.

The [update signal](data/zotero-data-release.json) contains a data revision, published plugin version and optional exact tag mappings. It carries no full journal dataset or executable code. Clients check at randomized intervals of roughly 24–36 hours. The current item updates first and other items refresh when displayed, without a full-library scan.

Once the search API serves the new data, choose one command below. The second adds an exact mapping for a value in the API's `tags` array. The third removes that mapping. Replace the examples with actual values, review the generated JSON and publish it through the site release process.

```bash
python scripts/zotero_release.py --data
python scripts/zotero_release.py --data --tag-match "Example raw tag" --tag-label "Example label" --tag-kind hq
python scripts/zotero_release.py --data --remove-tag "Example raw tag"
```

The helper schedules activation 65 minutes later to allow the one-hour API cache to expire. Clients add up to 30 minutes of random delay. New API fields require application support and changes to bundled business-ranking lists require a plugin release.

For a plugin release, publish the XPI and update the installation page first. Then use `python scripts/zotero_release.py --plugin-version 0.1.3.1` with the actual published version and publish the signal. This prompts clients to download the update without installing it automatically.

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fjournal-scout-site&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fjournal-scout-site&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fjournal-scout-site&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/journal-scout-site">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2Fjournal-scout-site&type=date&legend=top-left)
