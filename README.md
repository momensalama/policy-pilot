# Policy Pilot

A prototype that collects company details in an assessment wizard, streams draft suggestions in chat, and lets you edit saved policies in a rich-text editor.

The [assessment](./app/assessment/page.tsx) saves details in PostgreSQL. The [chat route](./app/api/chat/route.ts) uses the assessment to provide context for a streamed response from Groq. The [policy editor](./components/policies/policyEditor.tsx) uses Tiptap.

Next.js, React, TypeScript, Drizzle ORM, PostgreSQL, Vercel AI SDK, and Tiptap.

## Run locally

Use Node.js 22, Docker for a disposable database, and a Groq key for local testing.

```sh
git clone https://github.com/momensalama/policy-pilot.git
cd policy-pilot
npm ci
docker compose up -d
```

Create a local `.env` file with `DATABASE_URL` matching [the Compose configuration](./docker-compose.yml) and your `GROQ_API_KEY`. Export the database URL for the migration command. Next.js loads the file for the app itself.

```sh
DATABASE_URL='your-disposable-database-url' npm run db:migrate
npm run dev
```

Open [localhost:3000](http://localhost:3000). Use synthetic company details. The prototype uses a shared database without separate accounts, and assessment context is sent to Groq. Generated drafts require human review.

Run `npm run lint` for the lint check.
