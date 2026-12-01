# Project memory

## Product intent & audience

- Vite + React web application for deployment on Netlify
- Multi-region, multi-language site: an Australian version and an international version
- Supports three languages: English, Japanese, Korean
- Has a "Book a Free Trial" button — suggests a service/product offering with trial signup
- User is a beginner with deployment; needs step-by-step guidance and terminology clarification
- User iterates on UI changes in Bolt, then redeploys

## Brand personality & voice

- Supportive, instructional, plain language
- Numbered steps with clear labels; clarify platform-specific terms and UI locations
- Reassure user when issues are caused by tooling, not user error
- Encourage user to report back results so guidance can adapt

## Visual design & UX direction

- Fixed-position "Book a Free Trial" button; bottom-left (moved from bottom-right to avoid Bolt logo overlap)
- Bolt logo appears bottom-right and can cover fixed elements — avoid placing fixed UI there
- Button is a single shared element across both site versions and all languages; only position changed, not text
- Language switching does not require separate button implementations

## Decisions, constraints & rationale

- Bolt's downloaded ZIP contains source files only; the generated `dist` folder is NOT included
- Manual drag-and-drop therefore requires building locally first (`npm run build`) to generate `dist` — inconvenient for this user
- Recommended deployment path switched to GitHub-to-Netlify:
  1. In Bolt, click GitHub icon (top-right) → Log in to GitHub → approve connection
  2. Let Bolt create/connect a GitHub repository
  3. In Netlify: Add new project → Import existing project → GitHub → select repo → Deploy
  4. Netlify builds automatically and generates `dist` itself
- Rationale: avoids needing local build tooling; Netlify handles build step
- Post-deploy: site name can be changed via Site settings → Site details → Change site name
- Button moved to bottom-left across all languages to resolve Bolt logo overlap

## Open questions & assumptions

- Whether GitHub connection and Netlify import have succeeded is unknown
- Whether manual drag-and-drop (with local build) has been fully abandoned in favor of GitHub method is unclear
- Whether custom domain will be needed later is unknown
- Exact app purpose/features still not fully confirmed; free-trial signup implies a service or product
- Whether there are other fixed-position elements that may conflict with the Bolt logo
- Whether future UI iterations will auto-redeploy via GitHub integration or require manual pushes