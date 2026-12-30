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

