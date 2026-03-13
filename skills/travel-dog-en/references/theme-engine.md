# Theme Engine -- Visual Theme Definitions

Each travel destination gets a visual theme based on its primary experience. The theme controls: color palette, ambient particles, photo search terms, overlay gradients, and typography mood.

## Theme Selection -- Two-Tier System

### Tier 1: Preset Themes (exact match)
When the destination clearly matches a preset, use it directly:

| Trigger Keywords | Theme |
|-----------------|-------|
| cherry blossom/sakura/spring + Japan/Korea | `sakura` |
| autumn/maple/fall/foliage | `autumn` |
| snow/ski/winter/hokkaido/alps | `snow` |
| beach/island/tropical/summer/bali/maldives/okinawa | `ocean` |
| lavender/sunflower/tulip/provence/flower field | `bloom` |
| city/urban/nightlife/tokyo/new york/london/dubai | `metro` |
| desert/morocco/egypt/sahara | `desert` |
| aurora/northern lights/iceland/norway | `aurora` |
| hiking/trek/mountain/trail/patagonia/nepal | `alpine` |
| forest/rainforest/redwood/jungle | `forest` |
| art/museum/renaissance/gallery/florence/paris art | `heritage` |
| ruins/temple/history/rome/greece/petra/angkor | `ruins` |

### Tier 2: Custom Theme Generation (no match)
When no preset fits (e.g., "Italian food tour", "New Zealand road trip", "Morocco blue city"), **generate a custom theme** by:

1. **Identify the destination's visual DNA** -- What is the ONE image that defines this trip? (Tuscan hills, fjord blue, temple gold, jungle green...)
2. **Pick a color palette** -- Extract 7 CSS variables following the same structure as presets:
   - `--primary`: The defining color of the destination
   - `--primary-deep`: A richer/darker version
   - `--primary-light`: A tinted background wash
   - `--accent`: A contrasting pop color
   - `--bg`: Page background (light or dark)
   - `--text-dark`, `--text-mid`: Text colors that work on --bg
   - `--night`: Dark section color
3. **Design a CSS particle** -- What naturally "falls" or "floats" at this destination? Must be achievable with CSS border-radius + keyframes:
   - Leaves, petals, dust -> fall from top
   - Fireflies, sparks, stars -> drift randomly
   - Bubbles, mist -> rise from bottom
   - Light rays, bokeh -> slow float
4. **Choose photo keywords** -- 3-4 Unsplash search terms specific to the destination
5. **Set overlay gradients** -- Hero (light wash) + dark section (deep atmosphere)

### Custom Theme Examples

**Italian Art Trip** -> `heritage` theme base, customize:
- Primary from Renaissance warm ochre, accent from Mediterranean blue
- Particle: golden dust motes floating slowly (like light through cathedral windows)

**Redwood Forest** -> `forest` theme base:
- Primary from deep moss green, accent from warm bark brown
- Particle: tiny fireflies with glow (radial-gradient circles, slow random drift)

**New Zealand Road Trip** -> custom:
- Primary from mountain teal, accent from sunset gold
- Particle: light bokeh circles (like lens flare on a scenic drive)

**Morocco Blue City** -> custom:
- Primary from Chefchaouen blue, accent from terracotta
- Particle: tiny geometric shapes (Islamic pattern fragments, slow drift)

---

## Theme: `sakura` (Cherry Blossom)

### Color Palette
```css
:root {
  --primary: #F8B4C8;      /* sakura pink */
  --primary-deep: #E8729A;  /* deep pink */
  --primary-light: #FDE8EF; /* blush */
  --accent: #D4A853;        /* gold */
  --bg: #FFF9F5;            /* cream */
  --text-dark: #3A2E3E;     /* warm dark */
  --text-mid: #6B5E70;      /* muted purple-gray */
  --night: #2C3E6B;         /* night blue */
}
```

### Ambient Particle: Falling Petals
```css
.petal {
  position: absolute;
  top: -40px;
  width: 14px;
  height: 14px;
  background: var(--primary);
  border-radius: 50% 0 50% 50%;
  opacity: 0.6;
  animation: fall linear infinite;
}

@keyframes fall {
  0% { transform: translateY(-40px) rotate(0deg) translateX(0); opacity: 0; }
  10% { opacity: 0.7; }
  90% { opacity: 0.5; }
  100% { transform: translateY(100vh) rotate(720deg) translateX(80px); opacity: 0; }
}
```
**JS colors:** `['#F8B4C8', '#FDE8EF', '#F7A8C4', '#FFD4E5', '#FFECF2']`

### Photo Keywords
`cherry blossom`, `sakura`, `pink flowers spring`, `{city} cherry blossom`

### Overlay Style
```css
/* Hero overlay -- warm pink to cream */
linear-gradient(180deg, rgba(253,232,239,0.82) 0%, rgba(255,249,245,0.88) 50%, rgba(255,255,255,0.95) 100%)
/* Dark section overlay -- night blue */
linear-gradient(180deg, rgba(44,62,107,0.75) 0%, rgba(74,63,107,0.82) 100%)
```

---

## Theme: `autumn` (Fall Foliage)

### Color Palette
```css
:root {
  --primary: #D4853A;       /* amber */
  --primary-deep: #B8451C;  /* deep rust */
  --primary-light: #FFF0E0; /* warm cream */
  --accent: #8B2500;        /* dark red */
  --bg: #FFFAF5;            /* warm white */
  --text-dark: #3E2E1E;     /* brown-black */
  --text-mid: #7A6555;      /* warm gray */
  --night: #2E1B0E;         /* deep brown */
}
```

### Ambient Particle: Falling Leaves
```css
.leaf {
  position: absolute;
  top: -30px;
  width: 16px;
  height: 20px;
  background: var(--primary);
  border-radius: 0 80% 0 80%;
  opacity: 0.7;
  animation: leafFall linear infinite;
}

@keyframes leafFall {
  0% { transform: translateY(-30px) rotate(0deg) translateX(0); opacity: 0; }
  10% { opacity: 0.7; }
  50% { transform: translateY(50vh) rotate(360deg) translateX(60px); }
  90% { opacity: 0.4; }
  100% { transform: translateY(100vh) rotate(720deg) translateX(-30px); opacity: 0; }
}
```
**JS colors:** `['#D4853A', '#B8451C', '#E6A54D', '#C73E1D', '#8B6914']`
**Leaf shape variation:** Randomize border-radius between `0 80% 0 80%` (maple-like) and `50% 0 50% 0` (rounded leaf). Also randomize width 12-20px.

### Photo Keywords
`autumn leaves`, `maple foliage`, `fall colors`, `{city} autumn`

### Overlay Style
```css
/* Hero -- warm amber wash */
linear-gradient(180deg, rgba(255,240,224,0.85) 0%, rgba(255,250,245,0.9) 50%, rgba(255,255,255,0.95) 100%)
/* Dark section -- deep brown */
linear-gradient(180deg, rgba(46,27,14,0.75) 0%, rgba(62,46,30,0.82) 100%)
```

---

## Theme: `snow` (Winter / Snow)

### Color Palette
```css
:root {
  --primary: #A8C8E8;       /* ice blue */
  --primary-deep: #4A7BA8;  /* steel blue */
  --primary-light: #EEF4FA; /* frost */
  --accent: #C0C0C0;        /* silver */
  --bg: #F8FAFC;            /* cool white */
  --text-dark: #1E2D3D;     /* dark navy */
  --text-mid: #5A6B7A;      /* slate */
  --night: #0F1926;         /* midnight */
}
```

### Ambient Particle: Snowflakes
```css
.snowflake {
  position: absolute;
  top: -10px;
  width: 6px;
  height: 6px;
  background: white;
  border-radius: 50%;
  opacity: 0.8;
  filter: blur(0.5px);
  animation: snowFall linear infinite;
}

@keyframes snowFall {
  0% { transform: translateY(-10px) translateX(0); opacity: 0; }
  10% { opacity: 0.9; }
  90% { opacity: 0.6; }
  100% { transform: translateY(100vh) translateX(40px); opacity: 0; }
}
```
**JS:** Randomize size 3-10px. Larger ones get `filter: blur(1px)` for depth. Slow duration (10-20s). Gentle horizontal sway via `translateX` oscillation.

### Photo Keywords
`snow landscape`, `winter`, `ski resort`, `snowy mountain`, `{city} winter`

### Overlay Style
```css
/* Hero -- frost wash */
linear-gradient(180deg, rgba(238,244,250,0.85) 0%, rgba(248,250,252,0.9) 50%, rgba(255,255,255,0.95) 100%)
/* Dark section -- midnight blue */
linear-gradient(180deg, rgba(15,25,38,0.8) 0%, rgba(30,45,61,0.85) 100%)
```

---

## Theme: `ocean` (Beach / Tropical)

### Color Palette
```css
:root {
  --primary: #3CC8B4;       /* turquoise */
  --primary-deep: #0891B2;  /* ocean blue */
  --primary-light: #E0F7F4; /* seafoam */
  --accent: #F0A050;        /* coral/sand gold */
  --bg: #FAFCFB;            /* cool white */
  --text-dark: #1A3038;     /* deep teal */
  --text-mid: #5A7A80;      /* muted teal */
  --night: #0C2233;         /* deep ocean */
}
```

### Ambient Particle: Light Bokeh / Bubbles
```css
.bubble {
  position: absolute;
  bottom: -20px;
  width: 10px;
  height: 10px;
  background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.8), rgba(60,200,180,0.2));
  border-radius: 50%;
  border: 1px solid rgba(255,255,255,0.3);
  opacity: 0.6;
  animation: bubbleRise linear infinite;
}

@keyframes bubbleRise {
  0% { transform: translateY(20px) translateX(0) scale(0.5); opacity: 0; }
  10% { opacity: 0.6; }
  80% { opacity: 0.3; }
  100% { transform: translateY(-100vh) translateX(30px) scale(1); opacity: 0; }
}
```
**JS:** Randomize size 6-16px. Rise from bottom. Gentle wobble. Duration 8-16s.

### Photo Keywords
`tropical beach`, `ocean`, `crystal water`, `coral reef`, `{city} beach`

### Overlay Style
```css
/* Hero -- seafoam wash */
linear-gradient(180deg, rgba(224,247,244,0.82) 0%, rgba(250,252,251,0.88) 50%, rgba(255,255,255,0.95) 100%)
/* Dark section -- deep ocean */
linear-gradient(180deg, rgba(12,34,51,0.78) 0%, rgba(8,145,178,0.65) 100%)
```

---

## Theme: `bloom` (Flower Fields)

### Color Palette
```css
:root {
  --primary: #9B7FD4;       /* lavender */
  --primary-deep: #7C5CB8;  /* deep purple */
  --primary-light: #F0ECFA; /* light lavender */
  --accent: #E8B83C;        /* sunflower gold */
  --bg: #FDFBF8;            /* warm white */
  --text-dark: #2E2640;     /* dark purple */
  --text-mid: #6B5E80;      /* muted purple */
  --night: #1E1433;         /* deep night */
}
```

### Ambient Particle: Multi-color Petals
Same CSS shape as sakura petals, but with varied colors:
**JS colors:** `['#9B7FD4', '#E8B83C', '#F7A8C4', '#7FD49B', '#D4A0F7']`
Wider shapes (width 10-18px), slower fall (8-14s).

### Photo Keywords
`lavender field`, `sunflower field`, `tulip garden`, `flower field`, `{region} flowers`

---

## Theme: `metro` (Urban / City)

### Color Palette
```css
:root {
  --primary: #FF6B35;       /* neon orange */
  --primary-deep: #E8453A;  /* hot red */
  --primary-light: #FFF0EB; /* warm glow */
  --accent: #FFD700;        /* gold */
  --bg: #0F0F0F;            /* near black -- THIS THEME IS DARK BY DEFAULT */
  --text-dark: #FFFFFF;     /* white */
  --text-mid: #A0A0A0;      /* gray */
  --night: #1A1A2E;         /* dark navy */
}
```

### Ambient Particle: Light Particles
```css
.particle {
  position: absolute;
  top: -10px;
  width: 3px;
  height: 3px;
  background: rgba(255,215,0,0.6);
  border-radius: 50%;
  filter: blur(1px);
  animation: drift linear infinite;
}

@keyframes drift {
  0% { transform: translate(0, -10px); opacity: 0; }
  20% { opacity: 0.6; }
  80% { opacity: 0.3; }
  100% { transform: translate(50px, 100vh); opacity: 0; }
}
```
**JS:** Very small (2-5px), high blur, slow drift, sparse count (8-10 at a time). Colors: `['rgba(255,215,0,0.6)', 'rgba(255,107,53,0.4)', 'rgba(255,255,255,0.3)']`

### Photo Keywords
`{city} skyline night`, `{city} street`, `neon lights`, `urban architecture`

---

## Theme: `aurora` (Northern Lights)

### Color Palette
```css
:root {
  --primary: #5BE8A0;       /* aurora green */
  --primary-deep: #2DB87A;  /* deep green */
  --primary-light: #E8FAF0; /* mint */
  --accent: #B066E8;        /* aurora purple */
  --bg: #080C14;            /* dark sky -- DARK THEME */
  --text-dark: #E8F0F0;     /* light */
  --text-mid: #8AA0A8;      /* muted */
  --night: #040810;         /* deep black */
}
```

### Ambient Particle: Gentle Glow Orbs
```css
.orb {
  position: absolute;
  top: 20%;
  width: 80px;
  height: 80px;
  background: radial-gradient(circle, rgba(91,232,160,0.15) 0%, transparent 70%);
  border-radius: 50%;
  filter: blur(20px);
  animation: orbFloat 12s ease-in-out infinite;
}

@keyframes orbFloat {
  0%, 100% { transform: translate(0, 0) scale(1); opacity: 0.3; }
  50% { transform: translate(40px, -30px) scale(1.3); opacity: 0.5; }
}
```
**JS:** Only 4-6 large orbs, colors alternate green/purple, very slow movement, high blur.

### Photo Keywords
`northern lights`, `aurora borealis`, `iceland aurora`, `{region} night sky`

---

## Theme: `desert`

### Color Palette
```css
:root {
  --primary: #D4A06A;       /* sand */
  --primary-deep: #B87333;  /* copper */
  --primary-light: #FFF5E8; /* warm sand */
  --accent: #E85050;        /* sunset red */
  --bg: #FFFAF3;            /* warm white */
  --text-dark: #3A2A1A;     /* dark brown */
  --text-mid: #8A7A6A;      /* dusty */
  --night: #1A0A00;         /* deep night */
}
```

### Ambient Particle: Sand Dust
Tiny dots (2-4px), very low opacity (0.15-0.3), horizontal drift, warm colors.

### Photo Keywords
`desert landscape`, `sand dunes`, `{region} desert`, `sahara sunset`

---

## Theme: `alpine` (Mountain / Hiking)

### Color Palette
```css
:root {
  --primary: #4A8C6F;       /* mountain green */
  --primary-deep: #2D6B4E;  /* deep forest */
  --primary-light: #E8F5EE; /* meadow mist */
  --accent: #D4915E;        /* trail dust / sunset */
  --bg: #F7FAF8;            /* cool white */
  --text-dark: #1E3328;     /* deep green-black */
  --text-mid: #5A7A6A;      /* sage */
  --night: #0E1F18;         /* mountain night */
}
```

### Ambient Particle: Drifting Mist
```css
.mist {
  position: absolute;
  bottom: 10%;
  width: 120px;
  height: 40px;
  background: radial-gradient(ellipse, rgba(255,255,255,0.15) 0%, transparent 70%);
  border-radius: 50%;
  filter: blur(15px);
  animation: mistDrift linear infinite;
}

@keyframes mistDrift {
  0% { transform: translateX(-100px) scale(0.8); opacity: 0; }
  20% { opacity: 0.3; }
  80% { opacity: 0.15; }
  100% { transform: translateX(100vw) scale(1.5); opacity: 0; }
}
```
**JS:** 6-10 clouds, randomize width 80-200px, height 20-60px, duration 15-25s. Spawn from left edge, drift right. Vertical position varies 5%-40% from bottom.

### Photo Keywords
`mountain trail`, `hiking landscape`, `alpine meadow`, `{region} mountain`

### Overlay Style
```css
/* Hero -- meadow mist */
linear-gradient(180deg, rgba(232,245,238,0.82) 0%, rgba(247,250,248,0.88) 50%, rgba(255,255,255,0.95) 100%)
/* Dark section -- mountain night */
linear-gradient(180deg, rgba(14,31,24,0.78) 0%, rgba(45,107,78,0.65) 100%)
```

---

## Theme: `forest` (Deep Forest / Jungle)

### Color Palette
```css
:root {
  --primary: #3D7A4A;       /* canopy green */
  --primary-deep: #1B4D2E;  /* deep forest */
  --primary-light: #E4F0E8; /* dappled light */
  --accent: #C8A84E;        /* sunbeam gold */
  --bg: #F5F8F5;            /* forest air */
  --text-dark: #162118;     /* shadow */
  --text-mid: #5A7062;      /* moss */
  --night: #0A1A0F;         /* deep canopy */
}
```

### Ambient Particle: Fireflies
```css
.firefly {
  position: absolute;
  width: 4px;
  height: 4px;
  background: radial-gradient(circle, rgba(200,168,78,0.9) 0%, rgba(200,168,78,0) 70%);
  border-radius: 50%;
  filter: blur(0.5px);
  animation: fireflyFloat ease-in-out infinite;
}

@keyframes fireflyFloat {
  0%, 100% { transform: translate(0, 0) scale(1); opacity: 0.2; }
  25% { transform: translate(15px, -20px) scale(1.5); opacity: 0.8; }
  50% { transform: translate(-10px, -35px) scale(1); opacity: 0.3; }
  75% { transform: translate(20px, -15px) scale(1.8); opacity: 0.9; }
}
```
**JS:** 12-18 fireflies, randomize size 3-6px, duration 4-8s, scattered across viewport. Each one gets a unique keyframe path by randomizing translate values. Colors: `['rgba(200,168,78,0.9)', 'rgba(180,210,80,0.7)', 'rgba(220,200,100,0.8)']`

### Photo Keywords
`forest canopy`, `redwood trees`, `jungle`, `{region} forest`, `sunlight through trees`

### Overlay Style
```css
/* Hero -- dappled light */
linear-gradient(180deg, rgba(228,240,232,0.8) 0%, rgba(245,248,245,0.85) 50%, rgba(255,255,255,0.92) 100%)
/* Dark section -- deep canopy */
linear-gradient(180deg, rgba(10,26,15,0.82) 0%, rgba(27,77,46,0.7) 100%)
```

---

## Theme: `heritage` (Art / Culture / Renaissance)

### Color Palette
```css
:root {
  --primary: #B8860B;       /* Renaissance gold / ochre */
  --primary-deep: #8B6508;  /* aged gold */
  --primary-light: #FDF5E6; /* parchment */
  --accent: #6B4C8A;        /* Byzantine purple */
  --bg: #FFFCF5;            /* warm ivory */
  --text-dark: #2C2215;     /* dark umber */
  --text-mid: #7A6B5A;      /* warm gray */
  --night: #1A150E;         /* gallery dark */
}
```

### Ambient Particle: Golden Dust Motes
```css
.mote {
  position: absolute;
  width: 3px;
  height: 3px;
  background: radial-gradient(circle, rgba(184,134,11,0.6) 0%, rgba(184,134,11,0) 70%);
  border-radius: 50%;
  animation: moteDrift ease-in-out infinite;
}

@keyframes moteDrift {
  0% { transform: translate(0, 0); opacity: 0; }
  15% { opacity: 0.5; }
  50% { transform: translate(30px, -40px); opacity: 0.7; }
  85% { opacity: 0.3; }
  100% { transform: translate(-10px, 20px); opacity: 0; }
}
```
**JS:** 15-20 motes, randomize size 2-5px, duration 6-12s. Slow, undirected movement like dust in a sunbeam through a cathedral window. Occasional larger mote (8px) with higher blur for depth. Colors: `['rgba(184,134,11,0.5)', 'rgba(220,180,60,0.4)', 'rgba(255,215,100,0.3)']`

### Photo Keywords
`{city} architecture`, `renaissance art`, `cathedral interior`, `{region} historic`, `museum gallery`

### Overlay Style
```css
/* Hero -- parchment wash */
linear-gradient(180deg, rgba(253,245,230,0.85) 0%, rgba(255,252,245,0.9) 50%, rgba(255,255,255,0.95) 100%)
/* Dark section -- gallery dark */
linear-gradient(180deg, rgba(26,21,14,0.8) 0%, rgba(44,34,21,0.85) 100%)
```

---

## Theme: `ruins` (Ancient / Historical / Archaeological)

### Color Palette
```css
:root {
  --primary: #C4956A;       /* sandstone */
  --primary-deep: #8B6E4E;  /* worn stone */
  --primary-light: #F8F0E8; /* limestone */
  --accent: #7B9E6B;        /* overgrown vine */
  --bg: #FBF8F3;            /* warm stone */
  --text-dark: #2E251C;     /* shadow */
  --text-mid: #7A6E60;      /* weathered */
  --night: #1C1510;         /* ancient dark */
}
```

### Ambient Particle: Slow Dust Drift
```css
.dust {
  position: absolute;
  top: -5px;
  width: 2px;
  height: 2px;
  background: rgba(196,149,106,0.4);
  border-radius: 50%;
  animation: dustSlow linear infinite;
}

@keyframes dustSlow {
  0% { transform: translate(0, -5px) scale(1); opacity: 0; }
  10% { opacity: 0.4; }
  50% { transform: translate(40px, 50vh) scale(1.2); opacity: 0.3; }
  90% { opacity: 0.15; }
  100% { transform: translate(-20px, 100vh) scale(0.8); opacity: 0; }
}
```
**JS:** 20-30 very small particles (1-3px), very slow (12-20s), low opacity (0.15-0.4). The feeling of ancient air. Mix warm tones: `['rgba(196,149,106,0.3)', 'rgba(180,160,130,0.25)', 'rgba(210,180,140,0.2)']`

### Photo Keywords
`ancient ruins`, `{destination} ruins`, `archaeological site`, `{region} temple`, `historic architecture`

### Overlay Style
```css
/* Hero -- limestone wash */
linear-gradient(180deg, rgba(248,240,232,0.82) 0%, rgba(251,248,243,0.88) 50%, rgba(255,255,255,0.95) 100%)
/* Dark section -- ancient night */
linear-gradient(180deg, rgba(28,21,16,0.8) 0%, rgba(46,37,28,0.82) 100%)
```
