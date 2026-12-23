# Power Tech Consultants — Merry Christmas 3D Experience

A cinematic, self-contained 3D Three.js Christmas celebration site for **Power Tech Consultants**, featuring real-time Aurora Borealis shaders, multi-stage crackling 3D fireworks & ground fountains, a crackling outdoor firepit, clickable spring-physics gift boxes, synthesized music box & firecracker audio, and a 3D embossed greeting card.

## Features

- **Power Tech Consultants Branding** — clean transparent logo badge in the header, loading screen, 3D embossed Season's Greetings card, AND an illuminated 3D roof-mounted marquee signboard on the alpine log cabin with pulsing LEDs and a cyan holo-scan frame (embedded base64 logo for zero CORS issues).
- **Futuristic Animated Controls** — everything runs automatically by default (tour, fireworks, periodic grand salvos, fountains, rising wish balloons, and SFX unlock on first interaction). The ultra-minimal floating holo-dock keeps the balloon pop score, `Music` and `Open Card`.
- **Diwali-Style Brand Animation** — floating glowing `logoFloat` emblem and vibrant shimmering `diwali-gradient-text` *"Best wishes from Power Tech Consultants"* signature banner, echoing the Diwali site's signature animation.
- **Always-Rising Wish Balloons** — smooth JS `requestAnimationFrame` balloon stream rising continuously bottom → top (immune to OS reduced-motion settings) carrying full glowing wishes. Click any balloon to pop it: colored shards, a golden flash ring, a soft pop sound, and a real firework launches from that spot into the 3D sky. Each pop scores a point and makes the balloons rise faster, so the speed scales with your score.
- **Multi-Stage 3D Fireworks & Firecrackers** — auto-launching show with ascending comet-trail rockets, periodic grand salvos every 15s, subtle sky-flash illumination, 5 distinct shell patterns (*Peony*, *Chrysanthemum*, *Willow*, *Saturn Ring*, *Crackle*), secondary strobe sub-bursts, and celebratory golden fountain sparklers flanking the clearing.
- **Holographic Winter Wonderland** — rotating orbital rings and expanding pulse wave around the hero tree, floating cyan/gold light motes, realistic layered Fraser Fir & Norway Spruce foliage, animated hero wish ticker & card wishes, crackling outdoor firepit, and clickable spring-physics gift boxes.
- **Keyboard Shortcuts** — `F` Launch Instant Salvo • `M` Music Box • `C` Greeting Card • `Esc` Close Card.

## Run locally

Open `index.html` directly in a modern browser, or serve the folder:

```bash
npx serve .
```

## Deploy to Vercel

```bash
npx vercel
```

Or push this folder to GitHub and import it on Vercel (no build step required).
