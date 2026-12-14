# SaZaLabs website design

Implemented locally, 14 December 2026. Publication is a separate push to GitHub
Pages; no hosting, DNS or mail configuration changed.

## Direction

The four supplied AVIF references suggest a cobalt frame, warm paper, editorial
serif titles, small monospace labels, an illustrated founder and a modular grid.
The implementation uses these visual ideas with SaZaLabs' existing content and
product screenshots. Reference template images and their sample brand/project
content are not website assets. There are no invented clients, testimonials,
statistics or availability claims.

Home: introduction / founder / product hero; studio facts; numbered sections;
expandable services; engineering practice and track record; IntelliBrief; product
principles; toolkit; founder and timeline; contact. English and German retain all
previous paragraphs. The old second services anchor is now `toolkit` / `werkzeuge`.
The company/product relationship stays explicit: IntelliBrief is a SaZaLabs
product. Product pages retain all screenshots and original reporting links.

The shared stylesheet also updates legal-page presentation, without changing
legal-notice or privacy-policy body text. The site still loads no third-party
resources, scripts, fonts or embedded services and stores no cookies.

## Local assets

| File | Use | Origin |
|---|---|---|
| `img/sazalabs-sailboat.png` | Header logo, 512 px | Supplied legacy sailboat icon, resized only |
| `favicon.png` | Browser icon, 64 px | Same supplied icon |
| `favicon.svg` | Compatibility at the previous icon URL | Embeds the same 64 px sailboat |
| `img/sazalabs-apple-touch.png` | Apple touch icon, 180 px | Same supplied icon |
| `img/saeid-illustrated.webp` | Founder hero and About, 640 px | Built-in imagegen, based on the supplied photo and template 1's illustration style |
| `img/intellibrief-snowflake-dbt.jpg` | Existing data-engineering example | Existing website asset |
| `intellibrief/img/*.jpg` | Existing product screenshots | Existing website assets |

The portrait uses the supplied person's likeness, not the reference template's
person. It is an illustration, as its alternative text states. Only the derived
illustration is published, not the original photograph. The built-in generator
was used, without an API-key workflow. The selected generated original remains
in the operator's generated-images folder; the site contains its optimized WebP.

## Accessibility and maintenance

Native details/summary disclosures need no JavaScript. Keep the summary labels
and open state meaningful, the skip link and visible focus rings intact, and all
images' alternative text appropriate to their use. Decorative logos have empty
alt text beside the visible company name. Use system fonts only. Color mode is
selected by `prefers-color-scheme`, with a fixed cobalt treatment for the founder
and product panels; motion reductions use `prefers-reduced-motion`.

Chrome checks covered all six routes at desktop, phone, tablet, dark and enlarged
text settings: no horizontal overflow, broken images, duplicate IDs, runtime
errors or third-party requests. Native service disclosure was exercised with
keyboard Enter. Local file/fragment links and image alt attributes were checked;
legal body text was compared to the prior commit. Inspect Safari/Firefox and a
physical phone before declaring cross-browser visual acceptance.

## Portrait prompt

The first input was `Saeid-Casual.jpg` (identity/edit target); the second was a
PNG viewing copy of `template1.avif` (style reference). The final prompt was:

```text
Use case: style-transfer / identity-preserve.
Asset type: founder portrait illustration for SaZaLabs company website.
Input image 1 is the edit target and identity reference: Saeid-Casual.jpg. Input image 2 is a STYLE REFERENCE ONLY: template1.png, a cobalt-and-ivory editorial website with a blue illustrated male portrait. Do not copy that reference person's face, hair or beard.
Primary request: turn the man in input image 1 into an elegant hand-drawn editorial portrait in that blue illustration style, preserving his recognizable identity, age, glasses, hairstyle, facial structure, subtle stubble and calm friendly expression. Preserve the slight head tilt and three-quarter orientation from his photo. He has rectangular dark glasses and thick dark hair; do not invent a full beard.
Medium: refined ink drawing / screen-printed editorial illustration with confident linework, flat limited color planes and restrained fine crosshatching. Detailed enough to look like him, not a cartoon, not photorealistic and not a 3D avatar.
Palette: deep navy #071f45 outlines and shadows, rich cobalt #0752b6 and mid blue #258ab4 facial planes, warm ivory #f6f3eb background and small highlights. Monochrome blue skin is intentional, in the reference illustration's style.
Composition: square portrait image, centered head and upper chest, generous ivory space around hair, full hair and shoulders visible. Retain the navy polo, simplify its collar, omit all clothing logos and lettering. Remove the photographic scenery entirely; plain warm ivory backdrop. Portrait takes most of frame and looks good at 160px wide.
No text, no watermark, no frame, no other people.
```
