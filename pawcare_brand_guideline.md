# PÄW CARE — Complete Brand Guideline
**Version 1.0 · 2025**
*"Science for Feline Serenity"*

> **How to use this document:** This is your single source of truth for all PÄW CARE design and marketing work. Every hex code, font size, component spec, and copy rule lives here. Before building any landing page, email, ad, or social graphic — open this file first.

---

## TABLE OF CONTENTS

1. [Brand Identity & Positioning](#1-brand-identity--positioning)
2. [Logo System](#2-logo-system)
3. [Color Palette](#3-color-palette)
4. [Typography System](#4-typography-system)
5. [Iconography System](#5-iconography-system)
6. [Component Library](#6-component-library)
7. [Background Patterns & Texture](#7-background-patterns--texture)
8. [Photography Style](#8-photography-style)
9. [Email Design System](#9-email-design-system)

---

## 1. BRAND IDENTITY & POSITIONING

### Brand Name
**PÄW CARE** — the Ä umlaut is a core brand signature. Always render it exactly. Never simplify to "PAW CARE."

### Brand Archetype
**"The Compassionate Expert"**

The brand speaks with the authority of a veterinarian and the warmth of a devoted cat parent. Never clinical-cold. Never gushy-warm. Both at once.

### Tagline
> *Science for Feline Serenity*

Reinforces the connection between clinical effectiveness and emotional peace of mind.

### Brand Voice Pillars
- **Authoritative but never cold** — we cite science, not feelings
- **Reassuring but never condescending** — we respect the owner's intelligence
- **Simple language, simple science** — explain what things do, not how they work at a molecular level. If a 12-year-old couldn't follow it, rewrite it.

### Sample Brand Voice Copy
*"It's not just a diffuser — it's a silent signal to your feline family that they are home, safe, and protected."*

---

## 2. LOGO SYSTEM

### Primary Logo Construction
- **Wordmark:** "PÄW CARE" in Lora Bold serif — clean, authoritative
- **Icon:** a navy square with a white heart-paw icon inside the square, which combines a minimalist cat paw print with a heart shape.
- **Lockup:** Icon above, wordmark below, centered alignment

### Clear Space Rule
Minimum clear space = **1× the height of the "P"** on all four sides. Never crowd the logo.

### Logo Variations

| Variant | Foreground | Background | Use Case |
|---------|-----------|------------|----------|
| Primary | Deep Navy `#1B2A4A` | Pure White `#FFFFFF` | Website, packaging, docs |
| Reversed | Pure White `#FFFFFF` | Deep Navy `#1B2A4A` | Dark backgrounds, email header |
| Monochrome | All Deep Navy | Transparent | Single-color print |
| Compact/Submark | Icon only (paw+heart) | Any approved bg | Favicon, app icon, small placements |

### Logo Don'ts
- Do NOT stretch or compress the logo
- Do NOT change the Ä to a regular A
- Do NOT use on busy photographic backgrounds without a backing card
- Do NOT apply drop shadows, gradients, or glow effects
- Do NOT use Gold as the logo color — Gold is an accent, not a logo color
- Do NOT recreate the logo in any other typeface

---

## 3. COLOR PALETTE

### Primary Colors

| Swatch Name | Hex | RGB | Role |
|-------------|-----|-----|------|
| Deep Authority Navy | `#1B2A4A` | 27, 42, 74 | Primary brand color. Headlines, logo, CTA buttons, card borders, nav, email header |
| Sunlit Serenity Gold | `#F5C842` | 245, 200, 66 | Accent only. Button hover, icon fills, decorative underlines, callout labels, badge text |
| Oatmeal Comfort | `#F5F0E8` | 245, 240, 232 | Page background, email outer canvas, section backgrounds |
| Pure Traceability White | `#FFFFFF` | 255, 255, 255 | Content surfaces, cards, modal backgrounds |

### Secondary Colors

| Swatch Name | Hex | RGB | Role |
|-------------|-----|-----|------|
| Warm Mist Gray | `#8A8A8A` | 138, 138, 138 | Body copy, secondary labels, dividers, placeholder text |
| Border Warm | `#E2D9CE` | 226, 217, 206 | Card borders, table dividers, horizontal rules |

### Color Pairing Rules
- **Navy + Gold** → Primary CTA combination (navy button, gold icon or arrow)
- **Oatmeal + Navy** → Default page layout
- **White + Navy** → Product cards, email content blocks
- **Navy bg + White text + Gold CTA button** → Final CTA sections (high-contrast close)
- **Never** pair Gold text on White — insufficient contrast
- **Never** use saturated gradients — only approved: Oatmeal `#F5F0E8` → White `#FFFFFF`, top-to-bottom
- Maintain WCAG AA contrast for all text/background combinations

### CSS Variables (copy into any codebase)
```css
:root {
  --color-navy:   #1B2A4A;
  --color-gold:   #F5C842;
  --color-oat:    #F5F0E8;
  --color-white:  #FFFFFF;
  --color-gray:   #8A8A8A;
  --color-border: #E2D9CE;
}
```

---

## 4. TYPOGRAPHY SYSTEM

### Font Stack
```
Headlines:  Lora Bold (Google Fonts)
Body/UI:    Inter (Google Fonts)
```

Google Fonts import:
```html
<link href="https://fonts.googleapis.com/css2?family=Lora:wght@700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

---

### Font 1 — Lora (Serif) — Headlines & Brand Voice

**Weights used:** Bold (700) only — never use Lora Regular or Lora Italic for headlines (Italic allowed for pull quotes only)

| Level | Size | Weight | Line Height | Letter Spacing | Use Case |
|-------|------|--------|-------------|----------------|----------|
| H1 | 48px / 3rem | 700 | 1.15 | −0.5px | Hero headlines, above-fold landing page |
| H2 | 36px / 2.25rem | 700 | 1.2 | −0.3px | Section headers |
| H3 | 24px / 1.5rem | 700 | 1.3 | 0 | Card titles, email section openers |
| Pull Quote | 28px / 1.75rem | 700 italic | 1.4 | 0 | Testimonials, brand voice callouts |
| Email H1 | 42px | 700 | 1.15 | −0.5px | Email hero block |
| Email H2 | 32px | 700 | 1.2 | −0.3px | Email section headers |

**Lora Rules:**
- Never set Lora below 20px — it loses legibility
- Lora = brand voice and authority. Use it for *what* the brand believes
- Never mix Lora and Inter within one sentence

---

### Font 2 — Inter (Sans-Serif) — Body, UI, Data

**Weights used:** Regular (400), Medium (500), SemiBold (600)

| Level | Size | Weight | Line Height | Letter Spacing | Use Case |
|-------|------|--------|-------------|----------------|----------|
| Body Large | 18px / 1.125rem | 400 | 1.7 | 0 | Landing page body paragraphs |
| Body | 16px / 1rem | 400 | 1.7 | 0 | Email body, product descriptions |
| Body Small | 14px / 0.875rem | 400 | 1.6 | 0 | Captions, footnotes, ingredient labels |
| Label / Eyebrow | 12px / 0.75rem | 600 | 1.4 | +2px | Uppercase section labels, eyebrow text |
| Badge | 13px / 0.8125rem | 600 | 1.4 | +0.5px | Tags, badges, table headers |
| Button | 15px / 0.9375rem | 600 | 1 | +0.3px | CTA button text |
| Nav | 15px / 0.9375rem | 500 | 1 | 0 | Navigation links |

**Inter Rules:**
- Inter = information delivery. Use it for *how* the brand explains
- Maximum line length: 680px / ~75 characters for body copy
- Eyebrow/label text: always uppercase, Inter 12px, letter-spacing +2px, color Gold `#F5C842`

---

## 5. ICONOGRAPHY SYSTEM

### Icon Style Specification
- **Style:** Minimalist line-art with rounded stroke ends
- **CSS:** `stroke-linecap: round; stroke-linejoin: round`
- **Stroke weight:** 1.8px
- **Grid size:** 24×24px (scale to 48px for feature icons in "How It Works" cards)
- **Color — default:** Deep Navy `#1B2A4A`
- **Color — accent/active:** Sunlit Gold `#F5C842` fill + Navy stroke
- **Color — on dark backgrounds:** White stroke

### Core Icon Set (8 icons)

| # | Icon Name | Visual Description | Label |
|---|-----------|-------------------|-------|
| 1 | Pheromone Molecule | 3 circles connected by lines, abstract molecule | "Synthetic F3 Pheromone" |
| 2 | Calm Cat | Simplified cat silhouette, closed eyes, relaxed tail curl | "Promotes Calm" |
| 3 | 60-Day Clock | Circle clock face with "60" centered inside | "60-Day Duration" |
| 4 | Safe Space / Home | Minimalist house outline with a small heart inside | "Creates Safe Territory" |
| 5 | Vet Checkmark Seal | Circular seal with checkmark + small "+" cross | "Vet-Recommended" |
| 6 | Ingredient Leaf | Single organic leaf with center vein | "Natural Ingredients" |
| 7 | Diffuser Plug | Simplified plug shape | "Plug-In Formula" |
| 8 | Shield with Paw | Shield outline, paw print centered inside | "Trusted Protection" |

### Icon Usage Rules
- Always pair icons with a label (Inter 13px, color matches icon)
- Never use icons at below 16px — they lose legibility
- In "How It Works" cards: use 48px icon + Lora H3 title + Inter body
- In trust bars / email footers: use 24px icon + Inter 13px label beside it
- In badges/inline: use 16px icon + Inter 13px label

---

## 6. COMPONENT LIBRARY

### 6A. Cards

#### Product Card
```
Background:     #FFFFFF
Border:         1px solid #E2D9CE
Border-radius:  16px
Padding:        24px
Shadow:         0px 4px 16px rgba(27, 42, 74, 0.08)
Image area:     240px height, object-fit: contain, bg: #F5F0E8
Title:          Lora 24px/700, #1B2A4A
Description:    Inter 16px/400, #8A8A8A, line-height 1.7
Price:          Inter 20px/600, #1B2A4A
CTA:            Full-width Primary Button (see Button spec)
```

#### Ingredient Traceability Card
*Use adjacent to "Buy Now" CTA — converts skeptical new owners*
```
Shell:          Same as Product Card
Ingredient:     Inter 15px/600, #1B2A4A
Benefit label:  Inter 13px/400, #F5C842
Icon:           24px, Navy line-art
Row dividers:   1px solid #F0EBE3
Columns:        INGREDIENT | PURPOSE | ORIGIN
```

#### Pull Quote / Callout Card
```
Background:     #1B2A4A (Deep Navy)
Text:           Lora 28px italic, #FFFFFF
Accent bar:     3px left border, #F5C842
Border-radius:  12px
Padding:        28px 32px
```

#### Testimonial Card
```
Background:     #FFFFFF
Border:         1px solid #E2D9CE
Border-radius:  16px
Padding:        28px
Stars:          ★★★★★, 14px, #F5C842
Quote:          Inter 16px/400, #1B2A4A, italic, line-height 1.7
Name:           Inter 14px/600, #1B2A4A
Cat detail:     Inter 13px/400, #8A8A8A
```

---

### 6B. Buttons

#### Primary CTA Button
```
Background:      #1B2A4A (Deep Navy)
Text:            Inter 15px/600, #FFFFFF, letter-spacing +0.3px
Height:          48px
Border-radius:   12px (never sharp corners)
Padding:         0 32px
Hover:           background → #253A63 (10% lighter navy)
Optional icon:   Gold arrow → 16px, right-aligned inside button
```

#### Secondary CTA Button
```
Background:      transparent
Border:          2px solid #1B2A4A
Text:            Inter 15px/600, #1B2A4A
Height:          48px
Border-radius:   12px
Hover:           background fills with #F5F0E8 (Oatmeal)
```

#### Ghost / Tertiary
```
Background:      none
Border:          none
Text:            Inter 14px/600, #F5C842, underline
Use for:         "Learn more", inline links, secondary actions
```

---

### 6C. Badges & Tags
```
Background:      #FEF3C7 (Gold tint)
Text:            Inter 13px/600, uppercase, letter-spacing +0.5px
Text color:      #92660A (Dark Gold — never plain black on Gold bg)
Border-radius:   6px
Padding:         4px 10px
Examples:        "VET-APPROVED" · "30-DAY SUPPLY" · "CLINICALLY TESTED"
```

---

### 6D. Input Fields
```
Height:          48px
Border:          1.5px solid #D1C9BD
Border-radius:   10px
Focus state:     border → #1B2A4A, no box-shadow
Placeholder:     Inter 16px/400, #8A8A8A
Label:           Inter 13px/600, #1B2A4A, 6px above input
```

---

### 6E. Navigation
```
Height:          72px
Background:      #FFFFFF
Bottom border:   1px solid #E2D9CE
Shadow:          0 2px 12px rgba(27,42,74,0.06)
Logo:            Left — Lora Bold 20px, #1B2A4A
Nav links:       Inter 14px/500, #1B2A4A, spaced 32px apart
CTA button:      Right — Primary button, 36px height, 16px border-radius
```

---

### 6F. Trust Bar (Dark)
```
Background:      #1B2A4A
Height:          72px
Items:           4 items, centered, separated by 1px rgba(255,255,255,0.2) dividers
Icon:            16px, White line-art
Text:            Inter 14px, White
Example items:   "10,000+ Cat Parents" · "Vet-Recommended" · "30-Day Calm" · "Ships in 24 Hours"
```

---

### 6G. Section Eyebrow Labels
```
Font:            Inter 12px/600, uppercase
Letter-spacing:  +2px
Color:           #F5C842 (Gold)
Margin-bottom:   12px before H2
Example:         "HOW IT WORKS" · "FULL TRANSPARENCY" · "REAL RESULTS"
```

---

## 7. BACKGROUND PATTERNS & TEXTURE

### Approved Patterns

**Pattern 1 — Paw Print Scatter**
- Semi-transparent paw prints at opacity 0.04, Navy on Oatmeal background
- Use: section dividers, email header backgrounds, hero section behind product image

**Pattern 2 — Soft Wave**
- Gentle flowing wave SVG lines, opacity 0.06, Navy on White
- Use: behind ingredient traceability section to reinforce "calm/flow" metaphor

### Gradient Rule
- Only ONE gradient approved: Oatmeal `#F5F0E8` → White `#FFFFFF`, top-to-bottom, 0%–100%
- **Never use:** blue-to-purple, rainbow, saturated, or mesh gradients

### Texture Rule
- No noise textures, grain overlays, or grunge effects
- The brand is clean, clinical, and calm — texture should never feel "crafty" or rough

---

## 8. PHOTOGRAPHY STYLE

### Product Photography
- **Style:** Clean studio. Background: Pure White or Oatmeal Comfort only
- **Lighting:** Soft, diffused — no harsh shadows. "Apothecary meets spa"
- **Props allowed:** Small green herb sprigs, smooth river stones, clean white linen
- **Rule:** Product is always the focal point. No lifestyle clutter
- **Cat presence:** Only calm, relaxed cats. Eyes soft or closed. Never anxious/alert body language.

### Lifestyle Photography
- **Setting:** Minimal, airy, light interiors. Scandinavian-inspired. Light wood, white walls, natural light
- **Human presence:** Hands only (stroking cat, placing diffuser) — no faces unless brand campaign
- **Cat behavior:** Sleeping, kneeling, slow-blinking, grooming — calm signals only

### Photography Don'ts
- No high-saturation editing or Instagram filters
- No dark, moody cat photos
- No cluttered home environments
- No multiple cats creating visual chaos

### Editorial Photo Treatment (for lifestyle editorial blocks)
- Apply subtle grayscale or desaturated treatment to lifestyle images used as full-bleed backgrounds
- Overlay with brand copy using Lora Bold Italic White + Gold accent bar (3px left border)

---

## 9. EMAIL DESIGN SYSTEM

### Email Canvas Specs
```
Max-width:       600px, centered
Outer bg:        #F5F0E8 (Oatmeal)
Content blocks:  #FFFFFF with border-radius 16px
Fonts:           Lora Bold + Inter (Google Fonts via link tag)
```

### Shared Header (all emails)
```
Height:          72px
Background:      #1B2A4A (Deep Navy)
Wordmark:        "PÄW CARE" — Lora Bold 20px, White, centered
Tagline:         "Science for Feline Serenity" — Inter 12px, rgba(255,255,255,0.55), letter-spacing 1.5px
```

### Shared Footer (all emails)
```
Background:      #F5F0E8
Top border:      1px solid #E2D9CE
Padding:         32px 40px

Row 1 — Trust icons (4, centered):
  Each: 24px icon placeholder + Inter 11px label below
  Items: "Vet-Recommended" · "30-Day Formula" · "Free Shipping $50+" · "Satisfaction Guarantee"

Row 2 — Links (Inter 13px, #1B2A4A, centered, 20px gap):
  "Shop" · "Ingredients" · "Contact Us" · "Unsubscribe"

Row 3 — Legal (Inter 12px, #8A8A8A, centered):
  "© 2025 PÄW CARE · We'll only ever send you things your cat would approve of. Probably.
   PÄW CARE, [Address] · help@pawcare.com"
```

### Email Spacing System
```
Between sections:   40px
Inside content:     24px padding
Above CTA button:   32px margin
Body copy width:    Max 480px, 24px side padding
```

---

## QUICK REFERENCE CHEATSHEET

*Pin this to your design file.*

```
BRAND NAME:     PÄW CARE (Ä always)
TAGLINE:        Science for Feline Serenity
ARCHETYPE:      Compassionate Expert
VOICE:          Simple language. Simple science. Warm authority.

COLORS:
  Navy          #1B2A4A   Primary
  Gold          #F5C842   Accent only
  Oatmeal       #F5F0E8   Page bg
  White         #FFFFFF   Card surfaces
  Gray          #8A8A8A   Body text
  Border        #E2D9CE   Dividers

FONTS:
  Lora Bold 700         Headlines (H1–H3, pull quotes)
  Inter 600 SemiBold    Buttons, labels, badges
  Inter 500 Medium      Nav links, UI
  Inter 400 Regular     Body copy

KEY SIZES:
  H1 hero:      52px (landing) / 48px (standard)
  H2:           36–40px
  H3:           24px
  Body:         16–18px
  Label:        12px uppercase +2px tracking
  Button:       15px, 48px height

BORDER RADIUS:  16px (cards), 12–14px (buttons), 6px (badges)
SHADOW:         0px 4px 16px rgba(27,42,74,0.08)
EMAIL WIDTH:    600px max
```

---

*PÄW CARE Brand Guideline v1.0 · Last updated 2025*
*For questions or new asset requests: design@pawcare.com*
