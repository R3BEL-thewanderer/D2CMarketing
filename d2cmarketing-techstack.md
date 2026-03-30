# Tech Stack Document
## D2Cmarketing — Digital Media Marketing Website

**Version:** 1.0 | **Date:** March 31, 2026

---

## 1. Architecture Overview

```
Static HTML/CSS/JS Site (JAMstack)
├── Frontend: Vanilla HTML5 + CSS3 + ES6 Modules
├── 3D Layer: Three.js (WebGL)
├── Animations: CSS Scroll-Driven Animations + GSAP (scroll triggers)
├── Fonts: Fontshare (Cabinet Grotesk + Satoshi)
├── Icons: Lucide Icons
├── Forms: Formspree (serverless form handling)
├── Analytics: Google Analytics 4 + Google Tag Manager
├── Hosting: Netlify / Vercel (recommended)
└── Schema: JSON-LD (Organization, FAQ, Article, Review)
```

---

## 2. Core Technologies

### Frontend Stack

| Technology | Version | Role | CDN / Source |
|-----------|---------|------|-------------|
| HTML5 | — | Semantic page structure | Native |
| CSS3 | — | Styling, animations, responsive | Native |
| JavaScript (ES6+) | — | Interactivity, DOM manipulation | Native |
| CSS Scroll-Driven Animations | — | Scroll reveals, parallax | Native (Chrome 115+) |
| CSS Custom Properties | — | Design token system | Native |

### 3D & Animation

| Library | Version | Role | CDN |
|---------|---------|------|-----|
| **Three.js** | 0.183.0 | WebGL 3D hero, particle systems, wave meshes | `cdn.jsdelivr.net/npm/three@0.183.0` |
| **GSAP** | 3.12.x | ScrollTrigger, timeline animations, counter effects | `cdn.jsdelivr.net/npm/gsap@3.12.2` |
| **GSAP ScrollTrigger** | 3.12.x | Scroll-linked Three.js rotations and transitions | Bundled with GSAP |

```html
<!-- Three.js ES Module import map -->
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.183.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.183.0/examples/jsm/"
  }
}
</script>

<!-- GSAP + ScrollTrigger -->
<script src="https://cdn.jsdelivr.net/npm/gsap@3.12.2/dist/gsap.min.js" defer></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.12.2/dist/ScrollTrigger.min.js" defer></script>
```

---

## 3. Three.js Implementation Plan

### 3.1 Hero Section — Particle Network Sphere
```
Geometry:    BufferGeometry with ~2,000 random sphere-surface points
Material:    PointsMaterial — small white/cyan dots
Animation:   Continuous slow rotation on Y-axis (clock.getDelta)
Interactivity: Mouse parallax — scene tilts slightly following cursor
Scroll effect: Particle sphere scales down + fades as user scrolls past hero
Performance: PixelRatio capped at min(devicePixelRatio, 2)
             requestAnimationFrame loop
             Disposed on scroll past 200vh
```

### 3.2 Services Section — Floating 3D Shape
```
Geometry:    IcosahedronGeometry (wireframe)
Material:    MeshBasicMaterial wireframe — cyan/teal color
Animation:   Rotation speed and Y-position driven by GSAP ScrollTrigger
             Faster scroll = faster rotation
Placement:   Absolute positioned canvas overlay, right side of section
```

### 3.3 CTA Section — Wave Mesh Background
```
Geometry:    PlaneGeometry(20, 20, 64, 64) — high-segment grid
Material:    MeshBasicMaterial wireframe, low opacity (0.15)
Animation:   Vertex shader-like displacement via JS: 
             vertices[i].z = Math.sin(x * frequency + time) * amplitude
             Smooth wave motion using Date.now()
Color:       Teal/cyan accent color matching brand
```

### 3.4 Card 3D Tilt (CSS + JS, no Three.js)
```javascript
// Pure CSS perspective + JS mouse tracking
card.addEventListener('mousemove', (e) => {
  const rect = card.getBoundingClientRect();
  const x = (e.clientX - rect.left) / rect.width - 0.5;
  const y = (e.clientY - rect.top) / rect.height - 0.5;
  card.style.transform = `
    perspective(800px) 
    rotateX(${-y * 12}deg) 
    rotateY(${x * 12}deg) 
    translateZ(10px)
  `;
});
```

---

## 4. Design System

### Typography
| Role | Font | Source | Weights |
|------|------|--------|---------|
| Display / Headings | Cabinet Grotesk | Fontshare | 500, 700, 800 |
| Body / UI | Satoshi | Fontshare | 400, 500, 700 |

```html
<link href="https://api.fontshare.com/v2/css?f[]=cabinet-grotesk@500,700,800&f[]=satoshi@400,500,700&display=swap" rel="stylesheet">
```

### Color Palette
```css
:root {
  /* Brand — Dark-first palette */
  --color-bg:           #0a0b0f;
  --color-surface:      #111218;
  --color-surface-2:    #181a22;
  --color-border:       rgba(255,255,255,0.08);
  
  --color-text:         #e8e9f0;
  --color-text-muted:   #888a9a;
  --color-text-faint:   #3d3f4f;
  
  /* Primary accent — Electric Cyan */
  --color-primary:      #00d4ff;
  --color-primary-dim:  rgba(0, 212, 255, 0.15);
  
  /* Secondary — Teal */
  --color-secondary:    #0f9a8e;
  
  /* Gradient */
  --gradient-brand: linear-gradient(135deg, #00d4ff 0%, #0f9a8e 100%);
}
```

### Icons
```html
<!-- Lucide Icons -->
<script src="https://unpkg.com/lucide@latest" defer></script>
<script>lucide.createIcons();</script>
<!-- Usage: <i data-lucide="trending-up"></i> -->
```

---

## 5. SEO & Structured Data

### Meta Tags (per page)
```html
<meta name="description" content="...">
<meta property="og:title" content="...">
<meta property="og:description" content="...">
<meta property="og:image" content="...">
<meta name="twitter:card" content="summary_large_image">
<link rel="canonical" href="...">
```

### Schema Markup (JSON-LD)
```json
{
  "@context": "https://schema.org",
  "@type": "MarketingAgency",
  "name": "D2Cmarketing",
  "url": "https://d2cmarketing.com",
  "description": "Full-service digital media marketing agency",
  "serviceType": ["SEO", "PPC", "Social Media Marketing", "Web Development"],
  "areaServed": "IN",
  "@id": "https://d2cmarketing.com/#organization"
}
```

### Schema Types Required
| Schema | Pages |
|--------|-------|
| Organization | All pages |
| LocalBusiness | Homepage, Contact |
| Article | All knowledge/blog pages |
| FAQPage | Homepage FAQ, all service pages |
| Review | Testimonials section |
| BreadcrumbList | All inner pages |

---

## 6. Performance Stack

| Technique | Implementation |
|----------|---------------|
| Image format | WebP with `<picture>` fallback |
| Lazy loading | `loading="lazy"` + IntersectionObserver |
| Font loading | `font-display: swap`, preconnect |
| Three.js lazy load | Load canvas only when IntersectionObserver fires |
| JS splitting | Inline critical JS, defer all Three.js modules |
| CSS containment | `content-visibility: auto` on below-fold sections |
| PixelRatio cap | `renderer.setPixelRatio(Math.min(devicePixelRatio, 2))` |

---

## 7. Forms & Backend

| Service | Role | Free Tier |
|---------|------|-----------|
| **Formspree** | Contact form, audit requests | 50 submissions/month |
| **Netlify Forms** | Alternative (if hosted on Netlify) | 100 submissions/month |
| **Google Tag Manager** | All tracking events | Free |
| **Google Analytics 4** | Traffic, conversions, funnels | Free |

---

## 8. Hosting & Deployment

### Recommended: Netlify
```yaml
# netlify.toml
[build]
  publish = "/"

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-XSS-Protection = "1; mode=block"
    Content-Security-Policy = "default-src 'self' cdn.jsdelivr.net fonts.googleapis.com"
    Cache-Control = "public, max-age=31536000, immutable"
```

### Alternative: Vercel
- Zero-config deployment from Git
- Automatic HTTPS
- Edge network CDN (global)
- Analytics integration

---

## 9. Development Workflow

```
project/
├── d2cmarketing.html         ← Main site (single-file, self-contained)
├── assets/
│   ├── images/               ← WebP optimized images
│   └── favicon.svg           ← SVG favicon
├── netlify.toml              ← Deployment config
└── README.md                 ← Setup instructions
```

### Browser Support Matrix
| Browser | Min Version | Notes |
|---------|------------|-------|
| Chrome | 115+ | Full support incl. scroll-driven animations |
| Firefox | 100+ | GSAP fallback for scroll animations |
| Safari | 16+ | WebGL supported, scroll-driven via JS fallback |
| Edge | 115+ | Same as Chrome |
| Mobile Chrome | 115+ | Three.js lazy-loaded, reduced particles |
| Mobile Safari | 16+ | Reduced motion respected |

---

## 10. Third-Party Integrations (Phase 2)

| Tool | Purpose |
|------|---------|
| HubSpot / Zoho CRM | Lead pipeline management |
| WhatsApp Business API | Click-to-chat button |
| Hotjar | Heatmaps, session recordings |
| SEMrush API | Live SEO data widgets |
| Calendly | Book a free audit call |

