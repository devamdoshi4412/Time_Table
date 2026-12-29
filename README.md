# Lecture Timetable

A weekly lecture timetable planner that works offline and can sync across devices. It is built with plain HTML, CSS and JavaScript, with no frameworks, build step or external libraries.

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Cloud sync setup](#cloud-sync-setup)
- [Deployment on Vercel](#deployment-on-vercel)
- [Usage](#usage)
- [Data and sync](#data-and-sync)
- [Security](#security)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)

## Features

**Timetable**
- Seven-day weekly view and a separate daily view, with today highlighted
- Entries sorted by time, using a 12-hour AM/PM clock
- One entry can repeat on several days
- Breaks and automatic free-period detection
- Completed, ongoing and upcoming status
- Overlap warnings and duplicate prevention

**Management**
- Add, view, edit, duplicate and delete entries
- Edit a whole recurring schedule or a single day
- Search by subject or faculty
- Colour coding by subject

**Dashboard**
- Total lectures and weekly hours
- Today's lecture count and the next lecture
- Today's timetable and a week overview

**Data**
- Automatic saving in the browser
- Optional sync through Supabase
- JSON export and import
- Print-friendly weekly timetable

**Interface**
- Dark theme, responsive on desktop, tablet and mobile
- Custom 404 view for unknown pages

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, vanilla JavaScript |
| Local storage | `localStorage` |
| Authentication and database | Supabase (Auth and Postgres, through the REST API) |
| Offline caching | Service worker |
| Hosting | Vercel (any static HTTPS host also works) |

## Project structure

```
.
├── index.html           # The application: markup, styles and script
├── sw.js                # Service worker for offline use when hosted
├── supabase-setup.sql   # Database table and security policy
└── README.md
```

## Getting started

To use the app locally, open `index.html` in a modern browser. No installation is needed. Adding and viewing lectures works without an internet connection.

## Cloud sync setup

Sync is optional.

1. Create a project at [supabase.com](https://supabase.com).
2. In the **SQL Editor**, run the contents of `supabase-setup.sql`.
3. Set your project's values near the top of the script in `index.html`:

   ```js
   const SUPABASE_URL = 'https://your-project.supabase.co';
   const SUPABASE_KEY = 'sb_publishable_...';
   ```

   If both are left empty, you can enter them on the app's **Settings** page instead.
4. In **Authentication → URL Configuration**, set **Site URL** to your deployed address.
5. Open the app, go to **Settings**, create an account and confirm it by email.
6. For personal use, turn off **Allow new users to sign up** once your account exists.

Supabase's built-in email service is meant for testing and only sends to members of your Supabase organisation. To let other people register, configure your own SMTP provider.

## Deployment on Vercel

**Without Git**

1. Put `index.html` and `sw.js` in one folder.
2. Drag the folder onto [vercel.com/drop](https://vercel.com/drop).
3. Name the project and select **Deploy**.

**From GitHub**

1. Push the project to a repository.
2. In Vercel, select **Add New → Project** and import the repository.
3. Leave the build settings empty and select **Deploy**.

After deploying, update the **Site URL** in Supabase.

## Usage

1. Select **Add Lecture**.
2. Enter the subject, start time and end time, and choose the days. Faculty, room and notes are optional.
3. Save. The entry appears on every selected day.

Use **Manage** to change entries and **Settings** for sync, backups and subject colours.

## Data and sync

- Every change is saved in the browser first.
- When signed in and online, changes upload automatically. The app also checks for updates about every 30 seconds while open.
- Changes made offline are merged when the connection returns. If two devices changed the same entry, the device that syncs later wins.
- Without sync, data stays in one browser and is lost if site data is cleared. Export a JSON backup regularly.

## Security

- Row Level Security limits each signed-in user to their own timetable.
- The publishable key is designed to be used in the browser. **Never** add a secret or `service_role` key to the project.
- A Content Security Policy limits data requests to Supabase.
- Text entered by users is escaped before display, and imported files are validated.
- The session is stored in the browser, so sign out on shared computers.

## Limitations

- Entries cannot run past midnight.
- The timetable repeats weekly; there are no date-specific classes or holidays.
- Completed and upcoming status follows a Monday to Sunday week.
- Opening the hosted app offline requires one earlier visit while online.
- Free Supabase projects may be paused after a period of low activity.

## Troubleshooting

| Problem | What to check |
|---|---|
| Confirmation email does not arrive | Check spam, and use an email that belongs to your Supabase organisation |
| Confirmation link opens the wrong page | Set **Site URL** in Supabase to your deployed address |
| Sync fails | Check your connection and that the Supabase project is not paused |
| Devices show different data | Sign in with the same account, then select **Sync now** |
| Offline mode does not work | Use the HTTPS address, and keep `index.html` and `sw.js` in the same folder |

## Author

Devam Doshi
