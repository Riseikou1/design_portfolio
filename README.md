# Portfolio Design Concept

A portfolio design reference for anyone planning or building their own site. The demo uses an AI researcher’s profile to show how featured projects, case studies, skills, a résumé, and certificates can fit together in a single design.

The visual style pairs ink-wash illustrations with light and dark themes and motion that respects reduced-motion preferences. The homepage introduces the profile and highlights selected work. A separate work index and dedicated case-study pages give visitors room to explore each project.

## Local development

The demo is built with React, TypeScript, and vinext. Use Node.js 22.13 or later.

```bash
npm install
npm run dev
```

Open the URL printed in the terminal. Run `npm run build` to create a production build.

## Adapt the design

- Update the introduction and bio in [`app/page.tsx`](app/page.tsx), and edit project descriptions, skills, certificates, and contact links in [`app/portfolio.ts`](app/portfolio.ts).
- Personalize the shared header and footer in [`components/site-chrome.tsx`](components/site-chrome.tsx) and the site metadata in [`app/layout.tsx`](app/layout.tsx).
- Replace the demo portrait, résumé, certificates, and project media in [`public/`](public/) with your own. Update the résumé details in [`components/resume-card.tsx`](components/resume-card.tsx) and the asset references where you change filenames.
- Adjust the typography, colors, and layout in [`app/globals.css`](app/globals.css) and the animations in [`app/motion.css`](app/motion.css).

## License

The code is available under the [MIT License](LICENSE).
