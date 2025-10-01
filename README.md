# Digestive Enzyme Match

An accessible, mobile-friendly mini web game to learn digestive enzymes by matching each enzyme to its correct substrate.

## Features
- Three difficulties (3, 4, or 6 pairs) with different timers
- Tap-to-select (mobile) + drag & drop (desktop) matching
- Scoring (+100 per correct, -10 per incorrect, bonus = remaining seconds * 2)
- Hints (limited) highlight one correct pair
- Timer + Pause/Resume
- Theme toggle (light/dark) & High Contrast mode
- Keyboard accessible (arrows to navigate, Enter/Space to select, Esc to cancel)
- Live region announcements for screen readers
- Reduced motion friendly (respects `prefers-reduced-motion`)
- Local best score persistence per difficulty
- Simple confetti celebration on win (disabled if reduced motion)

## Getting Started
Just open `index.html` in a modern browser (Chrome, Firefox, Safari, Edge). No build step required.

### Optional Local Server (for caching headers / dev tools)
Using Python 3:
```bash
python3 -m http.server 8080
```
then visit http://localhost:8080

## Educational Notes
| Enzyme | Substrate | Action |
|--------|-----------|--------|
| Amylase | Starch | Breaks starch into smaller sugars (e.g., maltose) |
| Protease | Proteins | Cleaves peptide bonds -> amino acids/peptides |
| Lipase | Lipids (Fats) | Splits triglycerides into fatty acids + glycerol |
| Lactase | Lactose | Splits lactose -> glucose + galactose |
| Sucrase | Sucrose | Splits sucrose -> glucose + fructose |
| Maltase | Maltose | Splits maltose -> glucose + glucose |

## Extending
- Add new pairs: extend the `ENZYME_SETS` object in `js/app.js`.
- Modify scoring: adjust logic in `handleMatchSuccess` / `handleMatchFail` and final bonus in `endGame`.
- Add localization: wrap strings and create a simple translation map.

## Accessibility
- Semantic landmarks (`header`, `main`, `footer`)
- ARIA live regions and toggle buttons use `aria-pressed`
- Focus states are visible and distinct; high contrast mode ensures strong color contrast.

## License
MIT (feel free to adapt for educational use)
