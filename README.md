# FitCheck Studio 👗

> แต่งตัวให้หุ่น 3D ตามธีมงาน — Casual Friday / Board Meeting / Client Dinner
> Dress up a 3D mannequin for work scenarios — Casual Friday, Board Meeting, Client Dinner

**🎮 Live demo:** https://codehub.sj88ai.com/fitcheck/

## 🎯 Game Concept

You get a 3D mannequin and 7 themed challenges. Pick the right outfit for each occasion, then walk the runway and get scored. v1.4 adds Halloween theme, AI Fashion Advisor, Outfit Comparison, Daily Challenge, Photo Avatar.

- **7 themes** with rubrics (Casual Friday, Board Meeting, Client Dinner, Beach Day, Wedding Guest, Office Party, **Halloween Night** 🎃)
- **64+ wardrobe items** across head/top/blazer/bottom/shoes/accessory slots
- **8 hat types** — Beanie, Cowboy, TopHat, Visor, Party, Witch, Cat, Bow (each with custom position+scale)
- **Drag & dress** — click items to equip, click again to unequip
- **Runway mode** — animation of the mannequin walking out
- **Score algorithm** — required slots (+30 each), accessory bonus (+10), style match (+5 each, cap 20), avoid-style penalty (-10), perfect outfit bonus (+30)
- **AI Fashion Advisor** — real-time tips on missing slots, style mismatch, color harmony, perfect outfit
- **Outfit Comparison** — side-by-side A vs B with score diff
- **Daily Challenge** — random theme per day, submit score, share link
- **Photo Avatar** — use latest photo or upload as profile picture
- **Save/Load Outfits** — 3 slots in localStorage

## 🎨 Themes

| Theme | Mood | Required | Style |
|-------|------|----------|-------|
| 👕 **Casual Friday** | Relaxed but neat | top + bottom + shoes | casual, jeans, t-shirt |
| 💼 **Board Meeting** | Ultra-formal | top + bottom + shoes + blazer | formal, blazer, pencil skirt, heels |
| 🍷 **Client Dinner** | Elegant & confident | top + bottom + shoes | dress, heels, pencil skirt |

## 🛠 Tech

- **Babylon.js 9.15** (WebGL2)
- **Single-file** vanilla HTML/CSS/JS (~38KB, 898 lines)
- **PBR materials** with environment IBL (CDN prefiltered HDR)
- **ArcRotateCamera** (constrained orbit)
- **Thai language UI** throughout
- **Mannequin parts**: body capsule, head sphere, eyes, smile, hair, legs, shoes
- **Accessory meshes** (watch/bag/necklace/earrings/scarf) toggled by `setEnabled`

## 📁 Structure

```
fitcheck/
├── index.html              # entire game in one file
└── screenshots/
    ├── 01-initial-casual.png
    ├── 01-ui.png
    ├── 02-board-meeting.png
    ├── 02-ui.png
    ├── 03-client-dinner.png
    ├── 03-ui.png
    ├── 04-runway.png
    └── live/
        ├── 01-live.png
        └── 01-live-ui.png
```

## 🚀 Run

Just open `index.html` in any modern browser. No build step.

```bash
# Or serve locally
python3 -m http.server 8080
open http://localhost:8080
```

## 🐛 Lessons learned (debugging the empty canvas)

Three bugs caused the 3D scene to render as an empty gradient:

1. **Backdrop positioned between camera and mannequin** — `z=-1.2` while camera at `z=-3.9`, mannequin at `z=0`. Backdrop was occluding the mannequin. Fix: move backdrop to `z=+1.5` (behind mannequin from camera's POV).

2. **PBR head material with IBL went dark** — `headMat.roughness=0.5` + environment IBL made the head face appear dark brown. Fix: `roughness=1.0` + `environmentIntensity=0.3`.

3. **applyItem race** — `hair.setEnabled(!STATE.equipped.head)` at the top of `applyItem` ran for EVERY item call. After the last non-head item, this re-disabled hair even when a head item was equipped. Fix: removed the redundant line; hair enable/disable handled inside the `'head'` switch case.

4. **Missing materials** — `scarfMesh` and `earringsMesh` had no material assigned, so `applyColor(mesh.material, color)` crashed with "Cannot set properties of null". Fix: created `scarfMat` and `earringsMat`.

5. **Scoring bug** — `for (const slot of Object.entries(theme.required))` was using `equipped.top || equipped.blazer` for BOTH top and blazer slots, so the score showed top-shirt for both. Fix: just use `equipped[slot]` directly.

6. **Perfect outfit unreachable** — `theme.perfectOutfit` was using literal strings like `'shirt'`, `'blazer'` that don't match item `style` values (`'formal'`, `'casual'`). Fix: changed perfectOutfit to use style values that items actually have.

## 📜 License

MIT
