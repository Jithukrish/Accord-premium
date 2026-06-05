# Accord — Super Strong Beer

Marketing website for **Accord** super strong beers, by **Accord Distillers & Brewers
Pvt. Ltd.** Built as a **Next.js 14 + TypeScript + Tailwind CSS** single-page app with
cinematic, scroll-driven motion — 3D product animation, pinned storytelling, a
GSAP-powered horizontal showcase, and Lenis smooth scrolling.

## 🔗 Live site

**https://accord-website.s3.ap-south-1.amazonaws.com/index.html**

> Hosted as a static export on Amazon S3 (`accord-website` bucket, `ap-south-1`).
> Use the HTTPS REST URL above — it works on desktop and mobile. The S3 *website*
> endpoint (`http://accord-website.s3-website.ap-south-1.amazonaws.com`) is HTTP-only
> and will fail on phones that force HTTPS, so prefer the link above.

---

## Quick start

```bash
npm install
npm run dev        # http://localhost:3000
```

```bash
npm run build      # static export → ./out  (self-contained, S3-ready)
```

> ⚠️ Don't run `npm run build` while `npm run dev` is running — it can corrupt
> `.next`. Stop the dev server first.

---

## Tech stack

| Area | Library |
|---|---|
| Framework | **Next.js 14** (App Router) + **TypeScript** |
| Styling | **Tailwind CSS** — design tokens in `app/globals.css`, brand palette in `tailwind.config.ts` |
| Motion | **framer-motion** — 3D tilt, reveals, stagger, count-ups, scroll-linked transforms |
| Scroll | **GSAP** + **ScrollTrigger** (pinned horizontal section) · **Lenis** (smooth inertial scroll) |
| 3D (optional) | **@splinetool/react-spline** — wired, disabled by default |
| Icons | **lucide-react**, **react-icons** |

---

## Page structure (`app/page.tsx`)

| # | Section | File | Highlights |
|---|---|---|---|
| 1 | **Hero** | `components/site/hero.tsx` | 3D tilt bottle, mouse-follow spotlight, scroll-driven **cap-pop**, count-up stats |
| 2 | **Features** | `components/site/features.tsx` | Auto-cycling spotlight panel + pillar grid |
| 3 | **Range** | `components/site/range.tsx` | Expanding interactive bottle selector |
| 4 | **Story** | `components/site/story.tsx` | Animated heading + scroll-drawn timeline |
| 5 | **Pinned Product** | `components/site/pinned-product.tsx` | Pinned 3D storytelling — see below |
| 6 | **Horizontal Showcase** | `components/site/horizontal-showcase.tsx` | GSAP-pinned section; the 4 beers scroll **sideways** |
| 7 | **Beers** | `components/site/beers.tsx` | Swipeable card **carousel** (auto-grows with the product list) |
| — | **Footer** | `components/site/footer.tsx` | GSAP marquee, giant wordmark, back-to-top |

Global: `background.tsx` (parallax shapes), `scroll-progress.tsx`, `age-gate.tsx`,
`contact.tsx` (modal), `nav-header.tsx`, `smooth-scroll.tsx` (Lenis + GSAP bridge).

Brand content & product data live in **`components/site/data.ts`**.

---

## The cinematic effects

The **Pinned Product** section (`components/site/pinned-product.tsx`) layers 12
scroll/interaction effects around a pinned bottle:

- ✓ **3D bottle rotation** (scroll + mouse, `preserve-3d`)
- ✓ **Pinned product storytelling** (sticky bottle, crossfading chapters)
- ✓ **Floating barley particles** (`BarleyField`)
- ✓ **Brewery smoke** (`BrewerySmoke`)
- ✓ **Glass reflections** (mouse-tracked sheen, masked to the bottle)
- ✓ **Liquid fill animation** (scroll-driven, masked to the glass)
- ✓ **Mouse-follow effects** (bottle tilt + particle/smoke parallax)
- ✓ **Cinematic camera movement** (scene scale/drift across scroll)
- ✓ **Horizontal scroll section** (GSAP ScrollTrigger pin → sideways panels)
- ✓ **Parallax background** (`background.tsx`)
- ✓ **GSAP ScrollTrigger** (`smooth-scroll.tsx`, `horizontal-showcase.tsx`)
- ✓ **Lenis smooth scrolling** (global, bridged to ScrollTrigger + smooth anchors)

Effect overlays (liquid fill, sheen) are clipped to the bottle's real silhouette via a
CSS mask (`BOTTLE_MASK`) built from the PNG's own alpha, so they never show as a
rectangular "cut".

### Hero cap-pop

The bottle PNG is a single flat image, so the crown cap is split from the glass with a
measured `CAP_SPLIT` (% from the top, found by colour-sampling the metal/glass
boundary). The cap layer then lifts straight up — on **scroll** in the hero, on
**scroll** in the pinned section.

### Optional Spline 3D

A Spline scene is fully wired but disabled by default (`ENABLE_SPLINE` in `hero.tsx`).
Set it to `true` and provide a scene URL from spline.design to render it behind the hero.

---

## Deployment (Amazon S3 static hosting)

The project is a static export (`next.config.mjs`: `output: "export"`,
`trailingSlash: true`, `images.unoptimized`), producing a self-contained `out/` folder.

```bash
npm run build                                   # generates ./out
aws s3 sync out/ s3://accord-website/ --delete  # publish (overwrites stale files)
```

Bucket requirements (already configured):

- **Block all public access:** Off
- **Bucket policy:** public `s3:GetObject` on `arn:aws:s3:::accord-website/*`
- **Static website hosting:** Enabled (index document `index.html`)

> For a clean HTTPS root URL (`https://…/`) and a custom domain, put **CloudFront** in
> front of the bucket — S3 website endpoints are HTTP-only.

---

## Environment / preview flags

| Flag | Effect |
|---|---|
| `NEXT_PUBLIC_NOANIM=1` | Renders reveal/scroll content immediately; pinned/horizontal sections fall back to static layouts (for screenshots / reduced-motion) |
| `NEXT_PUBLIC_NOAGE=1` | Bypasses the age gate |

Both are dev/preview helpers and are off in production. The site also honours the OS
**`prefers-reduced-motion`** setting (Lenis and GSAP pinning are skipped).

---

## Project layout

```
app/                  App Router (layout, page, globals.css)
components/
  site/               Page sections + data.ts
  ui/                 Reusable motion/interaction primitives
public/images/        Bottle cut-outs + logo (transparent PNGs)
legacy-static/        Previous static HTML/CSS/JS version (reference)
out/                  Build output (static export) — generated, deploy this
```

---

## Notes

- Bottle images in `public/images/` are transparent cut-outs.
- An **age gate** (legal drinking age) shows on first visit, remembered per session.
- Contact email and Legal/Privacy/Cookie links are **placeholders** — replace before launch.
