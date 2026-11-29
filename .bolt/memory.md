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
- Prior method: manual drag-and-drop deploy — apparently unsuccessful or problematic
- Current method: Bolt's built-in Netlify connection via Settings → Domains & Hosting → Hosting Provider dropdown
- Rationale: user's manual approach wasn't working; Bolt-native integration avoids manual steps
- Key constraint: the Hosting Provider dropdown requires **three** conditions (per Bolt documentation):
  1. Project is unpublished
  2. Netlify account is successfully connected to Bolt
  3. User has permission to manage the project's domains
- User has confirmed the project **is unpublished** — condition 1 met
- Dropdown still not appearing → likely failing condition 2 or 3
- Unpublish workflow: click Publish button (top-right) → Unpublish → confirm
- After unpublishing: navigate to Project name (top-left) → All project settings → Domains & Hosting → select Netlify → Publish

## Open questions & assumptions

- Actual app purpose, features, and content are unknown
- Whether the user's Netlify account is successfully connected to Bolt is unknown — asked user to check Applications page (Project name → All project settings → Applications → Netlify section)
- Whether the user is the project owner or a collaborator is unknown — asked user to confirm; collaborator status would block hosting provider changes
- Whether prior manual deploy failures were due to build output, credentials, or UI confusion is unknown
- Unknown if custom domain configuration will be needed after initial publish
- Unknown whether Git-based deployment will be needed later