# AGENTS.md — Quorfee AI Coding & Design Agent Rules

When generating any UI, website, game screen, slide deck, or document for **Quorfee**, follow these strict deterministic rules:

## Non-Negotiable Visual Rules
1. **Font:** Always load Google Font `Quicksand` (400, 500, 600, 700) for UI/prose and `JetBrains Mono` for code, tokens, and numerical tables.
2. **Palette:** ONLY use the 12 official colors in `tokens/tokens.css`. Never invent generic purple/blue AI gradients.
3. **Modes:**
   - Default apps & games to **Dark Mode** (`#000000` ground, `#24160F` Coffee cards, `#EFE9E0` Cream headings, `#CFC0AA` Milky copy).
   - Use **Cream Mode** (`#EFE9E0` ground, `#F7F3EC` panels) for editorial PDFs/decks.
   - Use **Light Mode** (`#F7F3EC` ground, `#FFFFFF` tables/callouts/editors) for print docs, forms, and light themes.
4. **Underlines (Rule):**
   - Banner: `3px solid #9EB635` (Dark) or `#3E6B29` (Cream/Light).
   - Header 1: `2px solid #9EB635` (Dark) or `#3E6B29` (Cream/Light).
   - Header 2: `1px solid #9E6E42` (Beanlight).
5. **RAG Status Mapping:** Red = **Berry** (`#B81F2A`), Amber = **Beanlight** (`#9E6E42`), Green = **Leaf** (`#3E6B29`) or **Stem** (`#9EB635` on dark).
6. **White Usage:** Reserve pure White (`#FFFFFF`) strictly for extreme highlights/glints in Dark Mode, or elevated tables/callouts in Light Mode.
7. **Icons:** Use **Beanlight** (`#9E6E42`) on dark backgrounds and **Beandark** (`#3B2316`) on light backgrounds. For circular avatars/logos, ALWAYS use `assets/icons/quorfee-crest-circle.svg` where the Q ring center is locked at `(54, 54)` concentric with the outer circle (never optically offset). New product icons must stay inside the `66dp` Android safe zone and include the bottom-right **Stem leaf pip**.
8. **Styling Vocabulary:** Apply Quorfee's 10 named primitives (**Rounded**, **Glass**, **Semitransparent**, **Fade**, **Rim**, **Steam**, **Rule**, **Pill**, **Lift**, **Float**) from `tokens/tokens.css`.
