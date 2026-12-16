# AGENTS.md

Instructions for AI coding agents (Claude Code, Codex, Cursor, etc.) working in this repository.
Read this file fully before making changes. For a human-oriented overview, see `README.md`.

## Keep changes consistent with README.md and AGENTS.md

`README.md` and this file are the source of truth for how this project is structured and built. Every change must match them.

1. **Before you start:** read both files and plan the change so it follows the structure, conventions, styling rules and workflow they describe.
2. **If a change can follow the docs:** follow them. Do not introduce new patterns, folders, libraries or styles that the docs don't describe.
3. **If a change can't follow the docs** (for example, it needs a new dependency, a new folder type, a different pattern or an exception to a rule): **stop and do not implement it yet.** Instead, propose:
   - what the conflict is and which rule/section it affects
   - why the change needs it
   - a **draft of the exact edits** to `README.md` and/or `AGENTS.md` that would make the change fit
   
   Wait for approval before making the code change or the doc edits.
4. **If a change affects something the docs describe** (a new page, route, component, prop, environment variable, script, design token, contact detail or folder), update the relevant section of `README.md` (and `AGENTS.md` if a rule changes) **in the same change**.
5. **If you notice the docs are already out of date** with the code, point it out and propose a draft fix rather than silently ignoring it.

A task is not done until the code, `README.md` and `AGENTS.md` agree with each other.

## Project

Marketing website for **BrightHire** (brighthire.net), a South African recruitment company. Built by OrbTech.

- **Stack:** React 19, Vite, React Router v7 (declarative mode: `<BrowserRouter>` + `<Routes>`), Motion (`motion/react`), Formspree (`@formspree/react`), Lucide icons, plain CSS.
- **Language:** JavaScript (`.jsx`). No TypeScript.
- **Hosting:** Vercel. Merging to `main` deploys to production.

## Commands

```bash
npm install        # install dependencies
npm run dev        # dev server at http://localhost:5173
npm run build      # production build into dist/
npm run preview    # serve the production build
npm run lint       # ESLint
```

Before saying a task is done, run `npm run lint` and `npm run build`. Do not add new lint errors, and check that `README.md` and `AGENTS.md` still match the code (see above).

## Environment

- `VITE_FORMSPREE_ENDPOINT` (in `.env`, never committed): the Formspree form ID/URL used by `src/components/form/form.jsx`.
- Never commit `.env` or hard-code the endpoint or any other secret.

## Folder structure (follow it exactly)

```
src/
├── main.jsx                 # entry point
├── App.jsx                  # routes, layout, page transition, ScrollToTop
├── index.css                # global styles + design tokens (:root CSS variables)
├── assets/logo/             # logos
├── assets/media/images/     # photos
├── components/<name>/       # shared components: <name>.jsx + <name>.css
└── pages/<page>/
    ├── <page>.jsx           # only imports and orders its sections
    ├── <page>.css
    └── sections/<section>/  # <section>.jsx + <section>.css
```

### Rules

1. **One folder per component or section**, containing a matching `.jsx` and `.css` file. The `.jsx` imports its own `.css`.
2. **Page files only compose sections.** Put content and markup in the section files, not the page file.
3. **Shared vs local:** anything used on more than one page goes in `src/components/`. Anything used on one page stays in that page's `sections/`.
4. **New sections:** name the folder in kebab-case (e.g. `sections/our-impact/our-impact.jsx`). Export the component as default.
5. **New pages:** create `src/pages/<name>/`, add the `<Route>` in `src/App.jsx`, and add the link to `NAV_LINKS` in `navbar.jsx` and the footer list in `footer.jsx`.

## Code style

- Follow **KISS** and **SOLID**: small, single-purpose components; no premature abstraction.
- Function components and hooks only. No class components.
- Reuse existing components (`Button`, `Card`, `Heading`, `Icon`, `Form`, `Reveal`/`RevealGroup`/`RevealItem`) before creating new ones.
- Use `Button` with `link` for navigation. Internal paths use React Router `<Link>`, and external URLs open in a new tab automatically.
- Use Lucide icons (`lucide-react`) rather than adding new icon libraries.
- Keep existing comment style: a short header comment describing props for reusable components.
- Do not add new dependencies without asking.

## Styling

- Plain CSS only. No Tailwind, CSS-in-JS or CSS modules.
- **Always use the design tokens** from `:root` in `src/index.css` (`--color-primary`, `--color-secondary`, `--text-dark`, `--font-main`, `--rounded-full`, `--max-width`, `--small-transition`, …). Do not hard-code brand colours.
- If a new global value is needed, add a token to `:root` instead of repeating a raw value.
- Breakpoints: `1050px` (navbar), `1024px` (tablet), `480px` (mobile). `MOBILE_QUERY` in `navbar.jsx` must match `navbar.css`.
- Keep styles scoped by class names that match the component/section name.

## Animations

- Import shared settings from `src/components/motion/variants.js` (`EASE`, `VIEWPORT`, `fadeUp`, `staggerParent`). Do not define new easing curves.
- For scroll reveals, use `Reveal`, `RevealGroup` and `RevealItem` from `src/components/motion/motion.jsx`.
- Keep animations calm and quick, with no bounce on content.
- Respect reduced motion: `<MotionConfig reducedMotion="user">` is set in `App.jsx`, so do not bypass it.
- Code that touches `window` or `document` must run inside `useEffect` or an event handler, never at module/render level.

## Content

- Keep the existing wording unless the task is to change copy.
- The site targets South African businesses. Use South African / British English spelling (e.g. "organisation", "colour").
- Contact details are in `contact-details.jsx` and `footer.jsx`. Change both when an email or number changes.

## Accessibility

- Every `<img>` needs meaningful `alt` text (or `alt=""` + `aria-hidden` if decorative).
- Form inputs need a `<label htmlFor>` matching the input `id`.
- Interactive elements must be real `<button>` or `<a>`/`<Link>` elements.
- One `<h1>` per page. Use `<h2>`/`<h3>` for sections.

## Git

- Never commit directly to `main`. Work on a feature branch and open a pull request.
- Commit messages: short, present tense, e.g. `Add meta descriptions to all pages`.
- Do not commit `dist/`, `node_modules/` or `.env`.

## Known issues (don't make these worse)

- `Heading` always renders `<h1>`, so pages have several. Prefer fixing this (e.g. an `as`/`level` prop) when touching it.
- Unused imports in `button.jsx` (`useNavigate`) and `homepage.jsx` (`Limited`) cause lint errors.
- `/become-founding-client` is a placeholder page.
- SEO work is pending: the site is client-side rendered with a single shared `<title>`. Note that `vite-react-ssg` does **not** work with React Router v7; use Vite's SSR prerender approach or React Router framework mode instead.
