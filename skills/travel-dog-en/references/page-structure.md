# Page Structure -- Section Specifications (English Version)

Each travel guide page follows this section order. Every section uses `min-height: 100vh` with flex centering (except itinerary which scrolls naturally).

## 1. Hero Section

- Full viewport height
- Background: Unsplash destination photo with themed gradient overlay
- Content: Destination name (large display font), travel dates, tagline/subtitle
- CSS ambient particles floating over the hero (theme-specific: petals, snowflakes, leaves, etc.)
- Particle container is `position: fixed` covering full viewport, `pointer-events: none`, `z-index: 1000`
- Scroll hint at bottom: "Scroll to explore"
- Photo credit link: absolute positioned, bottom-right, small text

## 2. Forecast / Best Time Section (forecast-banner)

- Full viewport, photo background with dark overlay
- Cards showing best travel periods (e.g., bloom forecast, weather windows, peak vs off-peak)
- Cards in a single row (`flex-wrap: nowrap`), enlarged for visual impact
- Each card: date range, status/description, visual indicator
- If seasonal (cherry blossom, autumn leaves): show bloom/color forecast with timeline
- If year-round destination: show best months with weather summary
- Optional: outfit/packing tips row below cards

## 3. Interactive Map Section

- Wrapped in a `.map-section-wrapper` div with subtle background image
- Title: "Top Attractions Map" or similar
- Map container with max-width constraint (~1400px centered)
- Left panel: scrollable list of spots with numbered cards, tags, descriptions, distance info
- Right side: Leaflet interactive map with custom markers and popups
- Spot markers as colored dots on the map with hover tooltips
- Map can be an embedded iframe (Google Maps/Kakao) or Leaflet with markers
- If no meaningful map data, replace with "Top Attractions" grid
- Mobile: stacks vertically (panel on top, map below)

## 4. Itinerary Section (can exceed viewport height)

- Hero banner at top with photo background and overlay
- Title: "X-Day Itinerary" with subtitle
- Timeline layout: day-by-day schedule
- Each day: header with day number + theme + date, then timeline items
- Each timeline item: time, activity name, description, tags
- Visual timeline connector (vertical line with dots)
- Day tips in callout boxes
- This is the ONE section allowed to scroll beyond one viewport

## 5. Tips Section

- Full viewport, photo background with light overlay
- Title: "Travel Tips" or "Practical Tips"
- Practical travel tips organized in categories
- Categories: Getting Around, Money & Budget, Language, Connectivity, Safety, Etiquette
- Each tip: SVG icon + title + brief description
- Grid layout, 2-3 columns (responsive to 1 column on mobile)
- All icons must be inline SVG, NEVER emoji

## 6. Preparation Section

- Hero banner with photo background
- Title: "Before You Go" with subtitle
- Checklist-style layout with timeline phases
- Phases: 4+ weeks before, 2 weeks before, 1 week before, day before
- Each phase: category cards (Documents, Packing, Apps, Bookings)
- Each card: icon + title + description with action items
- Can include cost summary or app download grid

## 7. Food Section (Optional)

- Can be inserted between any sections or omitted entirely
- If the destination is known for food culture, include as a dedicated section
- Signature dishes with local names, descriptions, price ranges in USD
- Restaurant recommendations with area/neighborhood info

## 8. Footer

- Simple centered text
- Attribution, date created, any disclaimers

## General Rules for All Sections

- `min-height: 100vh; display: flex; align-items: center; justify-content: center;`
- Photo backgrounds use `background-size: cover; background-position: center;`
- Overlay via `::before` pseudo-element with theme gradient
- Content container max-width ~1200px with generous padding
- Section transitions: clean cut (no scroll-snap, just natural flow)
- All photo credits: `position: absolute; bottom: 12px; right: 16px; font-size: 10px;`
- Photo credit links use `> *:not(.photo-credit)` selector to avoid flex interference

## Unsplash Photo Integration

- Use Unsplash source URLs: `https://images.unsplash.com/photo-{id}?w={width}&h={height}&fit=crop&q=80&auto=format`
- Search for photos matching theme keywords + destination
- Each major section should have a background photo
- Always include photographer credit with link
- Do NOT use `background-attachment: fixed` (causes visual bleed between sections)
- MUST verify each URL returns HTTP 200 before using (`curl -sI`)

## English Content Conventions

- **Currency**: USD primary with local currency in parentheses -- `~$5 (7,000 KRW)`
- **Temperature**: Fahrenheit primary with Celsius in parentheses -- `68F (20C)`
- **Dates**: `April 5 (Sat)`, `9:00 AM - 6:00 PM`
- **Duration**: `~2 hours`
- **Distance**: Use metric for non-US destinations (km/m)
- **Location names**: `English Name (Local Name)` -- e.g., `Gyeongbokgung Palace (경복궁)`
- **Tone**: Professional yet approachable, like a high-quality travel magazine
