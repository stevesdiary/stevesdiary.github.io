# Stephen Oyeyemi — Portfolio

Personal portfolio website for Stephen Oyeyemi, showcasing experience, projects, and contact details.

**Live site:** https://stevesdiary.github.io/

## Tech stack

- [React 19](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vite.dev/) (via `rolldown-vite`)
- [Tailwind CSS 4](https://tailwindcss.com/)
- [lucide-react](https://lucide.dev/) icons
- ESLint with `typescript-eslint`

## Project structure

```
public/            Static assets (headshot, project screenshots, favicon, OG image, 404.html)
src/
  sections/        Page sections: Hero, About, Experience, Projects, Testimonials, Contact
  components/      Reusable UI: Button, Reveal, CountUp, SpotlightCard, ScrollProgress, ...
  layout/          Navbar and Footer
  hooks/           Custom hooks (e.g. useInView)
  App.tsx          Page composition
  main.tsx         Entry point
```

## Getting started

Requires Node.js 20+.

```bash
npm install
npm run dev
```

### Scripts

| Command             | What it does                                  |
| ------------------- | --------------------------------------------- |
| `npm run dev`       | Start the Vite dev server with HMR            |
| `npm run build`     | Typecheck (`tsc -b`) then build into `dist/`  |
| `npm run preview`   | Serve the production build locally            |
| `npm run typecheck` | Run the TypeScript check only                 |
| `npm run lint`      | Lint the codebase with ESLint                 |

## Updating content

- **Headshot:** replace `public/profile-steve.webp`. It is used by both the Hero (4:5 crop) and About (square) sections. A square image around 900×900 works well; convert with `cwebp -q 82 -resize 900 900 input.png -o public/profile-steve.webp`.
- **Projects:** edit the project list in `src/sections/Projects.tsx` and add screenshots to `public/`.
- **Social preview:** `public/og-image.jpg` and the meta tags in `index.html`.

Reference assets with `import.meta.env.BASE_URL` rather than hard-coded paths.

## Deployment

The site is a GitHub Pages **user site** served from the root (`base: '/'` in `vite.config.ts`).

Deployment is automated by `.github/workflows/deploy.yml`: every push to `main` (or a manual `workflow_dispatch`) runs `npm ci`, `npm run build`, and publishes `dist/` to GitHub Pages.

Typical flow: work on `dev`, open a pull request into `main`, merge, and the workflow deploys.

`public/404.html` redirects stale links to the site root.
