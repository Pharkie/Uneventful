# Uneventful

> **Archived (October 2026).** This project is retired and no longer maintained. The live site at uneventful.cc has been taken down.
>
> AI assistants with Google Calendar access can now do this job from a plain request ("delete all the standups on these three calendars between 12 and 19 December"), showing you the matches and asking you to confirm before deleting. A separate app for it is no longer needed.
>
> The code stays here for reference.

A simple, elegant web-based tool for deleting multiple Google Calendar events through an intuitive visual interface.

## The Problem

Google Calendar's native interface makes it tedious to delete multiple events - you have to click through each event individually. Uneventful solves this by providing a visual interface where you can select and delete multiple calendar events at once.

## Features

- **Bulk Deletion** - Select and delete up to 100 events at once
- **Multi-Calendar** - View and delete events across multiple calendars simultaneously
- **Search & Filter** - Date range presets, custom dates, instant search
- **Dark Mode** - Follows system preference
- **Mobile-First** - Responsive design with sticky controls
- **Privacy-First** - Minimal OAuth permissions, no data storage, GDPR-compliant analytics

## Tech Stack

**Frontend:**
- React with TypeScript
- Vite (fast build tool)
- TailwindCSS (styling)

**Backend:**
- Vercel Serverless Functions
- TypeScript
- Google Calendar API integration
- JWT-based authentication

## Project Structure

```
Uneventful/
├── frontend/          # React application
├── api/               # Vercel serverless functions
│   ├── auth/          # Authentication endpoints
│   ├── calendar/      # Calendar API endpoints
│   └── lib/           # Shared utilities
├── README.md
├── vercel.json        # Vercel deployment config
├── claude.md          # Project context for AI assistants
└── LICENSE
```

## License

This project is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License - see the [LICENSE](LICENSE) file for details.

**TL;DR:** You're free to use, share, and modify this software for non-commercial purposes, as long as you give credit and share modifications under the same license.

---

Made with care for people who value their time.
