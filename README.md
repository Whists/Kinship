# Kinship PWA v2 — Family Tree & Chat Starter

Mobile-first React + Vite + Supabase starter app with:
- Magic-link sign-in (`AuthScreen.tsx`)
- Family tree view with `Linked` badges for cross-family relatives (`TreeView.tsx`)
- Cross-family link request modal & admin approval flow (`LinkRequestModal.tsx`, `LinksTab.tsx`)
- Realtime family group chat (`ChatTab.tsx`)
- Postgres RLS `SELECT` policies for `persons` and `relationships` across approved links (`supabase/schema.sql`)

## Quick Start

1. Copy `.env.example` to `.env.local` and fill in your Supabase project URL and anon key.
2. Run `supabase/schema.sql` in the Supabase SQL Editor.
3. Install dependencies and start the dev server:
   ```bash
   npm install
   npm run dev
   ```
