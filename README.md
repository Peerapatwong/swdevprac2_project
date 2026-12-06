# Workshop Registration System

Workshop Explorer is a web app for finding and registering for workshops. Members can browse upcoming workshops and manage their own registrations. Administrators can manage the workshop catalog and review registrations grouped by member.

Built by a two-person team for Software Development Practice II at Chulalongkorn University. This repository contains the Next.js, React, and TypeScript frontend. It uses NextAuth for sign-in and talks to a separate Express and MongoDB API.

[Hosted frontend](https://swdevprac2-project-two.vercel.app/) · [Hosted API](https://pj-03-workshop-regist.vercel.app/) · [Backend repository](https://github.com/Peerapatwong/PJ03-WorkshopRegist)

## Saranpat Pewsouykam’s contributions

- Connected the sign-in and account creation forms to the Workshop Registration API.
- Connected booking screens to workshop registrations and built the edit flow for members and admins. The edit form loads available workshops so users can move an existing registration.
- Added the admin workshop creation form and grouped the admin registration list by member.
- Added tests for workshop access rules and registration cache updates.

[View commits by @12pailnwza](https://github.com/Peerapatwong/swdevprac2_project/commits/main/?author=12pailnwza)

## Run locally

Use Node.js 22 or newer, npm, and a local or hosted MongoDB instance. Run the API and frontend in separate terminals.

### 1. Start the API

```bash
git clone https://github.com/Peerapatwong/PJ03-WorkshopRegist.git
cd PJ03-WorkshopRegist
npm ci
```

In `config/config.env`, set `MONGODB_URI` to your development database connection string and `JWT_SECRET` to a value you generate locally. Keep `PORT=5000` and `FRONTEND_URL=http://localhost:3000` for the default local setup. See the [backend README](https://github.com/Peerapatwong/PJ03-WorkshopRegist#setup) for the remaining settings.

```bash
npm run dev
```

The API serves [Swagger docs](http://localhost:5000/api-docs).

### 2. Start the frontend

```bash
git clone https://github.com/Peerapatwong/swdevprac2_project.git
cd swdevprac2_project
npm ci
```

Create `.env.local` in the frontend root. Replace the placeholder with a separate randomly generated secret for NextAuth. `BACKEND_URL` is the API origin, without `/api/v1`. To use the hosted API instead of a local backend, set `BACKEND_URL=https://pj-03-workshop-regist.vercel.app`.

```dotenv
BACKEND_URL=http://localhost:5000
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=replace-with-a-random-secret
```

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). To try the registration flow with an empty database, add an upcoming workshop from an admin account, then sign in as a member and register for it.

## Frontend checks

```bash
npm test       # Jest and React Testing Library
npm run lint   # ESLint
```
