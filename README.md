# Access Advancement

A React-based UI prototype exploring how a workplace platform could support professional learning, mentoring and career development. Originally developed in 2023 as a front-end design exercise, it focuses on layout, navigation and communicating a product concept rather than implementing a full-stack service.

## Interface

| Page | Purpose |
| --- | --- |
| Sign up / Login | Illustrative account screens; no authentication |
| Profile | Projects, achievements, mentoring and virtual assistant concept |
| Mentoring Space | Mentor details, session checklist and temporary weekly goals |
| Exploration Centre | Example technical discussion and embedded educational video |
| Anonymous Reflections | Example workplace feedback |
| Journal | Temporary personal development entries |

## Technology

React 18, JavaScript, React Router 6, Bootstrap 5, custom CSS, Font Awesome 4 and Create React App. No backend or database is required.

## Run locally

Install Node.js 22 and npm, extract the project, and open a terminal in the folder containing `package.json`.

```sh
npm ci
npm start
```

Open http://localhost:3000 and select **Preview demo**. The account forms are disabled intentionally; never enter real credentials. Goals and journal entries exist only in React state and reset when leaving their page.

```sh
npm test -- --watchAll=false
npm run build
```

## Portfolio maintenance (2026)

The original page structure, branding and colour scheme have been retained. Small updates include responsive layout rules, active navigation, corrected JSX and icon classes, disabled illustrative controls, demo profile names, temporary goal and journal interactions, a navigation test and Netlify configuration. External project links are disabled pending verification. Original image assets remain in the repository; verify permission to publish them, particularly profile images and logos.

## Deployment

Import the repository into Netlify, using the folder containing `package.json` as the base directory. The included `netlify.toml` sets Node 22, `npm run build`, the `build` publish directory and the SPA fallback. No environment variables or backend are needed. Review the preview before publishing.

## Validation and screenshots

The maintenance environment could not resolve the npm registry, so dependency installation, runtime tests and the production build could not be completed here. Screenshots have not been fabricated. After installing dependencies, run the app and capture the profile, mentoring, exploration, reflections, journal and account pages in a browser. The embedded YouTube video requires network access. The existing CRA toolchain is retained rather than migrated.
