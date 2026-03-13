# Travel Dog

**Your AI guide dog for travel.** A [Claude Code](https://claude.ai/code) skill that auto-generates beautiful, production-grade travel guide pages. Just tell it where you're going.

![Travel Dog — Seoul Cherry Blossom](assets/preview-seoul.png)

---

## What It Does

Travel Dog takes a destination and travel dates, then:

1. **Researches** the destination (weather, attractions, food, transport, budget, tips)
2. **Selects a visual theme** (12 presets + custom) with matching colors and ambient particles
3. **Generates a complete HTML page** from a battle-tested template -- every section fills one screen

The output is a single, standalone HTML file. No frameworks, no build step, no dependencies. Just open it in a browser.

---

## Gallery

### Italy -- Heritage Theme
*Renaissance gold + Byzantine purple. Italian mini-flag particles.*

![Italy Hero](assets/preview-italy.png)

![Italy Weather](assets/preview-italy-forecast.png)

![Italy Map](assets/preview-italy-map.png)

### Redwood National Parks -- Forest Theme
*Redwood bark brown + amber gold. Firefly particles.*

![Redwood Hero](assets/preview-redwood.png)

![Redwood Trails](assets/preview-redwood-trails.png)

### Seoul Cherry Blossom -- Sakura Theme
*Sakura pink + gold. Falling cherry blossom petals.*

![Seoul Hero](assets/preview-seoul.png)

---

## Features

- **One-screen-per-section layout** -- Hero, Weather, Interactive Map, Day-by-Day Itinerary, Tips, Packing Checklist
- **12 preset themes** -- sakura, autumn, snow, ocean, bloom, metro, desert, aurora, alpine, forest, heritage, ruins
- **Custom theme engine** -- can't find a preset? It generates colors, particles, and photo keywords from the destination's visual DNA
- **Ambient CSS particles** -- cherry blossoms, fireflies, snowflakes, mini flags... each destination gets a unique "easter egg"
- **Real map embeds** -- Google Maps, Kakao Maps, etc. Not CSS illustrations
- **Unsplash photos** -- every URL verified (HTTP 200) before use
- **Fully responsive** -- looks great on desktop and mobile
- **Zero emoji** -- all icons are inline SVG

---

## Two Skills

| Skill | Output | Tone |
|-------|--------|------|
| `travel-dog-en` | English HTML | Professional travel magazine |
| `travel-dog-cn` | Chinese HTML | Like a well-traveled friend sharing tips |

Each skill is independent. Pick the one that fits your audience.

---

## Installation

### For Claude Code users

Copy the skill folder into your Claude Code skills directory:

```bash
# English version
cp -r skills/travel-dog-en ~/.claude/skills/travel-dog-en

# Chinese version
cp -r skills/travel-dog-cn ~/.claude/skills/travel-dog-cn
```

The skill will be automatically available in your next Claude Code session.

### Usage

Just describe your trip:

```
I'm planning a trip to Kyoto in mid-November for the autumn foliage season.
```

```
帮我做一个冰岛极光之旅的攻略，明年2月去。
```

Travel Dog handles the rest.

---

## Repo Structure

```
Travel-Dog-skills/
  skills/
    travel-dog-en/          # English skill
      SKILL.md              # Skill definition + pipeline
      references/
        template.html       # The battle-tested HTML/CSS template
        theme-engine.md     # 12 themes + custom theme rules
        research-guide.md   # WebSearch strategy
        en-typography.md    # 7 English font pair presets
        page-structure.md   # Section specifications
        design-system.md    # Design rules
    travel-dog-cn/          # Chinese skill (same structure)
  examples/
    seoul-cherry-blossom/   # Seoul guide (EN + CN)
    italy-heritage/         # Italy guide (EN + CN)
    redwood-hiking/         # Redwood guide (EN + CN)
  assets/                   # README screenshots
```

---

## How It Works (Under the Hood)

Travel Dog is a **"design fill-in-the-blank" skill**, not a "generate from scratch" skill.

The HTML template was extracted from a real travel guide page that went through dozens of iterations -- every overlay depth, card opacity, spacing value, and responsive breakpoint was hand-tuned. The skill never touches the CSS layout. It only swaps:

- **Content** (text, itinerary, tips)
- **Photos** (Unsplash, verified)
- **Colors** (CSS variables)
- **Particles** (CSS + JS)
- **Fonts** (per-destination pairing)

This is why every output looks polished -- the design is locked, only the content changes.

---

## Theme Presets

| Theme | Colors | Particle | Best For |
|-------|--------|----------|----------|
| Sakura | Pink + Gold | Cherry blossoms | Japan in spring |
| Autumn | Amber + Crimson | Falling leaves | Fall foliage trips |
| Snow | Ice blue + Silver | Snowflakes | Winter destinations |
| Ocean | Teal + Sandy gold | Air bubbles | Beach & island trips |
| Bloom | Lavender + Green | Flower petals | Garden destinations |
| Metro | Neon + Dark gray | Light streaks | City breaks |
| Desert | Terracotta + Gold | Sand particles | Arid landscapes |
| Aurora | Purple + Green | Light ribbons | Nordic countries |
| Alpine | White + Pine green | Pine needles | Mountain trips |
| Forest | Deep green + Amber | Fireflies | National parks, hiking |
| Heritage | Gold + Purple | Custom per culture | Historical destinations |
| Ruins | Stone + Moss green | Dust motes | Archaeological sites |

Can't find a match? The theme engine generates a custom theme from the destination's "visual DNA."

---

## License

MIT

---

*Built with [Claude Code](https://claude.ai/code). Travel Dog -- because every trip deserves a guide who never gets lost.*
