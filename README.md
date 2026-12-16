# BrightHire Website

The marketing website for **BrightHire** ([brighthire.net](https://brighthire.net)), a South African recruitment company that connects businesses with work-ready graduates and invests 25% of every retainer into local skills development.

Built and maintained by **OrbTech**.

---

## Table of contents

1. [Tech stack](#tech-stack)
2. [Getting started](#getting-started)
3. [Environment variables](#environment-variables)
4. [Available scripts](#available-scripts)
5. [Project structure](#project-structure)
6. [How the site is put together](#how-the-site-is-put-together)
7. [Where to change things](#where-to-change-things)
8. [Styling and design tokens](#styling-and-design-tokens)
9. [Animations](#animations)
10. [Reusable components](#reusable-components)
11. [Contact form (Formspree)](#contact-form-formspree)
12. [Deployment](#deployment)
13. [Git workflow](#git-workflow)
14. [Known issues and planned work](#known-issues-and-planned-work)

---

## Tech stack

| Tool | Purpose |
|---|---|
| [React 19](https://react.dev/) | UI library |
| [Vite](https://vite.dev/) | Dev server and build tool |
| [React Router v7](https://reactrouter.com/) (declarative mode) | Page routing |
| [Motion](https://motion.dev/) (`motion/react`) | Animations |
| [Formspree](https://formspree.io/) (`@formspree/react`) | Contact form submissions |
| [Lucide React](https://lucide.dev/) | Icons |
| Plain CSS + CSS custom properties | Styling (one `.css` file per component/section) |
| ESLint | Linting |
| [Vercel](https://vercel.com/) | Hosting |

---

## Getting started

**Requirements:** Node.js 20 or newer and npm.

```bash
# 1. Clone the repository
git clone https://github.com/Orbtech-Solutions/brighthire-website.git
cd brighthire-website

# 2. Install dependencies
npm install

# 3. Create your local environment file (see below)
#    then add the Formspree endpoint to it
touch .env

# 4. Start the dev server
npm run dev
```

The site runs at `http://localhost:5173` and reloads automatically when you save a file.

---

## Environment variables

Create a `.env` file in the project root. It is ignored by Git, so it is never committed.

```env
VITE_FORMSPREE_ENDPOINT=your-formspree-form-id-or-url
```

| Variable | Used in | What it does |
|---|---|---|
| `VITE_FORMSPREE_ENDPOINT` | `src/components/form/form.jsx` | The Formspree form that contact enquiries are sent to. Without it the contact form will not submit. |

On Vercel, the same variable is set under **Project → Settings → Environment Variables**.

> Vite only exposes variables that start with `VITE_` to the browser. Never put secrets in these variables, because they end up in the public JavaScript bundle.

---

## Available scripts

| Command | What it does |
|---|---|
| `npm run dev` | Starts the local dev server with hot reload |
| `npm run build` | Builds the production site into `dist/` |
| `npm run preview` | Serves the `dist/` build locally so you can check it before deploying |
| `npm run lint` | Runs ESLint over the project |

---

## Project structure

```
brighthire-website/
├── index.html                 # HTML shell: <title>, favicon, theme colour
├── public/                    # Files served as-is from the site root (favicon, touch icon)
├── src/
│   ├── main.jsx               # Entry point: mounts <App /> into #root
│   ├── App.jsx                # Routes, layout (Navbar/Footer), page fade, scroll-to-top
│   ├── App.css                # Layout styles for the app shell
│   ├── index.css              # Global styles + design tokens (colours, fonts, sizes)
│   ├── assets/
│   │   ├── logo/              # Logo files (Full.svg, Icon.svg + PNG versions)
│   │   └── media/images/      # Photos used on the pages
│   ├── components/            # Reusable building blocks used across pages
│   │   ├── buttons/           # Button (button, internal link or external link)
│   │   ├── card/              # Card with icon, heading, body and scroll reveal
│   │   ├── footer/            # Site footer
│   │   ├── form/              # Contact/enquiry form (Formspree)
│   │   ├── heading/           # Small text + heading + subtext block
│   │   ├── icon/              # Boxed icon / text icon (e.g. "01")
│   │   ├── motion/            # Shared animation settings and Reveal helpers
│   │   └── navbar/            # Top navigation + mobile burger menu
│   └── pages/                 # One folder per page
│       ├── home/
│       │   ├── homepage.jsx   # Lists the sections in order
│       │   ├── home.css
│       │   └── sections/      # One folder per section (.jsx + .css)
│       ├── about/
│       ├── howitworks/
│       ├── contactpage/
│       └── becomefoundingclientpage/
├── eslint.config.js
├── vite.config.js
└── package.json
```

### Naming conventions

- Each component and section has its **own folder** with a matching `.jsx` and `.css` file (for example `card/card.jsx` + `card/card.css`).
- Each page has a page file (for example `aboutpage.jsx`) that only **imports and orders its sections**. The content lives in the sections.
- Shared pieces go in `src/components/`. Pieces used on a single page go in that page's `sections/` folder.

---

## How the site is put together

```
main.jsx
 └── App.jsx
      ├── <MotionConfig reducedMotion="user">   respects the OS "reduce motion" setting
      ├── <ScrollToTop />                       scrolls to the top on every route change
      ├── <Navbar />
      ├── <main> → <AnimatedRoutes />           fades each page in, renders the matching route
      └── <Footer />
```

### Pages and routes

Routes are defined in `src/App.jsx`:

| URL | Page component | Folder |
|---|---|---|
| `/` | `HomePage` | `src/pages/home/` |
| `/about` | `AboutPage` | `src/pages/about/` |
| `/how-it-works` | `HowItWorksPage` | `src/pages/howitworks/` |
| `/contact` | `ContactPage` | `src/pages/contactpage/` |
| `/become-founding-client` | `Becomefoundingclientpage` | `src/pages/becomefoundingclientpage/` (placeholder) |

### Sections per page

| Page | Sections (in order) |
|---|---|
| Home | `top-banner` → `problem` → `solution` → `howitworks` → `our-impact` (`limited` exists but is not currently shown) |
| About | `top-banner` → `whoweare` → `ourstory` → `meetteam` → `mission` → `readytohire` |
| How It Works | `top-banner` → `process-steps` → `what-makes-us-diffirent` → `cards` → `partnership` → `button-end` |
| Contact | `top-banner` → `contact-details` (contact info, founding-client card and the enquiry form) |

---

## Where to change things

| I want to… | Go to |
|---|---|
| Change text on a page | The matching section in `src/pages/<page>/sections/<section>/<section>.jsx` |
| Reorder, add or remove a section | The page file, e.g. `src/pages/home/homepage.jsx` |
| Add a new page | Create `src/pages/<name>/`, then add a `<Route>` in `src/App.jsx` and a link in `NAV_LINKS` (`navbar.jsx`) and the footer |
| Change navigation links | `NAV_LINKS` at the top of `src/components/navbar/navbar.jsx` |
| Change the navbar "Become a Founding Client" button | `src/components/navbar/navbar.jsx` (desktop and mobile menu) |
| Change footer text, links or email | `src/components/footer/footer.jsx` |
| Change contact details (email, phone, WhatsApp, location) | `src/pages/contactpage/sections/contact-details/contact-details.jsx` |
| Change which fields the enquiry form shows | The `<Form ... />` props in `contact-details.jsx` |
| Change form field labels or the success message | `src/components/form/form.jsx` |
| Change where form submissions go | `VITE_FORMSPREE_ENDPOINT` in `.env` / Vercel |
| Change brand colours, fonts, max width, rounding | CSS variables in `:root` in `src/index.css` |
| Change global heading/paragraph styles | `src/index.css` |
| Change button styles or add a button variant | `src/components/buttons/button.css` |
| Change the logo | `src/assets/logo/` (navbar uses `Full.svg`, footer uses `Icon.svg`) |
| Change the favicon / browser tab icon | `public/favicon.svg` and `public/apple-touch-icon.png` |
| Change the browser tab title | `<title>` in `index.html` |
| Replace a photo | `src/assets/media/images/`, then update the import in the section that uses it |
| Change animation speed or easing site-wide | `src/components/motion/variants.js` |
| Change the page fade between routes | `AnimatedRoutes` in `src/App.jsx` |
| Change the mobile menu breakpoint | `MOBILE_QUERY` in `navbar.jsx` **and** the matching media query in `navbar.css` (they must stay in sync) |

---

## Styling and design tokens

All styling is plain CSS. Global values live as CSS custom properties in `src/index.css`, so the whole site can be re-themed from one place.

| Token | Value | Use |
|---|---|---|
| `--color-primary` | `#10317A` | Main brand blue (headings, primary buttons) |
| `--color-primary-deep` | `#051748` | Darkest blue, used in gradients |
| `--color-logo-blue` | `#1A4499` | Exact blue from the logo |
| `--color-secondary` | `#FFBE1A` | Brand gold (accents, secondary buttons) |
| `--color-secondary-soft` | light gold | Soft backgrounds |
| `--text-dark` / `--text-light` | | Body text on light / dark backgrounds |
| `--font-main` | Plus Jakarta Sans → Inter → system | Main font |
| `--rounded-full` | `28px` | Corner rounding |
| `--max-width` | `1200px` (90% under 1024px) | Content width |
| `--small-transition` | `200ms` | Hover transitions |

**Rules of thumb**

- Use the variables instead of hard-coded colours, so a brand change only needs one edit.
- Each component/section imports its own CSS file. Keep styles in the file next to the component they belong to.
- Breakpoints in use: `1050px` (navbar), `1024px` (tablet) and `480px` (mobile).

---

## Animations

Animations use [Motion](https://motion.dev/docs/react). Shared settings live in `src/components/motion/`:

- **`variants.js`**: `EASE` (the one easing curve used everywhere), `VIEWPORT` (animate once when 20% visible), `fadeUp` and `staggerParent`.
- **`motion.jsx`**: helper components:

```jsx
import { Reveal, RevealGroup, RevealItem } from '../components/motion/motion.jsx';

<Reveal><p>Fades up when scrolled into view</p></Reveal>

<RevealGroup className="list">
  <RevealItem as="p">One</RevealItem>
  <RevealItem as="p">Two</RevealItem>
</RevealGroup>
```

**Accessibility:** `<MotionConfig reducedMotion="user">` in `App.jsx` and the `prefers-reduced-motion` rule in `index.css` turn animations off for visitors who have "reduce motion" enabled in their operating system.

---

## Reusable components

### `Button`: `src/components/buttons/button.jsx`

Renders a `<button>`, an internal `<Link>` or an external `<a>` depending on the props.

| Prop | Default | Notes |
|---|---|---|
| `variant` | `'primary'` | `primary`, `secondary`, `primary-ghost`, `secondary-ghost` |
| `link` | none | Internal path (`/contact`) or external URL (`https://…`, opens in a new tab) |
| `onClick` | none | Used when there is no `link` |
| `type` | `'button'` | Use `'submit'` inside forms |

```jsx
<Button link="/contact">Get in touch</Button>
<Button link="https://www.work4aliving.org" variant="secondary-ghost">Our partner</Button>
```

### `Card`: `src/components/card/card.jsx`

| Prop | Notes |
|---|---|
| `icon` | Image path or JSX icon (e.g. a Lucide icon) |
| `textIcon` | Text label instead of an icon, e.g. `"01"` |
| `heading`, `body` | Optional title and text |
| `color` | Icon colour variant: `primary`, `secondary`, `white` |
| `bgColor` | Background colour override |
| `index` | Position in a list; staggers the scroll reveal |
| `reveal` | `false` to switch off the scroll animation |

### `Heading`: `src/components/heading/heading.jsx`

Small text + heading + subtext that animate in one after another. Props: `smallText`, `heading`, `subText`, `spanColor` (`"white"` by default), `className`.

### `Icon`: `src/components/icon/icon.jsx`

Boxed icon or text icon. Props: `icon`, `textIcon`, `color`, `borderless`, `size` / `width` / `height`.

### `Form`: `src/components/form/form.jsx`

See [Contact form](#contact-form-formspree).

---

## Contact form (Formspree)

The enquiry form on `/contact` sends submissions to Formspree, which forwards them by email.

Fields are switched on and off with props:

```jsx
<Form
  fullName={true}
  jobTitle={true}
  companyNameIndustry={true}
  employeesNeeded={true}
  rolesRequired={true}
  contactNumber={true}
  email={true}
  heardAbout={true}
  anythingElse={true}
/>
```

- **Where submissions go:** set by `VITE_FORMSPREE_ENDPOINT` and managed in the Formspree dashboard.
- **Add a new field:** add a prop with a default to `Form`, then add a matching `form-group` block in `form.jsx`. Copy an existing block so the label `htmlFor`, `id`, `name` and `ValidationError` field all match.
- **Change the success message:** edit the `state.succeeded` block in `form.jsx`.

---

## Deployment

The site is hosted on **Vercel** and deploys automatically from GitHub:

- A push or merge to **`main`** deploys to production (brighthire.net).
- Pushes to other branches create **preview deployments** with their own URL, which is useful for checking changes before merging.

**Before merging to `main`:**

1. `npm run lint`: no new errors
2. `npm run build`: builds successfully
3. `npm run preview`: click through every page, including the mobile menu
4. Check that the contact form submits

**Domain and DNS:** brighthire.net points to Vercel. Domain and SSL settings are managed in the Vercel project under **Settings → Domains**.

---

## Git workflow

- `main` is the live site and should always be deployable.
- Work on a feature branch (e.g. `workspace-2`, `seo`) and merge into `main` through a **pull request**.
- Write short, descriptive commit messages in the present tense, e.g. `Add Stellenbosch to founding clients`.

---

## Known issues and planned work

- **SEO:** the site is a client-side single-page app, so every route serves the same empty HTML and shares the title "BrightHire". Planned: prerender each page to static HTML, add per-page titles/meta descriptions, `robots.txt`, `sitemap.xml` and Organization structured data, and register the site in Google Search Console.
- **Multiple `<h1>` tags per page:** the `Heading` component always renders an `<h1>`. Each page should have one `<h1>` and use `<h2>` for section headings.
- **`/become-founding-client`** is a placeholder page and isn't linked from the navigation (the "Become a Founding Client" buttons go to `/contact`).
- **Lint errors:** unused imports in `button.jsx` (`useNavigate`) and `homepage.jsx` (`Limited`).
- **Folder name typo:** `what-makes-us-diffirent` should be `what-makes-us-different`.

---

© 2026 BrightHire. Built by OrbTech.
