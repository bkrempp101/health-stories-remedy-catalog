# Health Stories remedy catalog (open data)

2,237 remedies, integrative approaches and pressure points, each with a plain-language summary, what people commonly try it for, cautions, an evidence tier (0 to 100 score) and 5,140 primary-source citations in total. This is the catalog behind [Health Stories](https://healthstories-59u.pages.dev/) by Vitruvian.

**Not medical advice.** Open-web reference compiled from public sources; entries are not individually reviewed by a clinician. Traditional uses are descriptive, not proven effects. Read the primary sources and talk to a qualified clinician. Emergencies: 911 or 988 (US), 112 (EU).

## Files

- `catalog.json`: the full catalog (one object per remedy, with `page_url` to its page on Health Stories; pressure-point records carry extra card fields nested in `card:{}`).
- `catalog.csv`: one row per remedy: id, name, category, evidence tier and score, safety flag, commonly tried for, cautions, source count, page URL.
- `docs/pressure-points-2026-12-15/`: the Pressure Points Atlas — worldwide point systems, card design, video-card ideas, and the unified point records (`pressure-points.jsonl`).

Every remedy also has a page and a Markdown copy: `https://healthstories-59u.pages.dev/remedies/<id>/` and `https://healthstories-59u.pages.dev/remedies/<id>.md`. Page URLs for the newest entries go live when the site data is redeployed with them; the live site deploy is still pending.

## Featured first

Qigong and CBT for Chronic Pain are featured first (`featured_ids` in catalog.json, `featured_rank` 1-2), per Ben 2026-12-17, ahead of score-sorted listings.

## Categories

- Pressure Points & Body Maps: 708
- Niche & Integrative: 213
- Chinese / TCM & Kampo: 212
- Somatic & Mind-Body: 201
- Rx / Off-Label & Motility: 197
- Supplements & Biofilm: 192
- German / Commission E: 172
- Farm / Whole Foods: 172
- Sound Therapy & Frequency: 170

## Update 2026-12-17 (interim)

708 pressure-point records added under the new **Pressure Points & Body Maps** category (approved 2026-12-15), taking the catalog from 1,529 to 2,237. All 361 classical channel points and all 48 WHO extra points are now covered, plus auricular, scalp, Korean hand, Japanese shiatsu/tsubo, Ayurvedic marma, Thai sen (all 10 lines), reflexology zones, myofascial trigger points and Chapman points. Point records give descriptive location only — no needling instructions; needling is practitioner-only. Point-level evidence is usually weak, so most point records honestly land in Emerging or Caution / Low Evidence; traditional maps are labelled traditional vs proven. Collection continues every 15 minutes; final compile 2026-12-23.

## Update 2026-12-14

954 new modalities added from a 72-hour open-web sweep (2026-12-11 to 2026-12-14), deduplicated against the previous 575-entry catalog and against the live site's 731-remedy catalog. Note: the live site catalog (731 remedies, updated 2026-12-12) contains 156 entries not yet in this repository; merging those in would bring the combined unique total higher still. Page URLs for the newest entries go live when the site data is redeployed with them.

## For AI agents

Free read-only MCP server (no key): `https://vitruvian-stories-mcp.ksystemnotifications.workers.dev/mcp` · [OpenAPI](https://vitruvian-stories-mcp.ksystemnotifications.workers.dev/openapi.json) · [source](https://github.com/bkrempp101/vitruvian-stories-mcp) · [llms.txt](https://healthstories-59u.pages.dev/llms.txt)

## License and attribution

The summaries, fields and structure are licensed [CC BY 4.0](LICENSE). Please credit "Health Stories by Vitruvian" with a link to https://healthstories-59u.pages.dev/ (or to the remedy's `page_url`). The linked sources belong to their publishers; only their titles and URLs are included here. Images are not included.

Catalog updated: 2026-12-17.
