# UI Brief — D2Cmarketing Website
## Design Intent & Interaction Specification

**Version:** 1.0 | **Date:** March 31, 2026  
**Purpose:** This document describes the *experience* of the website — what it should feel like, how it should move, and what kind of interactions a visitor encounters. No color or font decisions are made here.

---

## 1. Overall Website Personality

The website should feel like a **living, breathing digital product** — not a static brochure. Every section should have motion purpose. When a user lands on the page, they should immediately sense depth, energy, and technical sophistication.

Think of it like this: the website itself is the portfolio. If a digital marketing agency's own site is flat and lifeless, why would anyone trust them to make *their* brand exciting online?

The experience should feel:
- **Immersive** — 3D elements exist throughout, not just in the hero
- **Confident** — motion is intentional, not decorative noise
- **Fast** — animations never slow the user down; they reward attention
- **Layered** — the page has visual depth; things exist on different Z-planes

---

## 2. Hero Section — First Impression

### What the User Sees
A full-viewport opening section. Behind the headline text, there is a **live 3D particle sphere** rendered in WebGL via Three.js. The sphere is made of ~2,000 small dots arranged on the surface of a sphere, connected by faint lines — like a network or constellation.

### How It Moves
- The sphere **rotates continuously and slowly** on its own
- As the user moves their mouse across the screen, the sphere **tilts and follows** — a subtle parallax where the sphere leans slightly in the direction of the cursor
- As the user **scrolls down**, the sphere gradually **shrinks and fades out** — it doesn't snap off, it gracefully exits

### What This Communicates
The network sphere metaphor represents connectivity, digital intelligence, and scale — appropriate for a marketing agency that connects brands to audiences.

---

## 3. Navigation Behavior

- On page load, the nav is **transparent**, floating over the hero content
- As soon as the user scrolls **more than 60px**, the navigation **transitions smoothly** — it gains a frosted glass background (`backdrop-filter: blur`) and a subtle border appears at the bottom
- The nav **compresses slightly** in height on scroll — it doesn't disappear but becomes more compact
- On mobile, tapping the hamburger opens a **full-screen overlay menu** that slides in; the entire background page dims beneath it

---

## 4. Scroll Behavior — Global Rules

Every section that enters the viewport should feel like it's being **revealed**, not just loaded. The scroll behavior throughout the page follows these rules:

### Reveal Animation Pattern
- Elements **fade in** as they scroll into view using `IntersectionObserver`
- Text blocks and cards use a **clip-path reveal** — content is masked and unmasks upward as it enters the viewport (like a curtain lifting)
- Staggered timing on card grids — cards reveal one after another with a slight delay, not all at once
- No element "flies in" from far off screen — movement is tight and purposeful (max 20px shift)

### Scroll-Linked 3D (Services Section)
In the services section, there is a **wireframe 3D icosahedron** (a multi-faceted geometric shape, like a geodesic sphere) positioned to the right side of the content. As the user scrolls through this section:
- The shape **rotates faster** the quicker the user scrolls
- It **slows down** when the user stops scrolling
- This creates a direct physical connection between the user's scroll gesture and the 3D object's behavior

---

## 5. Service Cards — 3D Tilt Interaction

Each service card (SEO, PPC, Social Media, Web Dev) responds to mouse hover with a **real-time 3D perspective tilt**:

### The Effect
- When the user moves their cursor over a card, the card **tilts in 3D space** — the side closest to the cursor lifts toward the viewer
- The tilt follows the cursor position precisely (left edge of cursor = card tilts left-up, etc.)
- A subtle **radial glow** appears on the card surface, centered on where the cursor is — like a light source following the mouse
- When the cursor leaves, the card **springs back** to flat with a smooth ease

### Why This Matters
This is not a visual gimmick — it gives tactile feedback. The user feels like they are physically touching and picking up the card. It makes the services feel premium and interactive.

---

## 6. Statistics Counter Section

Between the hero and services, a bar shows key agency stats (clients, campaigns, ROI, years). When this bar **scrolls into the viewport**:
- All numbers **count up from zero** to their final value simultaneously
- The counting uses an **ease-out curve** — it starts fast and slows as it reaches the final number
- This draws the eye and makes the numbers feel earned, not just placed

---

## 7. CTA Section — 3D Wave Background

The main call-to-action section (where users enter their email for a free audit) has a **full-section Three.js wave mesh** as its background:

### What It Looks Like
A wireframe grid plane that is **alive** — its vertices constantly shift up and down in a smooth wave pattern, like a digital ocean or a sound wave visualization. The mesh is rendered at low opacity so the CTA content above it remains readable.

### How It Moves
- The wave is generated mathematically using sine/cosine functions applied to each vertex of a high-resolution grid
- The motion is **continuous and looping** — it never stops, never snaps
- The wave speed is gentle and calming — not urgent or distracting

### What This Communicates
Motion and flow — the brand is always in motion, always adapting. The wave also subconsciously signals "signal" and "frequency" — appropriate for a digital marketing brand.

---

## 8. Section Transitions

- Sections don't have hard horizontal dividers or lines between them
- Instead, they use **background shifts** (slightly different surface shades) and **spacing** to separate content
- The eye moves naturally from one section to the next without a visual "wall"

---

## 9. Testimonials — Auto-Scroll Carousel

The testimonials section is a **horizontal scroll strip**:
- Cards extend beyond the visible viewport on both sides
- Users can **drag/swipe** horizontally to browse (touch-friendly)
- On desktop, it also auto-scrolls slowly on its own
- `scroll-snap` ensures cards lock cleanly when the user stops dragging

---

## 10. FAQ — Accordion with Motion

Questions expand and collapse with a **smooth height animation** — the answer content doesn't snap open, it grows from zero height to full height with a spring-like easing. The `+` icon rotates `45°` to become an `×` when the item is open.

---

## 11. Footer Entrance

When the user reaches the footer:
- It does **not** animate dramatically — it's a utility area
- However, the social links and nav links have **underline slide-in** hover effects (a line sweeps from left to right under the link on hover)

---

## 12. Performance Contract for Motion

Even though the site is heavily animated, these rules ensure it never feels slow:

| Rule | How |
|------|-----|
| 3D canvases only load when visible | `IntersectionObserver` lazy-loads each canvas |
| WebGL pixel ratio is capped | `Math.min(devicePixelRatio, 2)` — no 4K renders |
| Hero canvas unloads after scroll | Pauses animation loop when scrolled past |
| Users with motion sensitivity | All animations respect `prefers-reduced-motion` |
| Mobile gets lighter 3D | Fewer particles, simpler geometry on small screens |

---

## 13. What This Website is NOT

To be absolutely clear about the design intent, here is what should be avoided:

- ❌ **Not a flat, static brochure site** — every major section has something alive in it
- ❌ **Not an animation demo reel** — motion supports content, never competes with it
- ❌ **Not overloaded with effects** — three focused Three.js zones (hero, services, CTA); everything else uses CSS-native animation
- ❌ **Not a generic SaaS template** — no identical 3-column icon-grid layouts, no floating blobs, no gradient buttons
- ❌ **Not heavy or slow** — all 3D is lazy-loaded, hardware-accelerated, and respectful of device limits

---

## 14. The One-Line Experience Goal

> A visitor should finish scrolling the homepage and think: *"If this is what they do for themselves, imagine what they'll do for my brand."*

