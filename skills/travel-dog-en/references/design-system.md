# Design System -- CSS Rules & Visual Standards (English Version)

## One-Screen Layout
```css
.section {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
}
```
- Exception: Itinerary section uses `min-height: auto` and flows naturally
- Each section is a self-contained visual unit

## Typography

### English Font Rules
**NEVER use:** Inter, Arial, Roboto, Helvetica, system-ui, or any generic system font for display/headings.

Pick a distinctive pair per destination -- vary across guides. See `en-typography.md` for the full 7-preset table.

| Style | Display Font | Body Font | Best For |
|-------|-------------|-----------|----------|
| Elegant | Playfair Display | Source Sans 3 | European cities, wine regions |
| Modern Editorial | Cormorant Garamond | Outfit | Cultural destinations, art trips |
| Warm Humanist | DM Serif Display | Karla | Nature, hiking, countryside |
| Bold Contemporary | Fraunces | Libre Franklin | Trendy cities, food tours |
| Clean Geometric | Sora | Inter (ONLY as body) | Modern cities, tech hubs |
| Vintage | Lora | Nunito Sans | Historic towns, heritage sites |
| Luxury | Bodoni Moda | Work Sans | Luxury resorts, premium travel |

**Critical:** Add `font-variant-numeric: lining-nums` to the body element. This prevents oldstyle numerals (common in Playfair Display, Cormorant Garamond, Lora, Bodoni Moda) from appearing smaller than surrounding text. Already included in the template's body CSS.

### Type Scale
```
Hero title:     clamp(48px, 8vw, 96px)
Section title:  clamp(28px, 4vw, 40px)  -- or clamp(32px, 5vw, 44px) for dark banners
Card title:     16-17px
Body text:      13-15px
Caption/credit: 10-11px
Badge text:     13px with letter-spacing: 2px
```

## Photo Backgrounds with Overlay
```css
.photo-section {
  position: relative;
  background: url('unsplash-url') center/cover no-repeat;
  /* NEVER use background-attachment: fixed -- causes bleed */
}

.photo-section::before {
  content: '';
  position: absolute;
  inset: 0;
  /* Use theme overlay gradient from theme-engine.md */
  z-index: 1;
}

.photo-section .content {
  position: relative;
  z-index: 2;
}
```

## Photo Credits
```css
.photo-credit {
  position: absolute;
  bottom: 12px;
  right: 16px;
  font-size: 10px;
  color: rgba(255,255,255,0.5);
  z-index: 2;
  text-decoration: none;
}

/* CRITICAL: Prevent flex parent from repositioning credit */
.parent-flex > *:not(.photo-credit) {
  /* flex rules here */
}
```
Credit format: `Photo by {Name} on Unsplash` (always in English per Unsplash guidelines)

## CSS Ambient Particles
- Container: `position: fixed; inset: 0; pointer-events: none; z-index: 1000; overflow: hidden;`
- Generate particles via JavaScript on page load
- Each particle gets randomized: size, position, animation-duration, animation-delay, opacity
- Particle shapes are pure CSS (border-radius tricks), NEVER emoji characters
- Particle count: 15-25 for petals/leaves, 30-50 for snow, 8-10 for metro/aurora
- Colors from theme's JS color array

## Cards & Containers
```css
.card {
  background: rgba(255,255,255,0.85);
  backdrop-filter: blur(12px);
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.08);
}
/* Dark theme variant (metro, aurora) */
.dark .card {
  background: rgba(255,255,255,0.08);
  border: 1px solid rgba(255,255,255,0.12);
}
```

## Color Usage
- All colors via CSS custom properties from theme-engine.md
- `--primary`: Main accent, particle base, highlights
- `--primary-deep`: Hover states, headings, emphasis
- `--primary-light`: Card backgrounds, subtle fills
- `--accent`: Secondary accent, special callouts
- `--bg`: Page background
- `--text-dark`: Headings, primary text
- `--text-mid`: Secondary text, descriptions
- `--night`: Dark section backgrounds

## Responsive Breakpoints
```css
@media (max-width: 900px) {
  /* Map container stacks vertically */
}

@media (max-width: 640px) {
  .hero { min-height: 90vh; }
  .forecast-banner { min-height: 80vh; }
  .forecast-grid { flex-wrap: wrap; }
  .forecast-card { min-width: 140px; flex: 1; }
  .map-section { min-height: auto; }
  .tips-section { min-height: 80vh; }
  .itinerary-hero, .prep-hero { min-height: 40vh; }
}
```

## SVG Icons (No Emoji Policy)
- All icons must be inline SVG or CSS-drawn shapes
- Common travel icons: plane, map-pin, clock, wallet, wifi, shield, utensils, train
- Style: `width: 20px; height: 20px; stroke: currentColor; fill: none; stroke-width: 1.5;`
- Match icon color to theme's --primary or --text-mid

## Animation Principles
- Page load: Staggered fade-in with translateY (20px -> 0)
- Cards: `animation-delay` increments of 0.1s for cascade effect
- Hover: Subtle scale(1.02) + shadow increase, 0.3s ease
- Ambient particles: Continuous, subtle, never distracting
- Intersection Observer for scroll-triggered fade-in (already in template)
