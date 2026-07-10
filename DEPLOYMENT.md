# CreatorX Production Deployment Guide

This guide explains how to deploy the database migrations, Storage bucket configs, Edge Functions, and frontend React app for CreatorX.

---

## 1. Database & Migrations Deployment

We use **Supabase** for our backend database and authentication.

### Steps to Link and Deploy Migrations:
1. **Install Supabase CLI** (if not already installed):
   ```bash
   npm install -g supabase
   ```
2. **Login to your Supabase account**:
   ```bash
   supabase login
   ```
3. **Link your local project** to your remote Supabase project:
   ```bash
   supabase link --project-ref <your-supabase-project-id>
   ```
   *(You can find your Project Reference ID in your Supabase project settings dashboard).*
4. **Push all database migrations**:
   ```bash
   supabase db push
   ```
   This will execute all local SQL migrations (`001` through `007`) on your remote Supabase database instance.

---

## 2. Storage Bucket Configuration

For campaign cover image uploads and briefing attachments to function correctly, you must ensure the `campaign-covers` public storage bucket exists.

### Automatic Creation:
You can run this SQL in your Supabase Project **SQL Editor** to initialize the bucket and enable RLS policies:
```sql
insert into storage.buckets (id, name, public, file_size_limit, allowed_mime_types)
values (
  'campaign-covers',
  'campaign-covers',
  true,
  5242880, -- 5 MB limit
  array['image/jpeg', 'image/png', 'image/webp', 'application/pdf']
)
on conflict (id) do nothing;
```

---

## 3. Edge Functions Deployment

Deploy the server-side Supabase Edge Functions using the CLI:

### Deploy Commands:
```bash
supabase functions deploy delete-account
supabase functions deploy process-withdrawal
supabase functions deploy sync-submission-views
```

### Configure Secrets:
In your Supabase Dashboard, go to **Settings > API** and set the service role keys, or set secrets using the CLI:
```bash
supabase secrets set STRIPE_SECRET_KEY=your_key_here
```

---

## 4. React Frontend Deployment

The frontend can be built and deployed to hosts like **Vercel**, **Netlify**, or **GitHub Pages**.

### Environment Variables:
Make sure to add the following Environment Variables in your hosting provider's dashboard:
- `VITE_SUPABASE_URL`: `https://<your-project-id>.supabase.co`
- `VITE_SUPABASE_ANON_KEY`: `<your-anon-public-key>`

### Build & Deploy (Vercel CLI Example):
1. **Build the production bundle**:
   ```bash
   npm run build
   ```
2. **Deploy via Vercel**:
   ```bash
   npm install -g vercel
   vercel --prod
   ```
   Follow the prompts to link the project and deploy instantly.
