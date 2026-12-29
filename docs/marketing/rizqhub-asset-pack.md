# RizqHub Marketing Asset Pack

## Status

Claude Code was used to generate the creative prompt direction from `docs/marketing/rizqhub-brand-kit.md`.

The local environment does not currently have `HIGGSFIELD_API_KEY` set, and `.env` does not contain a Higgsfield key. Because of that, these first assets were generated with the currently configured Hermes image backend using the same Higgsfield-ready prompts, then saved into the repo.

If a Higgsfield key is added later, use the prompts in `docs/marketing/rizqhub-image-prompts.json` to regenerate through Higgsfield directly.

## Generated assets

| Usage | File | Dimensions | Alt text |
|---|---|---:|---|
| Homepage hero | `/public/marketing/rizqhub/rizqhub-homepage-hero-landscape.png` | 1376 x 768 | Warm-lit artisan workspace with hands carefully arranging handwoven textiles in jewel tones. Soft natural light spills across cream and terracotta surfaces. Indian craft goods visible in soft focus. |
| Seller onboarding | `/public/marketing/rizqhub/rizqhub-seller-workshop-portrait.png` | 768 x 1376 | Indian textile artisan at work in a sun-lit traditional workshop. Partially finished woven fabric on loom, shelves of colored thread spools behind, warm natural light highlighting the craft. |
| Trust and landed-cost transparency | `/public/marketing/rizqhub/rizqhub-trust-transparency-square.png` | 1024 x 1024 | Minimalist flat-lay of transparent glass box containing layered Indian goods with layered semi-transparent price/cost cards beside it. Warm gold and cream tones with midnight indigo accents. Clean, clear arrangement suggesting transparency. |
| Product provenance collage | `/public/marketing/rizqhub/rizqhub-products-provenance-landscape.png` | 1376 x 768 | Curated flat-lay arrangement of diverse Indian craft goods: embroidered textile, ceramic vessel, brass jewelry, woven basket, wooden spoon. Warm cream background with shadows suggesting depth and story. Shot style: editorial, story-focused. |

## Visual QA notes

- No visible brand logos.
- No readable text was intentionally included.
- The seller/workshop asset uses an unidentifiable artisan profile and hands, which is safer than inventing a specific person/testimonial.
- The trust/transparency asset includes abstract document/card shapes with pseudo-lines and small icons; they are not positioned as real UI or real metrics.
- All assets follow the RizqHub palette direction: midnight indigo, warm gold, terracotta, cream, and emerald accents.

## Recommended usage

- Use the homepage hero landscape image above the fold with text over a left or right gradient overlay.
- Use the seller workshop portrait image on the seller application/onboarding page.
- Use the trust/transparency square image near landed-cost, escrow, or buyer-protection messaging.
- Use the product provenance collage as a section divider or category/story-rich discovery banner.
