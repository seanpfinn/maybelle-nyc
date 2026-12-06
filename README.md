# Maybelle Atelier: homepage redesign proposal

A single-file homepage concept for [maybellenyc.com](https://maybellenyc.com) (Maybelle Atelier, vintage bridal, Maplewood NJ), built from the studio's own copy, prices, photography and logo.

**Live preview:** https://maybelle-nyc.vercel.app

## Concept: "The Second Act"
Every gown in Maybelle's archive has lived a life before the bride who wears it. The hero is that archive itself: a full-bleed photo of a real Maybelle bride, with the decades (1930s, 1950s, 1960s, 1980s, 1990s) as a timeline across the bottom. A dusty-blue progress fill washes across each year block before the next bride's photo crossfades in; tapping a year jumps to it, and a pause button stops the slideshow.

### Brand read & positioning
- Voice: romantic, warm, exact. "Bridge the gap between vintage charm and modern fit," "the second act," "unmistakably you."
- Proud of: one-of-a-kind archive (1920s to the early aughts, no reproductions), heirloom reimagining, Parsons / Vera Wang / Arnold Scaasi / Jenny Packham pedigree, sustainability, NYT / NY Post / The Knot press.
- **Positioning:** the quiet, exact alternative to the bridal rush. Lead with the archive and say the prices and the path out loud, where peers hide both.
- Brand tier: **Keep** (logo 3, distinctiveness 3, color 2, type 3, imagery 3, consistency 2). The swash-"b" wordmark, mauve / cocoa palette and photography carry over. The Adobe fonts (Orpheus Pro, Garamond) are swapped for Google's Newsreader (display, true italic) + Hanken Grotesk (body).

### Composition
Full-bleed media hero with type set low-left and a five-column decade timeline docked to the bottom edge (revised 2026-12-06 from an index-as-hero version at Sean's direction). Page structure is a long single scroll in chapters, following the bride: archive → press → five paths (with prices) → heirloom then-and-now → letter from Christine → love notes → sustainability → visit + FAQ. Chosen over a magazine cover and a sticky before/after story because it puts the real gowns and their dates first, which no peer does. On phones the photo fills the screen, the timeline shows years only, and a tab bar (monogram · Paths · Heirloom · Call · Book) rises in after load.

## Audit summary (live site)
1. **Prices and paths are buried.** Five services with clear, public prices ($699 to $5,000+) live in the FAQ; the homepage shows only a generic "Custom / Curated" pair.
2. **Four different HoneyBook booking links** (CustomConsultation, a /schedule/ link, the curated link, the heirloom link) are scattered across pages with different labels; nothing helps a bride pick the right one.
3. **Keyword-string H1** ("Vintage Wedding Dresses NYC & NJ Maybelle Vintage Bridal Atelier") instead of a line in the brand's voice.
4. **Broken newsletter block** prints "This newsletter signup form needs a storage option…" on every page; sign-ups go nowhere.
5. **Press logos render at 0px height** on the homepage (NYT, NY Post, The Wed, NJ Bride links are empty).
6. **Booking page titled "Appointments 1"** with no meta description; inner pages share the logo JPEG as og:image; homepage twitter card is `summary` with an `http://` image.
7. **Conflicting facts:** try-on sizes "0 to 12" (booking FAQ) vs "0 to 14" (FAQ); contact email `hello@` (booking FAQ, with the mailto link split across five fragments) vs `christine@` (footer).
8. Review typos ("reveiw"), alt text duplicated / filenames as alt ("SSP_3445.jpg", "Websize Daisy-24 (1).jpeg"), "James Cohen" as an image's alt text.
9. Gallery filenames include client first names (e.g. "Maybelle Birde Jessica.png", "RACHEL-JURGEN-FINALS"): worth renaming.
10. Testimonial carousel with no pause control; nav has two rows at desktop widths.

## What's in the redesign
- Full-bleed decade slideshow hero: timeline tablist (arrow / Home / End keys), 6.5-second blue progress fill per year, pause/play button (WCAG 2.2.2), pauses while focus is in the timeline, no autoplay under reduced motion.
- Press strip with the real logos from their site (NYT, NY Post, The Knot, New Jersey Bride, The Wed), grayscale until hover.
- Love notes with the bride's own photo beside each review (arched frame).
- Their dusty blue (#A5C2C6) is back: timeline fill, the sustainability section background, path numbering and accents.
- "Five ways in": situation-first tabs ("I have my mother's dress", "I want to try on true vintage", …) that show the real price, timing, steps and the *right* HoneyBook link for each path.
- Heirloom "then and now": her mother's 1980s wedding photo laid like a print over the bride in the redesigned dress, beside the four-stage process and the $299 design step. (A drag slider was tried and dropped: the two photos aren't framed alike, so a wipe hid both brides.)
- Christine's letter with credentials; accessible love-notes carousel (pause, prev/next, aria-live only when paused).
- Six sustainability commitments, partners, visit facts, FAQ, JSON-LD (`ClothingStore`, `FAQPage`, `VideoObject`).

## Images
All photography is Maybelle's own, hotlinked from their Squarespace CDN with `?format=` widths and `srcset`. Move it to the new host at launch and confirm photographer credits/usage (e.g. Rachel Leiner Photography, Mod Schwalbe, Julia Maloof Verderosa). No generated imagery is used: the client's editorial photography carries the page, so Flora was not needed here.

## Pattern references (Mobbin, structure only)
- metic. (pricing section): plain "from" prices per package with one enquire action. Applied to the per-path price tags.
- Time2book (scheduling flow): pick the service first, then see its duration and details. Applied to the paths chooser before handing off to HoneyBook.
- User Interviews (booking section): "Not sure which plan is right for you?" next to the form. Applied as the free 15-minute call fallback.

## Spacing, type & performance
Spacing tokens 8/12/16/24/32/48/64 with one fluid section padding; Newsreader display at 1.0–1.06 line height, body 1.65; labels .12em. axe-core (WCAG 2.2 AA + best practice): 0 violations at 1440 and 390. No horizontal overflow at 1440 / 390 / 360. One `backdrop-filter` (sticky header); one rAF scroll handler; reduced motion shows everything immediately.

## Before launch
- Logo is traced from the live site's PNG (`logo.svg`, `logo-mono.svg`); replace with the master vector.
- Confirm: try-on sizes (0–12 vs 0–14), the contact email, "40-minute direct train" wording, decade captions against each photo's actual gown, and photo credits.
- The CTAs point at the existing HoneyBook links; confirm which links are current.
- Fix the newsletter block or remove it.

## Files
`index.html` · `logo.svg` · `logo-mono.svg` · `favicon.svg` · `apple-touch-icon.png` · `icon-192.png` · `icon-512.png` · `site.webmanifest` · `og/og-video.mp4` · `og/og-image.jpg` · `og/og-preview.gif` · `og/og-video.html`

## Social preview & metadata
![OG preview](og/og-preview.gif)

`og:url`, canonical and all absolute URLs point at https://maybelle-nyc.vercel.app. At launch, find-and-replace that URL with `https://maybellenyc.com`. The OG video mirrors the hero: the 1930s Yosemite bride with a slow push-in, the wordmark and headline, the decade timeline with the 1930s block filling in blue, and the tab bar arriving last; 60 fps, 8 seconds.
