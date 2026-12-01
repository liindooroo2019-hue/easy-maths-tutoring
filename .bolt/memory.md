# Project memory

## Product intent & audience

- Vite + React web application intended for deployment on Netlify
- User is a beginner with deployment workflows; needs detailed step-by-step guidance and terminology clarification
- User is working within Bolt's environment and also interacts with Netlify's web dashboard directly
- App purpose still unknown; example URL hint ("my-maths-site") suggests possibly math-related, but unconfirmed

## Brand personality & voice

- Supportive, instructional, plain language
- Break instructions into numbered parts/steps with clear labels
- Clarify platform-specific terms and UI locations explicitly
- Encourage user to report back results so guidance can adapt

## Visual design & UX direction

- No specific visual/UX context inferred yet

## Decisions, constraints & rationale

- Deployment target: Netlify
- User pivoted back to manual drag-and-drop deploy after Bolt's built-in Netlify connection approach apparently didn't resolve
- Manual deploy workflow (confirmed approach):
  1. Download project ZIP from Bolt
  2. Extract/unzip the downloaded file
  3. Locate the `dist` folder inside the extracted project
  4. Log in at app.netlify.com → go to sites page
  5. Drag the `dist` folder (not the whole project folder) onto the dashed deploy area
  6. Netlify uploads and provides a live URL
- Critical detail: must drag `dist` folder itself (containing `index.html`), not the parent project folder — wrong folder causes blank site
- Build files should be refreshed before download to ensure latest version is deployed
- Post-deploy: site name can be changed via Site settings → Site details → Change site name

## Open questions & assumptions

- Actual app purpose, features, and content are unknown
- Whether the app is math-related is unconfirmed
- Whether manual deploy succeeds this time is unknown
- Whether the Bolt-native integration approach was fully abandoned or still being attempted in parallel is unclear
- Unknown if custom domain configuration will be needed after initial publish
- Unknown whether Git-based deployment will be needed later