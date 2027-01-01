# Quorfee Brand-as-Code Pack

Official single source of truth for the **Quorfee** visual identity—built for both humans and AI coding agents.

## Repository Structure
- `BRAND.md` & `AGENTS.md` — Master brand specification and drop-in AI agent instructions.
- `tokens/` — CSS variables (`tokens.css`) and JSON tokens (`design-tokens.json`) for all 12 colors, 3 surface modes, and 10 named styling rules.
- `assets/icons/` — Polished **Botanical Q-Crest** SVGs (full color & monochrome) and 3-layer Android Adaptive Icon XMLs.
- `assets/backgrounds/` — Drop-in staging folder for the 3 steaming coffee lake backgrounds (`3440×1440`, `1920×1080`, `2880×1620`). Automatically **moved** to GitHub Release Artifacts by CI.
- `templates/` — Microsoft Word (`.doc`) and Excel (`.xls`) templates in Cream & Light modes.
- `themes/vscode/` — Official **Quorfee Dark** and **Quorfee Light** VS Code themes.
- `themes/wordpress/` — Official **Quorfee Dark** and **Quorfee Light** WordPress Block Themes (FSE v3).
- `.github/workflows/release-brand-pack.yml` — Automated workflow that **moves** big background images to Release Artifacts and **copies** smaller templates, themes, icons, and tokens there for one-click reuse.

## How the Release Action Works
1. Drop your 3 high-res steaming coffee lake images into `assets/backgrounds/` and push to `main`.
2. Run **Actions → Release Quorfee Brand Pack** (or let the push trigger run).
3. The workflow uploads the big images to the GitHub Release, **removes them from `main`** (`git rm`), and writes direct download links into `assets/backgrounds/RELEASE_LINKS.md`.
4. Smaller templates, themes, icons, and tokens are **copied** to the Release as ready-to-download `.zip` packs while remaining live in `main`.
