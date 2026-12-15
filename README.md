# Health Stories remedy catalog (open data)

1,529 remedies and integrative approaches, each with a plain-language summary, what people commonly try it for, cautions, an evidence tier (0 to 100 score) and 3,338 primary-source citations in total. This is the catalog behind [Health Stories](https://healthstories-59u.pages.dev/) by Vitruvian.

**Not medical advice.** Open-web reference compiled from public sources; entries are not individually reviewed by a clinician. Read the primary sources and talk to a qualified clinician. Emergencies: 911 or 988 (US), 112 (EU).

## Files

- `catalog.json`: the full catalog (one object per remedy, with `page_url` to its page on Health Stories).
- `catalog.csv`: one row per remedy: id, name, category, evidence tier and score, safety flag, commonly tried for, cautions, source count, page URL.

Every remedy also has a page and a Markdown copy: `https://healthstories-59u.pages.dev/remedies/<id>/` and `https://healthstories-59u.pages.dev/remedies/<id>.md`.

## Update 2026-12-14

954 new modalities added from a 72-hour open-web sweep (2026-12-11 to 2026-12-14), deduplicated against the previous 575-entry catalog and against the live site's 731-remedy catalog. New entries by category: Chinese / TCM & Kampo 108, Niche & Integrative 125, Somatic & Mind-Body 117, Rx / Off-Label & Motility 122, Supplements & Biofilm 117, German / Commission E 115, Farm / Whole Foods 125, Sound Therapy & Frequency 125. New-entry tiers: Strong 62, Moderate 297, Emerging 344, Caution / Low Evidence 251. Note: the live site catalog (731 remedies, updated 2026-12-12) contains 156 entries not yet in this repository; merging those in would bring the combined unique total to 1,685. Page URLs for the newest entries go live when the site data is redeployed with them.

## For AI agents

Free read-only MCP server (no key): `https://vitruvian-stories-mcp.ksystemnotifications.workers.dev/mcp` · [OpenAPI](https://vitruvian-stories-mcp.ksystemnotifications.workers.dev/openapi.json) · [source](https://github.com/bkrempp101/vitruvian-stories-mcp) · [llms.txt](https://healthstories-59u.pages.dev/llms.txt)

## License and attribution

The summaries, fields and structure are licensed [CC BY 4.0](LICENSE). Please credit "Health Stories by Vitruvian" with a link to https://healthstories-59u.pages.dev/ (or to the remedy's `page_url`). The linked sources belong to their publishers; only their titles and URLs are included here. Images are not included.

Catalog updated: 2026-12-14.
