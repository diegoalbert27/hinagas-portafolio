# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev`: Vite dev server (http://localhost:5173)
- `npm run build`: production build to `dist/`
- `npm run lint`: ESLint over `src/` with `--max-warnings 0`, so any warning fails
- `npm run preview`: build, then serve locally with `wrangler dev`
- `npm run deploy`: build, then `wrangler deploy` to Cloudflare. Run only when asked.

There is no test suite. Verify changes with `npm run build` and a visual check in both themes and at mobile width.

## Architecture

Single-page portfolio (React 18, Vite 6, Tailwind 3), deployed as a Cloudflare Workers static-assets app. `wrangler.jsonc` uses SPA fallback, and `@cloudflare/vite-plugin` is wired in `vite.config.js`. All copy is in Spanish (`<html lang="es">`).

- **Page composition:** `src/App.jsx` stacks the section components in order. Each section has a DOM `id` (`about`, `proyectos`, `experience`, `educacion`, `skills`). The `links` array in `src/components/Navbar.jsx` and the react-scroll `Link`s in `Header.jsx` target these ids, so renaming or reordering a section means updating the navbar too.
- **Content lives in data arrays at the top of each component** (`experiences`, `projects`, `education`/`certifications`, `categories`), and the JSX renders from them. To edit content, change the data, not the markup. In `Projects.jsx`, only items with `visible: true` render, and `featured: true` selects the wide card with the phone-mockup fan. Its `images` order matters, because the middle image sits in front.
- **Theming:** colors are CSS custom properties in `src/index.css`. `:root` holds light values and `:root.dark` holds dark values. Components use them through Tailwind arbitrary values such as `text-[var(--c-text-60)]`, never raw Tailwind colors. Add new colors as tokens in both blocks. The palette is deliberately neutral: `--c-accent` is the strongest text tone (near-black / near-white), not a hue, and is used for active nav, focus and highlights. Don't introduce a colored accent; the only color on the page comes from project screenshots. Dark mode is class-based: an inline script in `index.html` sets `dark` before paint (dark is the default), and `src/hooks/useTheme.js` toggles it and persists the choice to `localStorage`.
- **Typography:** Instrument Sans (`font-sans`) and IBM Plex Mono (`font-mono`, only for dates and numbers) load from Google Fonts in `index.html` and are mapped in `tailwind.config.js`.
- **Layout convention:** sections share a single left-aligned `max-w-5xl mx-auto` column with `px-4 sm:px-6 md:px-10 lg:px-28` padding. Only the hero is centered.
- **Motion:** `react-awesome-reveal` `Fade` is used only in the hero (`Slide` in the navbar). Don't add per-section entrance animations. `index.css` disables animations under `prefers-reduced-motion`.
- **CV button:** it is hidden behind `SHOW_CV_BUTTON` in `Navbar.jsx` until `public/cv/Diego_Hinagas_CV.pdf` exists.
- **SEO:** meta tags, Open Graph data and JSON-LD are hand-written in `index.html`. Keep them in sync with the hero copy. `public/` also holds `og.png`, `sitemap.xml` and `robots.txt`.

`TODO(diego)` comments mark content the owner still has to supply. Don't invent that content.
