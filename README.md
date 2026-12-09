# GuardBoost · Team [#] · Zero to Hero

GuardBoost builds workouts around the time, space, and equipment young basketball players have.

## What we solve

GuardBoost solves the problem of deciding what to practice between coached sessions. For example, a player who wants to improve their left hand has 25 minutes, a ball, and a driveway with no hoop. They can request a ball-handling plan for that setup, follow it on their phone, and leave a note for the next session.

Players who want company can use **Together** to invite an eligible player in their area to practice. In **ranked 1 v 1**, an eligible opponent can accept a challenge and confirm the score before it counts toward ratings.

## How we built it

We used Next.js, TypeScript, and Supabase for the app and OpenRouter for the workout AI. Our product requirements document describes the player journey and the rules for social play.

At first, we asked AI to generate the whole workout. The results varied in quality and didn’t consistently fit the player’s request. We built a drill library and wrote rules to filter drills by the available time, space, and equipment and rank them by the player’s goals. With the extended library enabled, the model gets that shortlist, the player’s profile, today’s constraints, and a required JSON format. That gives the AI a more relevant set of drills to build from. Zod checks the structure of the response before we save the plan.

## How it works inside

- **What people see.** A player sets up their profile, asks for a workout or picks a preset, follows the drill timer, and records a reflection after completing the session.
- **The rules.** The server filters and ranks drills before the AI assembles a plan. It also enforces social eligibility, including separate age groups for minors and adults and guardian approval for players ages 13–17.
- **The data.** Supabase Postgres stores player profiles, workout plans, sessions, drill logs, and reflections. A plan can be used again, and each session keeps its own results. Row-level security protects player-owned training data.
- **Where it lives.** The public guest workout runs on Vercel. In the full app’s source checkout, code lives in `src/` and database migrations live in `supabase/migrations/`. The OpenRouter key stays on the server.

## What we learned and next steps

- **Who tried it and what we changed.** In family-beta testing, we used two player accounts in separate browsers to send, accept, and cancel a Together invitation. We added private live updates and verified that both browsers picked up changes without a manual refresh.
- **What works.** The family beta supports AI and preset workouts, guided sessions, drill logging, and reflections. Together invitations and opponent-confirmed 1 v 1 scores also work for eligible players.
- **What’s still broken.** A generated plan can pass the JSON check even if a drill doesn’t fit the player’s space or equipment. Past drill results and reflections are saved, but the planner doesn’t use them yet.
- **What’s next.** Check every generated drill against the request before saving the plan, then use past sessions to help shape future workouts. We will do a stealth launch and invite all of our friends (various Costa Rica locations) to use the application.

## Try it

Live link: [Try the driveway workout](https://guardboost-demo.vercel.app/)

Open the 25-minute workout and try the drill timer as a guest. No account needed.

How to run it on your computer:

This submission repository contains the project documents and public demo link. The steps below use the full application source checkout.

1. In the application source checkout, run `npm ci` with Node.js 20.9 or later.
2. Copy `.env.example` to `.env.local`. Set `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `NEXT_PUBLIC_SITE_URL=http://localhost:3003`, `OPENROUTER_API_KEY`, and `NEXT_PUBLIC_USE_EXTENDED_DRILL_LIBRARY=true`. Preset workouts work without an OpenRouter key.
3. Use the Supabase CLI to link your project with `supabase link --project-ref <project-ref>`, then run `supabase db push`. Enable email sign-in and add `http://localhost:3003/auth/callback` to the Auth redirect URLs.
4. Run `npm run dev`. Open [http://localhost:3003](http://localhost:3003), create a player profile, and head to **Workout** to try the driveway example.

The Week 1 starter page in `index.html` uses [canvas-confetti](https://github.com/catdad/canvas-confetti).
