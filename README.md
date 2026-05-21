# Supabase CSV Example

A single HTML page that saves three text fields as a CSV file in Supabase Storage and reloads them on the next visit. Deploy on GitHub Pages or Netlify — no server needed.

## What it does

- Three text areas → saved as `textbox-data.csv` in your Supabase Storage bucket
- CSV format: one value per row in the first (only) column
- Auto-loads saved data on every page visit
- Credentials stored in `localStorage` — only entered once

## Setup (5 minutes)

### 1. Get your Anon Key

1. Open your Supabase dashboard → **Project Settings → API**
2. Copy the **anon public** key under *Project API Keys*

### 2. Create a Storage Bucket

1. In the Supabase dashboard go to **Storage → New Bucket**
2. Name it `csv-data` (or anything — you'll enter the name on first visit)
3. Leave it as **Private** (access is controlled by RLS policies below)

### 3. Set Storage Policies

In the bucket, go to **Policies** and create two policies for the `anon` role:

| Policy | Operation | Target roles | Definition |
|--------|-----------|--------------|------------|
| Allow anon read  | SELECT | anon | `true` |
| Allow anon write | INSERT, UPDATE | anon | `true` |

> For a personal/private tool you can also set the bucket to **Public** which automatically allows reads without a policy.

### 4. Open the Page

Open `index.html` in a browser (or deploy to GitHub Pages / Netlify):
- Enter your **Anon Key** and bucket name
- Click **Connect & Load**
- Credentials are saved in `localStorage` — next visit connects automatically

## Deploy to GitHub Pages

1. Push the `Supabase_example` folder (or repo root) to GitHub
2. **Settings → Pages → Source: main branch / root**
3. Visit the generated URL — no build step required

## Deploy to Netlify

Drag-and-drop the `Supabase_example` folder onto [netlify.com/drop](https://netlify.com/drop).

## CSV File Format

```
"Row 1 text value"
"Row 2 text value"
"Row 3 text value"
```

The file is stored at `csv-data/textbox-data.csv` in your Supabase project. You can download or inspect it anytime from the Supabase Storage dashboard.
