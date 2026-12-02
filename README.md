# KHAWLA | خولة — THE WORLD WITHIN

An explorable, bilingual (English / العربية) 3D portfolio world, built with React, TypeScript, Three.js / React Three Fiber, GSAP and Zustand.

Visitors enter as an explorer in a burgundy coat and walk between seven creative districts and the central Origin. Each district has its own architecture, atmosphere, gallery mechanic and transition. All the work is also available without the 3D world: a project index, direct project URLs, a lite presentation, and pre-rendered HTML for search engines.

> **All projects in this build are demonstration content.** The artwork, photographs, interfaces and films were generated procedurally by `scripts/generate-demo-media.mjs`. Every image carries a visible "DEMONSTRATION ARTWORK / عمل توضيحي" label, and every project page says it is a demonstration. The biography is placeholder text, and no contact details are configured. Replace them with real content before publishing (see [Updating content](#updating-content)).

---

## Quick start

```bash
npm install
npm run dev          # http://localhost:5173
npm run build        # typecheck + production build + SEO pre-render → dist/
npm run preview      # serve dist/ locally (http://localhost:4173)
```

Requirements: Node 20+. The optional asset scripts (`npm run media`, `scripts/og-image.mjs`) also need Playwright's Chromium and `ffmpeg`.

### Deployment

`dist/` is a fully static site, so any static host works.

| Variable | Purpose | Default |
|---|---|---|
| `SITE_URL` | Absolute origin used for canonical, hreflang, Open Graph and the sitemap | `site.url` in `src/content/site.ts` |
| `BASE_PATH` | Serve from a sub-path (e.g. GitHub Pages `/repo/`) | `/` |

```bash
SITE_URL=https://khawla.studio npm run build
```

- **Netlify:** `dist/_redirects` is generated. Every route is also pre-rendered as `dist/<route>/index.html`.
- **Vercel:** `vercel.json` is included.
- **GitHub Pages:** `.github/workflows/deploy.yml` builds and publishes on every push to `main` and sets the base path and site URL for you. One-time setup: repository **Settings → Pages → Source: GitHub Actions**. The site appears at `https://<user>.github.io/<repo>/`.
- **A claude.ai artifact** (single-document host): `npm run build:artifact` makes `dist-artifact/` with `#hash` routing and relative asset paths.

---

## Controls

| Desktop | Touch |
|---|---|
| **W A S D / arrows**: move · **Shift**: faster | Left joystick (push to the edge to run) |
| **Mouse drag**: camera (optional pointer-lock in Settings) · **wheel**: zoom | Drag anywhere else: camera · pinch: zoom |
| **Click the ground**: walk there (waypoint navigation) · **click an artwork**: walk to it and open it | Tap ground / artwork |
| **E**: interact · **M**: world map · **Esc**: menu / close | Contextual action button |

Every prompt can also be clicked. Everything is reachable without game controls: **Index**, **Map → Travel**, **Guided tour**, the **lite presentation** and direct URLs.

---

## The world

| District | Gallery mechanic | Transition into it |
|---|---|---|
| **The Origin · البداية** | Plaza with a floating burgundy KHAWLA wordmark that turns to face you. The pool beneath "reflects" **خولة** instead. Physical atlas table (opens the map) and tour obelisk. | — |
| **Identity District · عالم الهوية** | Brand monuments: stele with the identity, applications on flanking stands, and a symbol that rises and spins as you approach. A floating editorial field over the avenue. | Architectural: fins along the bridge rise as you cross |
| **Design Lab · مختبر التصميم** | Exploded archives: layers separate in depth on approach and reorganise to bring a new artwork forward. Rotating double-sided panels, colour planes that react to you. | Material transformation: bridge plates flip from stone to colour |
| **Memory Garden · حديقة الذاكرة** | Standing photographs in sequences that *develop* (darks first, like a print in developer) as you approach. A pond, a floating sequence, cypresses, wind-blown grass, the rose arch. | Bridge of grasses; the mist thickens |
| **Motion Theater · مسرح الحركة** | Circular black theatre. Light lowers and floor lines wake as you enter. Curved screens play muted previews (max 2 at once) and open into cinema mode with sound. | Portal: burgundy frames light in sequence; fast travel uses an iris |
| **Digital Dimension · البُعد الرقمي** | Suspended browser windows whose long pages scroll for you, sculptural phones, an ivory lattice. | Wire frames materialise into gates |
| **The Unknown · المجهول** | Tile clouds that fly together into the artwork, upside-down architecture, an impossible triangle that closes only from the entrance, fragments that retreat from you, and a hidden door (Easter egg). | Gravity: the staircase assembles from drifting fragments |
| **Observatory · المرصد** | Colonnade above the world, armillary sculpture, About stele, contact terminal, and "Every world begins with an idea. · كل عالم يبدأ بفكرة." | Monumental ascent |

**Exhibition mode:** every district (except the Observatory) has a floor medallion that starts a scroll-driven 3D exhibition. Normalised scroll progress (wheel, touch drag or arrow keys) drives a curated camera path through the installations, and each district has its own motion character.

**Case studies** grow out of the physical artwork (the cover morphs from its on-screen rectangle) and shrink back into it on close. Inside, GSAP ScrollTrigger, scoped to the case-study scroller so it never conflicts with world controls, drives text reveals, image unmasking and parallax. The media flow never crops artwork; the viewer uses contain-fit with zoom and pan.

---

## Project structure

```
src/
  content/           ← EDIT THESE: site.ts, projects.ts, environments.ts, character.ts, types.ts
  i18n/strings.ts    ← every interface string, EN + AR
  state/store.ts     ← Zustand store, explicit modes, persisted preferences
  actions.ts         ← every mode change, cinematic, travel, gallery open/close
  router.ts          ← /{lang}/, /{lang}/world/{env}/, /{lang}/projects/{slug}/, /{lang}/index/, /{lang}/lite/
  input.ts           ← keyboard (mode-gated)
  world/
    World.tsx          Canvas root; districts are code-split chunks
    layout.ts          single source of truth: walkable shapes, obstacles, installation slots, nav nodes
    physics/collision.ts   2D signed-distance collision + ground height
    navigation/waypoints.ts  auto-built waypoint graph + A* + string pulling
    character/         ProceduralCharacter, CharacterController, GLBCharacter (drop-in)
    camera/            CameraRig (the only writer of the camera), rig pose
    cinematics/        IntroDirector, ExhibitionDriver
    interaction/registry.ts  reusable interactable architecture
    environments/      Origin, Bridges, Identity, DesignLab, MemoryGarden, MotionTheater, Digital, Unknown, Observatory
    components/        media planes (colour-exact), canvas typography, extruded wordmarks
    materials/         palette, procedural PBR maps, shared materials
    Atmosphere.tsx     sky shader, fog, sun/hemisphere blending per district, local IBL
    streaming.ts       proximity-based content mounting
    performance/Quality.tsx  LOW / MEDIUM / HIGH / AUTO with adaptive downgrade
  ui/                HUD, IntroOverlay, MapOverlay, Panels, ProjectIndex, CaseStudy, MediaViewer,
                     TourExhibition, MobileControls, Lite
  audio/engine.ts    procedural Web Audio (no third-party sound)
scripts/
  generate-demo-media.mjs  demonstration artwork/videos (Chromium + ffmpeg)
  build-wordmarks.mjs      HarfBuzz-shaped outlines for KHAWLA / خولة → src/assets/wordmarks.json
  prerender.mjs            SEO pages, sitemap, robots, 404
  og-image.mjs             social card
```

### Architecture rules

- **Explicit modes** (`loading, intro, exploration, interaction, cinematic, gallery, map, menu, transition, tour, exhibition`). `controlsFor(mode)` decides which inputs are live, and held keys are dropped on every mode change.
- **One owner per thing.** The `CameraRig` is the only code that writes the THREE camera. Cinematics write `rt.cam.override` and hand back through `releaseCamera()`. `CharacterController` is the only writer of player state.
- **Per-frame state lives outside React** (`world/runtime.ts`), so the render loop never triggers re-renders.

---

## Updating content

### Add a project

1. Put media in `public/media/<your-folder>/`. For each image, provide the full image (≈2000 px long edge, WebP/JPEG) and a **thumb** (≈720 px) used in 3D. Videos: `video.mp4` (H.264), optional `video.webm`, a small muted `preview.mp4` (≈640 px) for in-world screens, and a `poster`.
2. Add an entry to `projects` in `src/content/projects.ts`. Write the full `Project` object (see `types.ts`) instead of using the `demo()` helper:

```ts
{
  id: 'noor-identity', slug: 'noor-identity', status: 'published', demo: false,
  environment: 'identity',                     // which district shows it
  title: { en: 'Noor', ar: 'نور' },
  summary: { en: '…', ar: '…' }, overview: { en: '…', ar: '…' }, concept: { en: '…', ar: '…' },
  discipline: { en: 'Brand Identity', ar: 'هوية بصرية' },
  year: 2026, client: { en: '…', ar: '…' },   // optional — never invent clients
  cover: { type: 'image', src: '/media/noor/01.webp', thumb: '/media/noor/01-thumb.webp', width: 2000, height: 2000,
           alt: { en: 'Noor logotype on ivory', ar: 'شعار نور على خلفية عاجية' } },
  media: [ /* images and videos, same shape; add caption: { en, ar } if wanted */ ],
  links: [{ label: { en: 'Live site', ar: 'الموقع' }, url: 'https://…' }],   // optional
  featured: true,
}
```

The district builds the installation automatically, using its next free slot and its own template (monument, layered archive, photo frames, screen, browser window or mosaic). To pin a position, add `installation: { position: [x, z], rotation }` in the district's local coordinates (+Z points away from the Origin). Each district has 3–6 slots; see `districtLayout()` in `world/layout.ts` to add more.

3. `npm run build`. The project now exists in the world, the index, the map count, the lite page, `/en/projects/<slug>/`, `/ar/projects/<slug>/` and the sitemap.

**Hidden projects:** `hidden: true` keeps a project out of the index until it's discovered. It's still reachable by URL. Never hide important work.

### Replace the demonstration content

Delete the demo entries in `projects.ts` (they use `demo({...})`), delete `public/media/demo/`, and remove the `demo-media.json` import. Set `about.isPlaceholder: false` in `site.ts`.

### About & contact

In `src/content/site.ts`, fill in `about.body`, `disciplines`, `portrait` (optional) and `contact.email / instagram / behance / linkedin / cvUrl / formEndpoint` (e.g. Formspree). Empty channels are simply not shown. Each configured channel also gets a small monolith beside the Observatory terminal.

### Translations

All interface text lives in `src/i18n/strings.ts`, and all content fields are `{ en, ar }`. Arabic text is shaped by the browser everywhere. That includes 3D signage, which is drawn onto canvases, so letters always join correctly. The monumental wordmarks are pre-shaped with HarfBuzz (`node scripts/build-wordmarks.mjs`).

### Environments

`src/content/environments.ts` holds each district's bilingual titles, description, bearing and distance from the Origin, radius, atmosphere (sky, fog, sun, ambient, exposure), ambient-sound character, transition type and visibility. Bridges, gateways, the map, spawn points and camera presets are all derived from these values. A completely *new* district also needs a component in `world/environments/` and a case in `districtLayout()`.

### Character

Set `glbUrl` in `src/content/character.ts` and map the clip names. `GLBCharacter` blends idle/walk/run by speed and matches clip playback rate to ground speed. Draco/Meshopt-compressed GLBs work through drei's `useGLTF`.

---

## Performance design

- **Progressive loading:** each district is a code-split chunk. Its architecture is always present (shared materials). Its gallery content (textures, videos, installations) mounts only when the explorer or the camera comes within range, then stays resident. 3D uses ≤720 px thumbnails; full resolution loads only in the DOM viewer.
- **Quality modes:** LOW (DPR 1, no shadows, no antialias, fewer grass blades), MEDIUM (DPR 1.5, 1024² shadows), HIGH (DPR 2, 2048² soft shadows). AUTO starts from a device heuristic and steps down after ~3 s below 45 fps (and back up when there's headroom).
- **Video:** at most two muted previews play at once. They're chosen by camera alignment and proximity, and everything pauses when the theatre is out of view, a fullscreen view is open, or the tab is hidden.
- **Idle rendering:** the canvas renders on demand while a fullscreen presentation or the loading screen covers it.
- **Colour fidelity:** media planes are unlit with tone mapping off, so artwork shows its exact colours. Full-screen post-processing was left out on purpose because it would tint the work; vignette and grain are light CSS layers.

---

## Testing performed

All tests ran in headless Chromium **with software WebGL (SwiftShader)** inside a cloud container with no GPU. The frame rates measured there (1–15 fps, scaling with pixel count) reflect software rasterisation, **not** real-device performance. A CPU profile showed JavaScript at only a few milliseconds per frame; almost all time was spent in native software rendering. **Real GPU frame rates have not been measured.** Please check on target hardware; the ≥60 fps desktop / ≈30 fps mobile targets are unverified.

Verified in the browser (scripted with Playwright, with screenshots reviewed):

- Opening flow: masked wordmark reveal, Enter / Enter with sound / See the work directly, Skip intro, camera flight → exploration.
- Movement: keyboard walking; joystick on an emulated iPhone 13. **Collision:** walking into the theatre wall slides along its outside; a player placed inside the pool is pushed out; invalid positions recover.
- Point-and-click pathfinding from the Origin to all districts, including the elevated Observatory and The Unknown (< 1 ms per query).
- Fast travel with all three transition styles (cinematic flight, iris portal, gravity fold) to every district.
- Interaction to case study to viewer to Escape to back at the same position and orientation (Identity monument). Cinema mode plays the film with independent audio (theatre screen). Photo inspection (Memory Garden). Mosaic assembly (Unknown). Secret door → hidden project discovered and opened.
- Scroll-driven exhibition (Memory Garden) and guided tour (next / autoplay / explore from here / exit).
- Arabic: `dir="rtl"`, `/ar/…` URLs, Arabic titles, mirrored HUD/panels/map UI, unmirrored world. Language switching keeps position and camera.
- Project index (search, filters, opening from index returns to index). Lite presentation. Production deep link `/ar/projects/<slug>/` (case visible ≈3.6 s in software rendering) → "Enter this world".
- Production build + pre-render: 62 pages with canonical, hreflang, Open Graph, JSON-LD, plus sitemap. TypeScript strict: no errors. No console errors in the tested flows.
- Keyboard: skip link first in tab order, Escape opens the menu with focus inside, Escape closes it.
- Renderer stats (medium quality): 270–460 draw calls, 60k–125k triangles, 51–120 textures as districts stream in, JS heap ≈69 MB.

## Known limitations

- **No real portfolio content, biography or contact details.** Everything shown is demonstration or placeholder material.
- **Real-GPU performance and real phones/tablets are untested** (see above). Draw calls (up to ~460) could be reduced further by merging static architecture.
- No authored 3D assets: the world and character are procedural, art-directed geometry. The GLB character path is implemented but untested because no rigged model was supplied. No Draco/KTX2 assets exist yet (nothing to compress). There's no formal LOD system; streaming and low-poly distant scenery do that job.
- Collision is a custom 2D signed-distance kinematic controller (no Rapier, no jumping). Camera collision tests only registered architectural blockers.
- No bloom or depth-of-field post-processing (left out to keep artwork colours exact).
- Spatial audio uses two positional sources (theatre hum, secret-door shimmer) plus blended ambient beds. All sound is synthesised.
- Localised URLs use a language prefix with shared ASCII slugs. There are no Arabic-script slugs.
- No live iframes of external sites (none were supplied; broken embeds were avoided).
- Formal WCAG 2.2 AA audit and screen-reader passes (VoiceOver/NVDA) have not been run. The interface was built for them: semantic dialogs, focus management, labels, reduced motion, contrast.
