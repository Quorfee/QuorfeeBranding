# Quorfee Steaming Coffee Lake Backgrounds (MOVE Staging)

Place your 3 official steaming black coffee lake background images here before pushing to `main`:

1. `quorfee-bg-3440x1440.jpg` — Ultrawide desktop & hero banners
2. `quorfee-bg-1920x1080.jpg` — Standard Full HD apps & game splash screens
3. `quorfee-bg-2880x1620.jpg` — HiDPI / 1.5x displays

## Automated Move Behavior
When `.github/workflows/release-brand-pack.yml` runs, any image files (`.jpg`, `.jpeg`, `.png`, `.webp`, `.psd`, `.tiff`) in this folder are:
1. Uploaded to the **GitHub Release Artifacts** (both individually and bundled as `quorfee-backgrounds-all.zip`).
2. Removed from `main` via `git rm` to keep the repository lightweight.
3. Indexed with direct download URLs in `assets/backgrounds/RELEASE_LINKS.md`.
