# Design System — Icónico

> Specialty Coffee, Made Simple

**Generated:** 2026-06-22 · **Source:** Brand Identity + UI UX Pro Max

---

## Brand Identity

- **Name:** Icónico
- **Positioning:** Specialty Coffee, Made Simple
- **Personality:** Approachable, Honest, Minimalist, Accessible Premium, Natural, Trustworthy
- **Visual Keywords:** Quiet Premium, Scandinavian, Japanese Minimalism, Natural Materials, Editorial Design, Warm Neutral Palette, Thoughtful Simplicity
- **Design Principles:** Generous whitespace, clear hierarchy, less is more, editorial over commercial

---

## Color Palette

| Role | Hex | CSS Variable | Usage | Distribution |
|------|-----|-------------|-------|-------------|
| Primary Background | `#F3EEE6` | `--color-cream` | Main backgrounds, web, labels | 80% |
| Secondary Background | `#E4D8C8` | `--color-sand` | Secondary backgrounds, soft borders, support | — |
| Primary Text | `#1F1F1D` | `--color-charcoal` | Logotype, body text, max hierarchy | — |
| Premium Accent | `#1F2B38` | `--color-navy` | Premium accents, dividers, featured elements | 10% |
| Sensory Icons | `#4A3525` | `--color-coffee` | Iconography, sensory details, coffee | 5% |
| Natural Details | `#6B5E4A` | `--color-sage` | Secondary details, natural accents, sustainability | 5% |

## Typography

- **Heading Font:** Playfair Display (serif, editorial, elegant)
- **Body Font:** Inter (sans, clean, functional)
- **Mood:** Elegant, luxurious, editorial, timeless, premium yet approachable
- **CSS Import:** `@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:wght@400;500;600;700&display=swap');`

---

## Style Guidelines

**Style:** Exaggerated Minimalism
- Oversized typography, high contrast, massive whitespace, statement design
- Bold minimalism with editorial touch

**Pattern:** Minimal Single Column
- Single CTA focus, large typography, lots of whitespace, no nav clutter, mobile-first
- CTA centered, large button

**Key Effects:**
- `font-size: clamp(3rem, 10vw, 12rem)` for hero
- `font-weight: 700-900` for headings
- `letter-spacing: -0.05em` for display text
- Massive whitespace between sections
- Smooth transitions (200-300ms)
- Subtle hover states

---

## Anti-Patterns (Do NOT Use)

- ❌ Emojis as icons — Use SVG (Lucide)
- ❌ Missing cursor:pointer on clickable elements
- ❌ Layout-shifting hovers
- ❌ Low contrast text (< 4.5:1 ratio)
- ❌ Instant state changes (always transition 150-300ms)
- ❌ Invisible focus states
- ❌ Dark mode (brand is light-only, except shop experto mode)
- ❌ AI purple/pink gradients
- ❌ Generic design, no atmosphere
- ❌ Bright neon colors
- ❌ Harsh animations
- ❌ Non-English text (UI copy in English only)

---

## Pre-Delivery Checklist

- [ ] No emojis as icons
- [ ] All icons from Lucide
- [ ] cursor-pointer on all clickable elements
- [ ] Hover states with smooth transitions (150-300ms)
- [ ] Light mode: text contrast 4.5:1 minimum
- [ ] Focus states visible for keyboard navigation
- [ ] prefers-reduced-motion respected
- [ ] Responsive: 375px, 768px, 1024px, 1440px
- [ ] No horizontal scroll on mobile
- [ ] Intersection Observer-based animations only
- [ ] All UI copy in English
