# TutorHub

TutorHub is an Expo/React Native tutoring session app for Villanueva Campus.

## Features

- Browse eight campus tutoring sessions
- Search by subject or tutor
- Filter by subject category
- View session details and room information
- Book and cancel sessions
- Detect overlapping schedules
- Check in near the tutoring room using location
- Upload a profile photo
- Store profile and booking data locally with AsyncStorage
- Zustand search/filter state

## Run locally

```powershell
npm.cmd install
npx.cmd expo start
```

Scan the QR code with Expo Go or press `w` for web.

## Supabase

Run [supabase/schema.sql](supabase/schema.sql) in the Supabase SQL Editor to create the session and booking tables with row-level security. Add your project URL and anonymous key before replacing the local demo storage with the Supabase client.

## Tests

```powershell
npm.cmd test
npx.cmd tsc --noEmit
npx.cmd expo lint
```

## Required submission folders

- `src/app`: Expo Router screens
- `src/components`: reusable UI
- `src/context`: auth context
- `src/data`: sample tutoring sessions
- `src/hooks`: derived state hooks
- `src/services`: storage and data services
- `src/store`: Zustand filter store
- `src/types`: TypeScript models
- `src/utils`: schedule and distance helpers
- `supabase`: database schema
