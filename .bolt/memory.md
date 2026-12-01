# Project memory

## Product intent & audience

- Vite + React web application for deployment on Netlify
- Multi-region, multi-language site: an Australian version and an international version
- Supports three languages: English, Japanese, Korean
- Has a "Book a Free Trial" button — suggests a service/product offering with trial signup
- User is a beginner with deployment; needs step-by-step guidance and terminology clarification
- User iterates on UI changes in Bolt, then redeploys via manual Netlify workflow

## Brand personality & voice

- Supportive, instructional, plain language
- Numbered steps with clear labels; clarify platform-specific terms and UI locations
- Encourage user to report back results so guidance can adapt

## Visual design & UX direction

- Fixed-position "Book a Free Trial" button; now bottom-left (moved from bottom-right to avoid Bolt logo overlap)
- Bolt logo appears bottom-right and can cover fixed elements — avoid placing fixed UI there
- Button is a single shared element across both site versions and all languages; only its position changed, not its text
- Language switching does not require separate button implementations

## Decisions, constraints & rationale

- Deployment target: Netlify via manual drag-and-drop
- Manual deploy workflow:
  1. Download project ZIP from Bolt
  2. Extract/unzip the downloaded file
  3. Locate the `dist` folder inside the extracted project
  4. Log in at app.netlify.com → go to sites page
  5. Drag the `dist` folder (not the whole project folder) onto the dashed deploy area
  6. Netlify uploads and provides a live URL
- Must drag `dist` folder itself (containing `index.html`); wrong folder causes blank site
- Build files should be refreshed before download to ensure latest version is deployed
- Post-deploy: site name can be changed via Site settings → Site details → Change site name
- Button moved to bottom-left across all languages to resolve Bolt logo overlap

## Open questions & assumptions

- Exact app purpose/features still not fully confirmed; free-trial signup implies a service or product
- Whether manual deploy has succeeded is unknown
- Whether Bolt-native Netlify integration was fully abandoned is unclear
- Whether custom domain or Git-based deployment will be needed later is unknown
- Whether there are other fixed-position elements that may also conflict with the Bolt logo