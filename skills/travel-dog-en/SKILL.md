---
name: travel-dog-en
description: "Travel Dog — Your AI guide dog for travel. Auto-generate beautiful English travel guide pages with destination research, themed visuals, and CSS ambient particles. Outputs one production-grade HTML file with one-screen-per-section layout. Uses a fixed, battle-tested template."
license: Personal use
---

# Travel Dog EN

## Core Principle

**This is a "design fill-in-the-blank" skill, NOT a "generate from scratch" skill.**

The page layout, CSS structure, overlay depths, card styles, spacing, typography scale, and responsive breakpoints are ALL locked in a battle-tested template extracted from a real, iteratively-polished travel guide page. The skill only swaps: content, photos, color palette, particles, and fonts.

**NEVER generate HTML/CSS from scratch.** Always start from `references/template.html`.

---

## Input / Output

**Input**: Destination + travel dates/season (e.g., "Italy, October 8-15")
**Output**: Single HTML file: `{destination}-guide-{year}.html`

---

## Pipeline (4 Steps)

### Step 1: Research (WebSearch)

Read `references/research-guide.md` for full search strategy.

Run WebSearch for 7 categories:
1. Weather & best time for travel dates
2. Must-visit spots (8-15 locations with names in local language + English)
3. Food & dining (signature dishes per city/region, price ranges)
4. Transportation (airport transfer, trains, local transit, apps)
5. Practical tips (visa, SIM/eSIM, safety, etiquette, currency)
6. Budget estimates (3 tiers: budget/mid-range/luxury)
7. Seasonal specials (festivals, events, seasonal activities during visit)

Search English sources primarily: Lonely Planet, AllTrails, TripAdvisor, NPS.gov, Wikitravel, Rome2Rio, Reddit travel subs, and travel blogs. Also search in the local language for official/local info when possible.

### Step 2: Theme Selection

Read `references/theme-engine.md`.

**Tier 1 -- Preset match?** Check 12 preset themes:
sakura, autumn, snow, ocean, bloom, metro, desert, aurora, alpine, forest, heritage, ruins

**Tier 2 -- No match?** Generate custom theme by:
1. Identify the destination's visual DNA (the ONE defining image)
2. Build 8 CSS color variables following preset structure
3. Design a CSS particle (what naturally falls/floats/drifts there?)
4. Choose Unsplash photo keywords
5. Set overlay gradients

**Lock before proceeding:** color palette, particle type, font pair, photo keywords.

### Step 3: Read Template + Fill

Read `references/template.html` -- the fixed page skeleton.

Identify all `{{PLACEHOLDER}}` markers (~42 placeholders). Then fill each placeholder with destination-specific content:

**Lang:** `lang="en"` (hardcoded)

**Colors:** Swap CSS variables from theme-engine
```css
--primary: {{PRIMARY_COLOR}};
--primary-deep: {{PRIMARY_DEEP}};
/* ... etc */
```

**Fonts:** Read `references/en-typography.md` and pick a distinctive pair per destination.
- NEVER use Inter, Arial, Roboto, or Helvetica for display fonts
- Add `font-variant-numeric: lining-nums` if using oldstyle-numeral fonts (Playfair Display, Cormorant Garamond, Lora, etc.)
- Match the font style to the destination mood (see en-typography.md for guidance)

**Photos:** Search Unsplash for destination + theme keywords. MUST verify each URL returns HTTP 200 before using (curl -sI).

**Particles:** Copy CSS + JS from theme-engine for the selected theme's particle type.

**Content:** Fill in research data in English -- all section titles, card content, itinerary days, tips, prep checklist.
- Tone: Professional yet approachable, like a high-quality travel magazine
- Currency: USD primary with local currency in parentheses (e.g., `~$5 (7,000 KRW)`)
- Temperature: Fahrenheit primary with Celsius in parentheses for non-US destinations (e.g., `68F (20C)`)
- Date format: `April 5 (Sat)`, `9:00 AM - 6:00 PM`
- Distance: Use metric for non-US destinations (km/m)

**Map:** Use Google Maps embed iframe (or destination-specific map service like Kakao for Korea). NOT a CSS-drawn route diagram.

**Map click-to-navigate:** Each `.panel-card` and `.panel-hotel` in the map panel MUST include a `data-loc="lat, lng"` attribute (e.g., `data-loc="37.5563, 126.9220"`). The template includes built-in JavaScript that detects these attributes and enables click-to-navigate: clicking a card re-centers the embedded map iframe on that location, and clicking the map section header resets to the default view. Without `data-loc` attributes, cards will not be interactive.

### Step 4: Verify

- Check all Unsplash URLs return HTTP 200: `curl -sI {url}` for each
- Review page structure -- all sections present, no empty placeholders
- Spot-check content accuracy against research
- Open in browser to verify layout, particles, and responsive behavior

---

## Critical Rules

1. **START FROM TEMPLATE** -- Never generate CSS from scratch. The template's layout, overlay depths, card opacity, spacing are all proven. Just fill in the blanks.

2. **NEVER use emoji** -- All icons must be inline SVG. Particles must be pure CSS shapes.

3. **Verify all Unsplash URLs** -- `curl -sI {url}` must return HTTP 200 before including. 404 images = broken page.

4. **NEVER use `background-attachment: fixed`** -- Causes visual bleed between sections. Already removed in template.

5. **Photo credits use `> *:not(.photo-credit)` selector** -- Prevents flex interference. Already in template.

6. **Map = real embed** -- Google Maps, Kakao Maps, etc. Not a CSS illustration.

7. **Research first, write second** -- Never fabricate prices, place names, or schedules.

8. **English typography matters** -- NEVER use Inter/Arial/Roboto/Helvetica for display fonts. Pick distinctive font pairs per destination. See `references/en-typography.md`.

9. **Single file output** -- One HTML file per guide. Complete, standalone, everything inline.

---

## Reference Files

| File | When to Read | Purpose |
|------|-------------|---------|
| `references/template.html` | Step 3 | **THE template** -- fixed HTML/CSS skeleton with ~42 placeholders |
| `references/research-guide.md` | Step 1 | WebSearch strategy (7 categories, quality standards) |
| `references/theme-engine.md` | Step 2 | 12 preset themes + custom theme generation rules |
| `references/en-typography.md` | Step 3 | English font pair presets (7 options) + usage guidance |
| `references/page-structure.md` | Reference | Section specifications (what goes in each section) |
| `references/design-system.md` | Reference | Design rules (mostly locked in template now) |
