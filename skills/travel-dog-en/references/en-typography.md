# English Typography Reference

## Core Rule

**NEVER use Inter, Arial, Roboto, Helvetica, system-ui, or any generic system font for display/heading text.** These are fine for UI but make travel guides look generic and forgettable. Pick a distinctive display font that matches the destination's character.

Inter is allowed ONLY as a body font (Clean Geometric preset), never as a display font.

---

## 7 Font Pair Presets

### 1. Elegant
- **Display:** Playfair Display (serif, high contrast, classic)
- **Body:** Source Sans 3 (clean sans-serif, excellent readability)
- **Google Fonts URL:** `https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;900&family=Source+Sans+3:wght@300;400;500;700&display=swap`
- **CSS:**
  ```css
  --font-display: 'Playfair Display', serif;
  --font-body: 'Source Sans 3', sans-serif;
  ```
- **Best for:** European cities (Paris, Rome, Vienna), wine regions, romantic destinations
- **Note:** Playfair Display has oldstyle numerals -- `font-variant-numeric: lining-nums` is required

### 2. Modern Editorial
- **Display:** Cormorant Garamond (refined serif, editorial feel)
- **Body:** Outfit (geometric sans, modern and clean)
- **Google Fonts URL:** `https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;600;700&family=Outfit:wght@300;400;500;700&display=swap`
- **CSS:**
  ```css
  --font-display: 'Cormorant Garamond', serif;
  --font-body: 'Outfit', sans-serif;
  ```
- **Best for:** Cultural destinations, art trips (Florence, Kyoto), museum-heavy itineraries
- **Note:** Cormorant Garamond has oldstyle numerals -- `font-variant-numeric: lining-nums` is required

### 3. Warm Humanist
- **Display:** DM Serif Display (warm, inviting serif)
- **Body:** Karla (friendly, rounded sans-serif)
- **Google Fonts URL:** `https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=Karla:wght@300;400;500;700&display=swap`
- **CSS:**
  ```css
  --font-display: 'DM Serif Display', serif;
  --font-body: 'Karla', sans-serif;
  ```
- **Best for:** Nature destinations, hiking trips, countryside (New Zealand, Patagonia, Swiss Alps, national parks)
- **Note:** DM Serif Display uses lining numerals by default -- no fix needed, but the global rule covers it

### 4. Bold Contemporary
- **Display:** Fraunces (variable, quirky optical size, bold personality)
- **Body:** Libre Franklin (neutral, professional sans)
- **Google Fonts URL:** `https://fonts.googleapis.com/css2?family=Fraunces:wght@400;700;900&family=Libre+Franklin:wght@300;400;500;700&display=swap`
- **CSS:**
  ```css
  --font-display: 'Fraunces', serif;
  --font-body: 'Libre Franklin', sans-serif;
  ```
- **Best for:** Trendy cities (Seoul, Tokyo, Melbourne), food tours, modern travel experiences
- **Note:** Fraunces has oldstyle numerals at some optical sizes -- `font-variant-numeric: lining-nums` recommended

### 5. Clean Geometric
- **Display:** Sora (geometric sans, distinctive without being flashy)
- **Body:** Inter (the ONE exception where Inter is allowed -- as body only)
- **Google Fonts URL:** `https://fonts.googleapis.com/css2?family=Sora:wght@400;600;700;800&family=Inter:wght@300;400;500;700&display=swap`
- **CSS:**
  ```css
  --font-display: 'Sora', sans-serif;
  --font-body: 'Inter', sans-serif;
  ```
- **Best for:** Modern cities (Singapore, Dubai, Hong Kong), tech hubs, minimalist destinations
- **Note:** Both use lining numerals by default

### 6. Vintage
- **Display:** Lora (brushed serif, warm and traditional)
- **Body:** Nunito Sans (rounded sans, friendly)
- **Google Fonts URL:** `https://fonts.googleapis.com/css2?family=Lora:wght@400;600;700&family=Nunito+Sans:wght@300;400;500;700&display=swap`
- **CSS:**
  ```css
  --font-display: 'Lora', serif;
  --font-body: 'Nunito Sans', sans-serif;
  ```
- **Best for:** Historic towns, heritage sites (Prague, Edinburgh, Petra), vintage/retro vibes
- **Note:** Lora has oldstyle numerals -- `font-variant-numeric: lining-nums` is required

### 7. Luxury
- **Display:** Bodoni Moda (high contrast, fashion-forward, commanding)
- **Body:** Work Sans (refined geometric sans)
- **Google Fonts URL:** `https://fonts.googleapis.com/css2?family=Bodoni+Moda:wght@400;700;900&family=Work+Sans:wght@300;400;500;700&display=swap`
- **CSS:**
  ```css
  --font-display: 'Bodoni Moda', serif;
  --font-body: 'Work Sans', sans-serif;
  ```
- **Best for:** Luxury resorts (Maldives, Santorini, Amalfi Coast), premium/upscale travel
- **Note:** Bodoni Moda has oldstyle numerals -- `font-variant-numeric: lining-nums` is required

---

## Quick Selection Guide

| Destination Type | Recommended Preset | Why |
|-----------------|-------------------|-----|
| European romance (Paris, Venice, Barcelona) | Elegant | Playfair's high contrast feels classic and sophisticated |
| Art & culture (Florence, Kyoto, Istanbul) | Modern Editorial | Cormorant Garamond has editorial gravitas |
| Nature & hiking (Patagonia, Swiss Alps, Iceland) | Warm Humanist | DM Serif Display is warm without being stuffy |
| Trendy cities (Seoul, Tokyo, Melbourne) | Bold Contemporary | Fraunces has personality that matches urban energy |
| Modern metropolis (Singapore, Dubai, NYC) | Clean Geometric | Sora is sleek and forward-looking |
| Historic & heritage (Prague, Petra, Rome) | Vintage | Lora feels timeless and well-traveled |
| Luxury & resort (Maldives, Bora Bora, Amalfi) | Luxury | Bodoni Moda commands attention, feels premium |

---

## The `font-variant-numeric` Rule

Many serif display fonts use **oldstyle numerals** by default -- digits like 3, 4, 5, 7, 9 hang below the baseline, and 6 and 8 sit taller. This looks elegant in body text but causes problems in:
- Price displays (`$45` looks uneven)
- Date chips (`April 5-12` has numbers at different heights)
- Forecast cards (temperature and date values)

**Fix:** The template includes `font-variant-numeric: lining-nums` on the `body` element, which forces all fonts to use uniform-height numbers. This is a global safety net -- it works even if you forget which fonts need it.

Fonts that specifically need this fix:
- Playfair Display
- Cormorant Garamond
- Lora
- Bodoni Moda
- Fraunces (at some optical sizes)

Fonts that are fine without it (but the global rule doesn't hurt):
- DM Serif Display
- Sora
- Inter
- Source Sans 3
- Karla
- Outfit
- Libre Franklin
- Nunito Sans
- Work Sans
