# Muft Khazana

A public directory of 22 free alternatives across 10 categories.

Live: https://shkshair-create.github.io/muft-khazana/

## Interface

- English is the default on every fresh page load. English, Roman Urdu, Urdu and Hindi are available in the small language selector; Urdu uses RTL layout.
- Sticky, large search field; horizontally scrollable, 46px-minimum category chips; Best Picks only checkbox and minimum-star filter. All filters combine.
- Every entry has an editorial 1–5 star rating and a concise three-factor reason. Exactly one gold Best Pick appears per category. Picks and higher scores appear first.
- Near-black, red and gold. A single static HTML file with inline CSS/JavaScript; no runtime packages, remote fonts, analytics or added watermarks.

## Editorial rating policy

These are comparative recommendations, **not user reviews or measured phone benchmarks**. Consider free allowance first (daily refills beat one-time credits), account/signup friction, and usability in a phone browser. Browser tools with broad free usage and low friction can reach 5; daily-refill tools requiring accounts generally receive 4; tighter free allowances reduce the score. Desktop-only/self-hosted tools are capped at 2 for this phone-focused directory, and local GPU video/music tools receive 1. A category winner can still have a low rating: OBS is the relative recording pick, but is not a phone-browser recorder.

Target phones: Galaxy J7 Prime and Redmi 8. No physical-device compatibility claim. Browser access alone does not guarantee smooth operation on these older phones. Account/install judgments are editorial estimates and should be revisited as services change.

Existing free-limit notes were preserved from the directory, not newly re-verified in this UI update. Source limit notes remain in English when switching languages; navigation, descriptions and rating reasons are localized. Check official links for current allowances, signup requirements, licenses and watermark/export restrictions. The directory itself adds no watermark; this is not a promise that every listed service is watermark-free.

## Best Picks

| Category | Best Pick | Rating |
| --- | --- | --- |
| AI Image | Adobe Firefly | 4/5 |
| Voice / TTS | ElevenLabs | 3/5 |
| Music | Suno | 4/5 |
| Video Editing | Adobe Express | 4/5 |
| Captions | Adobe Express | 4/5 |
| PDF / Documents | PDF24 | 5/5 |
| Design / Graphics | Photopea | 5/5 |
| File Conversion | PDF24 Converter | 5/5 |
| AI Video | PixVerse | 4/5 |
| Screen Recording | OBS Studio | 2/5 |

PixVerse is the AI Video pick: existing notes list 30 daily credits after login (plus 60 signup credits), with daily credits expiring at the end of the UTC day. It is browser-based; account and older-phone performance are caveats.

## Browser QA checklist

1. Fresh load: html lang=en, dir=ltr, placeholder "Search free tools...", 22 articles, 10 badges and exactly one badge per category.
2. Best Picks only: 10 results. Combine with 4+ stars: 8 results.
3. Search PixVerse: one entry. Search a nonexistent term: localized empty state. Search premium aliases such as Sora or Photoshop.
4. Each category chip: only that category; clear/reset and combine with rating/search.
5. Switch all four languages: labels, descriptions and rating reasons change; Urdu dir=rtl; return to English.
6. At 360px and 320px viewport widths, no page-level horizontal overflow; chips scroll inside their own row; controls remain tappable and keyboard focus is visible.
7. Scroll: discovery panel remains sticky. Verify only inline script/style and no external runtime dependencies.
8. After Pages succeeds for the commit SHA, open the live URL with a cache-busting query and repeat DOM/JS checks, not screenshot-only checks.

Future browser utilities listed on the site are plans, not implemented tools.
