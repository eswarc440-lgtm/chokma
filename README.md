# Chokma — AI Career & Learning Workspace

Chokma is a career-development and job-intelligence workspace concept designed to help users organise career goals, explore opportunities and manage learning activities with AI assistance.

The project metadata describes a modern, minimalist experience with server-side Gemini API capability. Refer to the current source and security rules for the exact features available in this revision.

## Technology

- React 19 and TypeScript
- Vite
- Express server
- Firebase / Firestore and Firebase Admin
- Google GenAI SDK
- Tailwind CSS
- Motion
- Recharts
- Three.js
- Zod

## Run locally

Prerequisites: Node.js and Bun (the repository includes bun.lock).

~~~bash
git clone https://github.com/eswarc440-lgtm/chokma.git
cd chokma
bun install
bun run dev
~~~

Use npm only if you intentionally choose to install from the npm lockfile/package metadata. Check package.json for the supported scripts.

## Environment configuration

1. Review .env.example.
2. Add required local environment values.
3. Keep Gemini and Firebase credentials server-side.
4. Never commit .env files, private keys or service-account credentials.

## Available scripts

| Command | Purpose |
|---|---|
| bun run dev | Start the server and development app |
| bun run build | Build the frontend |
| bun run start | Start the configured server entry point |
| bun run lint | Run TypeScript checks |
| bun run lint:rules | Lint Firestore rules |

## Security

The repository includes Firestore security rules and tests. Review them before deploying, run the available rules tests, and verify access control against the intended user roles. Never expose privileged Firebase Admin credentials to the browser.

## Project status

An evolving AI-assisted career and learning workspace. Confirm each feature in the current application before describing it as production-ready.
