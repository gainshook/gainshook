<div align="center">

# GainsHook

**Coach smarter. Keep clients hooked.**

The coaching platform for personal trainers, gyms and people who train on their own.
Workouts, diet, progress, fees and attendance, in one app your clients actually open.

[**Visit gainshook.vercel.app →**](https://gainshook.vercel.app)

<br />

<img src="images/showcase.jpg" width="100%" alt="GainsHook coach dashboard, client list, leaderboard, client portal and blood report screens" />

</div>

---

## Why GainsHook

Most trainers run their business across WhatsApp, a notes app, a spreadsheet and memory. Clients forget to log meals, fees slip, and progress is hard to show. GainsHook brings all of it into one place, with a client app that makes logging quick enough that people keep doing it.

## Built for three kinds of users

<table>
<tr>
<td width="33%" valign="top">

### Coaches
Run every client from one console: plans, check-ins, progress, payments. Clients join with a code you send them.

</td>
<td width="33%" valign="top">

### Gyms
One owner view across all trainers and their clients, with gym-wide leaderboards and fees split by trainer.

</td>
<td width="33%" valign="top">

### Solo athletes
Your own workouts, meals and progress, with full control over your plan. Coaches get a free personal space too.

</td>
</tr>
</table>

## What's inside

| | |
|---|---|
| **Workouts** | Templates, sets and PRs, cardio, home and bodyweight days, and a 184-exercise library |
| **Diet** | Per-meal macros and water. Type *"3 rotis, 1 katori dal, 2 eggs"* and AI estimates the macros. |
| **Progress** | Weight trends against goal, streaks, attendance and monthly leaderboards |
| **Health reports** | Upload blood reports and body-scan PDFs, and get trends over time with retest reminders |
| **Fees** | Plans, payment status, in-hand vs gym split and UPI pay links for clients |
| **Engagement** | Push reminders, streak points, and *Belle*, a friendly gym-buddy mascot |
| **Your brand** | The app shows the coach's or gym's name, with GainsHook in the background |

<div align="center">
<img src="images/ai_macros_result.jpg" width="31%" alt="AI meal-to-macros estimate" />
&nbsp;
<img src="images/solo_hero.jpg" width="31%" alt="Daily meals, water and macros log" />
&nbsp;
<img src="images/gym_dash.jpg" width="31%" alt="Gym owner dashboard" />
</div>

## Under the hood

![React](https://img.shields.io/badge/React-TypeScript-3178C6?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres-3ECF8E?logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000?logo=vercel)

- **Multi-tenant by design.** Every coach or gym is a workspace. Owners, trainers, assistants and clients get exactly the access their role allows, enforced in Postgres with row-level security, not only in the UI.
- **Installable PWA** with its own push notifications, so there's no app store to wait on.
- **AI features** run in Supabase Edge Functions, so model keys never reach the browser.

## Status

GainsHook is in **private preview**. Free trials: 30 days for solo athletes, 45 for coaches, 60 for gyms, with no card needed.

**Coaches and gym owners:** if you'd like early access, reach out at **gainshook.app@gmail.com**.

<div align="center">
<br />
<sub>Built by <a href="https://github.com/AbhijeetPanda02">Abhijeet Panda</a></sub>
</div>
