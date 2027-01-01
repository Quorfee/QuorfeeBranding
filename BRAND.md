# Quorfee — Official Brand-as-Code Specification (v1.0)

Quorfee is a modern software, AI tools, and games studio anchored by a warm, high-gloss **Coffee & Botanical** visual identity.

## 1. Official 12-Color Palette

### Core Progression (7)
| Name | HEX | RGB | Primary Semantic Role |
| :--- | :--- | :--- | :--- |
| **Black** | `#000000` | `rgb(0, 0, 0)` | Dark mode void, outer app canvas, deep shadows |
| **Coffee** | `#24160F` | `rgb(36, 22, 15)` | Dark mode panels & primary headings in Cream/Light modes |
| **Americano** | `#846346` | `rgb(132, 99, 70)` | Borders, dividers, muted print headers, code comments |
| **Latte** | `#B2997D` | `rgb(178, 153, 125)` | Dark mode eyebrows, secondary labels, hover borders |
| **Milky** | `#CFC0AA` | `rgb(207, 192, 170)` | Dark mode body prose & secondary copy |
| **Cream** | `#EFE9E0` | `rgb(239, 233, 224)` | Dark mode primary headings & Cream Mode page ground |
| **White** | `#FFFFFF` | `rgb(255, 255, 255)` | Extreme glints in Dark mode; tables/callouts in Light mode |

### Highlights, Icons & RAG Visuals (5)
| Name | HEX | RGB | Primary Semantic Role |
| :--- | :--- | :--- | :--- |
| **Beandark** | `#3B2316` | `rgb(59, 35, 22)` | Cream/Light mode body copy & light-mode icons |
| **Beanlight** | `#9E6E42` | `rgb(158, 110, 66)` | Header 2 underlines (1px), dark-mode icons, **RAG Amber** |
| **Berry** | `#B81F2A` | `rgb(184, 31, 42)` | Alerts, critical notices, required markers, **RAG Red** |
| **Leaf** | `#3E6B29` | `rgb(62, 107, 41)` | Cream/Light mode Banner (3px) & H1 (2px) rules, **RAG Green** |
| **Stem** | `#9EB635` | `rgb(158, 182, 53)` | Dark mode Banner (3px) & H1 (2px) rules, bright **RAG Green** |

---

## 2. Three Official Surface Modes
1. **Dark Mode (Default for Apps & Games):** `#000000` Black canvas + `#24160F` Coffee panels, `#EFE9E0` Cream headings, `#CFC0AA` Milky body, **Stem** H1 rules.
2. **Cream Mode (Branded Editorial PDFs & Decks):** `#EFE9E0` Cream ground + `#F7F3EC` Soft Cream tables/callouts, `#24160F` Coffee headings, **Leaf** H1 rules.
3. **Light Mode (High-Clarity Print, Forms & IDE):** `#F7F3EC` Light ground + `#FFFFFF` Pure White tables/callouts/editor, `#24160F` Coffee headings, **Leaf** H1 rules.

---

## 3. Typography
- **Primary Typeface:** `Quicksand` (Weights 400, 500, 600, 700 — never use 300 below 24px).
- **Technical & Tabular Data:** `JetBrains Mono` with `font-variant-numeric: tabular-nums`.
- **Underline Rules:** Banner `3px`, H1 `2px` (**Stem** in Dark, **Leaf** in Cream/Light), H2 `1px` (**Beanlight**), H3 no underline.
- **Measure:** Optimal body line width `65ch`; left-align prose.

---

## 4. Ten Named Styling Primitives
1. **Rounded** — Soft organic corners (`10px` sm, `16px` md, `22px` lg).
2. **Glass** — 3D liquid sheen overlay with diagonal top-left reflection and specular glint.
3. **Semitransparent** — Frosted translucent overlay (`backdrop-filter: blur(8px)`).
4. **Fade** — Directional light-to-dark surface gradient (Americano/Coffee fading to Coffee/Black).
5. **Rim** — 1px luminous inner top highlight (`inset 0 1px 0`) + hairline border.
6. **Steam** — Subtle volumetric radial glow behind pure Black canvases.
7. **Rule** — Botanical underlines (`3px` Banner, `2px` H1, `1px` H2).
8. **Pill** — Full-capsule (`999px`) badges, RAG indicators, and compact controls.
9. **Lift** — Smooth hover elevation (`translateY(-2px)`) with brightened border.
10. **Float** — Deep, soft ambient drop shadows grounding elevated surfaces.

---

## 5. Primary Emblem & Product Icon Family
- **Master Mark (Rounded Square):** **The Botanical Q-Crest** (`assets/icons/quorfee-crest.svg`) — optically balanced at `(51.5, 51.5)` inside Android's `66dp` safe zone on a `108×108dp` rounded-square canvas.
- **Circular / Avatar Mark (Strict Concentric Rule):** `assets/icons/quorfee-crest-circle.svg` — whenever the Quorfee icon is rendered inside a circle (such as GitHub avatars, profile pictures, or circular badges), the Q ring **MUST** be centered dead-on at `(54, 54)` so it is perfectly concentric and symmetrical with the outer circular edge.
- **Apps & Games Family Rule:** Shared Beandark → Coffee → Black **Fade + Glass** tile, `7.2dp` rounded Cream strokes inside the `66dp` safe zone, and a bottom-right **Botanical Leaf** corner pip (Games add a **Berry** core accent).
