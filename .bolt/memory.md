# Project memory

## Product intent & audience

- Vite + React web application intended for deployment on Netlify
- User is likely a beginner or non-expert with deployment workflows; needs step-by-step guidance and terminology clarification
- User is working within Bolt's environment (using Bolt's built-in hosting settings, not just a standalone local project)

## Brand personality & voice

- Supportive, instructional tone
- Plain language; clarify platform-specific terminology when it differs from user expectations
- Encourage reporting back what the user sees, so guidance can adapt to their actual UI

## Visual design & UX direction

- No specific visual/UX context inferred yet

## Decisions, constraints & rationale

- Deployment target: Netlify
- Prior method: manual drag-and-drop deploy — apparently unsuccessful or problematic (user said "try netlify again")
- Current method: Bolt's built-in Netlify connection via Settings → Domains & Hosting → Hosting Provider dropdown
- Rationale: user's manual approach wasn't working; Bolt-native integration avoids manual steps
- Key constraint: the Hosting Provider dropdown only appears when the project is **unpublished**; if the site is still live on Bolt hosting, the dropdown stays hidden
- Unpublish workflow: click Publish button (top-right) → Unpublish → confirm
- After unpublishing: navigate to Project name (top-left) → All project settings → Domains & Hosting → select Netlify → Publish

## Open questions & assumptions

- Actual app purpose, features, and content are unknown
- Whether the user has successfully connected their Netlify account is unknown
- Whether prior manual deploy failures were due to build output, credentials, or UI confusion is unknown
- Whether the user has tried unpublishing yet is unknown — awaiting confirmation
- Unknown if custom domain configuration will be needed after initial publish
- Unknown whether Git-based deployment will be needed later