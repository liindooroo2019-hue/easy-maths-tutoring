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
- Prerequisite: Netlify account may need to be connected/authorized before the provider dropdown appears
- Workflow involves: unpublishing existing Bolt-hosted site first (if published), then switching provider, then Publish button in top-right

## Open questions & assumptions

- Actual app purpose, features, and content are unknown
- Whether the user has successfully connected their Netlify account is unknown
- Whether prior manual deploy failures were due to build output, credentials, or UI confusion is unknown
- Assumption: user can access Bolt's "All project settings" and "Domains & Hosting" page
- Unknown if custom domain configuration will be needed after initial publish
- Unknown whether Git-based deployment will be needed later