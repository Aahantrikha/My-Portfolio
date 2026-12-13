# Portfolio Website

A single-page portfolio for Aahan Trikha, built with Create React App. The page presents an animated hero, profile and education information, project cards, skill groups, achievements, and contact/social links. Most content is defined directly in `src/App.tsx`; this repository does not use a content API or database.

The project cards currently link to the GitHub profile rather than individual project repositories. The contact form has no submission handler or configured service, and the newsletter control only shows a browser alert; neither stores or sends a message or subscription.

## Architecture

```mermaid
flowchart LR
  visitor[Visitor] --> cra[Create React App]
  cra --> entry[src/index.tsx]
  entry --> app[src/App.tsx]
  app --> sections[Single-page sections\nHome, About, Projects, Skills, Achievements, Contact]
  app --> css[App.css and index.css]
  app --> icons[Lucide React]
  app --> assets[public/ and src/assets]
  app --> cdn[Tailwind CDN from public/index.html]
```

`src/index.tsx` mounts the React app. `App.tsx` owns section navigation/scroll tracking and renders the portfolio content. Styling uses utility classes supplied by a Tailwind CDN script in `public/index.html`, plus local CSS for animations and layout. The UI contains no routing beyond the single page and no server-side behavior.

## Stack

- React `^19.2.3` and TypeScript `^4.9.5`
- Create React App / `react-scripts` 5
- Tailwind utility classes loaded from the CDN in `public/index.html`; local CSS animations in `src/App.css`
- Lucide React icons
- React Testing Library and Jest through the CRA test runner

## Requirements and local development

The Netlify configuration specifies Node.js 18. Install Node.js and npm, then run:

```sh
cd portfolio-app
npm install
npm start
```

Create a production build with:

```sh
npm run build
```

The development server normally opens at `http://localhost:3000`.

### Available scripts

| Command | Description |
|---|---|
| `npm start` | Run the CRA development server |
| `npm run build` | Build static files into `build/` (the script disables CRA's ESLint plugin) |
| `npm test` | Run the CRA/Jest test runner |
| `npm run eject` | Eject CRA configuration; this is a one-way operation |

The only checked-in test is the default CRA “learn react link” starter assertion, not a test of the portfolio's features. Tests were not run during this documentation review. The build script's inline `DISABLE_ESLINT_PLUGIN=true` assignment is POSIX shell syntax; on Windows PowerShell, set `$env:DISABLE_ESLINT_PLUGIN = "true"` and run `npx react-scripts build` directly.

## Deployment

The repository includes deployment settings rather than a custom server:

- Root [`netlify.toml`](../netlify.toml) builds from `portfolio-app/` and publishes `portfolio-app/build/`.
- [`vercel.json`](vercel.json) configures a Create React App build, `build/` output, and an SPA rewrite to `index.html`.

The portfolio URL [portfolio-app-nine-flax.vercel.app](https://portfolio-app-nine-flax.vercel.app/) returned HTTP 200 and the portfolio page title during the review on 2026-12-13. This verifies a response at that time, not every form action or project link.

## Layout

```text
portfolio-app/
├── public/       HTML template, profile photo, icons, and static assets
├── src/
│   ├── App.tsx   Portfolio content and interactions
│   ├── App.css   Custom styling and animations
│   ├── index.tsx React entry point
│   └── App.test.tsx CRA starter test
├── package.json  Scripts and dependencies
└── LICENSE       MIT license text
```

## License

MIT. See [`LICENSE`](LICENSE).

