---
name: travel-dog-cn
description: "Travel Dog — 你的AI旅行导盲犬。自动生成中文旅行攻略页面，包含目的地调研、主题视觉和CSS粒子特效。输出一个可直接使用的HTML文件，每屏一个板块。基于经过打磨的固定模板，只替换内容、照片、配色和粒子。"
license: Personal use
---

# Travel Dog CN

## Core Principle

**This is a "design fill-in-the-blank" skill, NOT a "generate from scratch" skill.**

The page layout, CSS structure, overlay depths, card styles, spacing, typography scale, and responsive breakpoints are ALL locked in a battle-tested template extracted from a real, iteratively-polished travel guide page. The skill only swaps: content, photos, color palette, particles, and fonts.

**NEVER generate HTML/CSS from scratch.** Always start from `references/template.html`.

---

## Input / Output

**Input**: 目的地 + 出行日期/季节 (e.g., "首尔赏樱, 4月5-9日")
**Output**: Single HTML file: `{destination}-guide-{year}.html`

---

## Pipeline (4 Steps)

### Step 1: 调研 (WebSearch)

Read `references/research-guide.md` for full search strategy.

Run WebSearch for 7 categories:
1. 天气与最佳出行时间
2. 必去景点 (8-15 locations with names in local language + Chinese)
3. 美食推荐 (signature dishes per city/region, price ranges)
4. 交通攻略 (airport transfer, trains, local transit, apps)
5. 实用贴士 (visa, SIM/eSIM, safety, etiquette, currency)
6. 预算参考 (3 tiers: budget/mid-range/luxury)
7. 季节特色 (festivals, events, seasonal activities during visit)

**搜索优先级:**
- Primary: 小红书风格攻略、知乎旅行话题、马蜂窝、携程攻略
- Secondary: Lonely Planet 中文版、TripAdvisor
- Cross-reference: English and local language sources for accuracy

### Step 2: 主题选择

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

### Step 3: 读模板 + 填充

Read `references/template.html` -- the fixed page skeleton.

Identify all `{{PLACEHOLDER}}` markers (~42 placeholders). Then fill each placeholder with destination-specific content:

**Lang:** `lang="zh-CN"` (hardcoded in template)

**Colors:** Swap CSS variables from theme-engine
```css
--primary: {{PRIMARY_COLOR}};
--primary-deep: {{PRIMARY_DEEP}};
/* ... etc */
```

**Fonts:** Always Noto Serif SC + Noto Sans SC (hardcoded in template, no need to change)

**Photos:** Search Unsplash for destination + theme keywords. MUST verify each URL returns HTTP 200 before using (curl -sI).

**Particles:** Copy CSS + JS from theme-engine for the selected theme's particle type.

**Content:** Fill in research data in Chinese -- all section titles, card content, itinerary days, tips, prep checklist.
- Tone: 像一个去过的朋友分享攻略，亲切口语化，可以用网络化的表达
- Currency: CNY primary with local currency in parentheses (e.g., `约¥45（7,000韩元）`)
- Temperature: ℃
- Date format: `4月5日（周六）`, `上午9:00 - 下午6:00`
- Distance: 公里 / 米

**Map:** Use Google Maps embed iframe (or destination-specific map service like Kakao for Korea). NOT a CSS-drawn route diagram.

**Map click-to-navigate:** Each `.panel-card` and `.panel-hotel` in the map panel MUST include a `data-loc="lat, lng"` attribute (e.g., `data-loc="37.5563, 126.9220"`). The template includes built-in JavaScript that detects these attributes and enables click-to-navigate: clicking a card re-centers the embedded map iframe on that location, and clicking the map section header resets to the default view. Without `data-loc` attributes, cards will not be interactive.

### Step 4: 验证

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

8. **Chinese typography fixed** -- Always Noto Serif SC (display) + Noto Sans SC (body). No variation needed.

9. **Single file output** -- One HTML file per guide. Complete, standalone, everything inline.

---

## Reference Files

| File | When to Read | Purpose |
|------|-------------|---------|
| `references/template.html` | Step 3 | **THE template** -- fixed HTML/CSS skeleton with ~42 placeholders |
| `references/research-guide.md` | Step 1 | WebSearch strategy (7 categories, Chinese sources prioritized) |
| `references/theme-engine.md` | Step 2 | 12 preset themes + custom theme generation rules |
| `references/page-structure.md` | Reference | Section specifications (what goes in each section) |
| `references/design-system.md` | Reference | Design rules (mostly locked in template now) |
