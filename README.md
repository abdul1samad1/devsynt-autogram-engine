# DevSynt AutoGram Engine

An n8n workflow that turns a folder of images into scheduled, AI-captioned Instagram posts with zero manual work after setup. Built as part of the DevSynt AI Engineer Internship.

## Overview

This workflow automates the full pipeline of turning raw images into published social content: it watches a Google Drive folder for new images, checks Supabase to avoid re-posting the same image twice, uploads the image to Supabase Storage to get a public URL, generates a caption and hashtags using the Gemini API, publishes the post to Instagram, and logs the result back into Supabase.

## How It Works

1. **Google Drive Trigger** — Watches a specific Drive folder and fires whenever a new image is added.
2. **Duplicate Check (Supabase)** — Queries a Supabase tracking table to confirm the image hasn't already been posted.
3. **Supabase Storage Upload** — Uploads the image to a public Supabase Storage bucket and generates a public URL (required by Instagram's API, which only accepts image URLs, not file uploads).
4. **AI Captioning (Gemini API)** — Sends the image to Gemini and generates a caption with relevant hashtags.
5. **Instagram Publishing** — Uses the Instagram Graph API in two steps:
   - Creates a media container with the image URL and caption
   - Publishes the container to the connected Instagram Business account
6. **Log to Supabase** — Records the posted image, caption, and post URL back into the tracking table so it's never posted again.
7. **Schedule Trigger** — Runs automatically on a recurring schedule, requiring no manual intervention.

## Tech Stack

- **n8n** — workflow orchestration
- **Google Drive API** (OAuth2) — image source
- **Supabase** (Postgres + Storage) — duplicate tracking and public image hosting
- **Google Gemini API** — AI-generated captions and hashtags
- **Instagram Graph API** (via Meta Developer App + Facebook Page) — publishing

## Why This Stack

- **Instagram** was chosen over LinkedIn and TikTok because, once linked through a Facebook Page and Meta Business Suite, it supports posting to your own account in Development Mode without requiring Meta's full multi-week app review — TikTok's Content Posting API and LinkedIn's Company Page posting both require a comparable review process with less flexibility for a personal project on a deadline.
- **Gemini** was reused from a previous project since the API key and Google Cloud project setup were already in place, avoiding unnecessary new account setup.
- **Supabase** was chosen for its combined Postgres database and public object storage in a single free-tier service, avoiding the need for two separate tools.

## Setup

### 1. Google Drive
1. Create a Google Cloud project (or reuse an existing one) and enable the Google Drive API.
2. Configure the OAuth consent screen (External, Testing mode is sufficient for personal use) and add your own email as a test user.
3. Create an OAuth Client ID (Web application type) with redirect URI `http://localhost:5678/rest/oauth2-credential/callback`.
4. Add the Client ID and Secret to n8n's Google Drive credential and authorize.
5. Create a Drive folder to hold source images and select it in the trigger node.

### 2. Supabase
1. Create a free Supabase project.
2. Create a tracking table (e.g. `posted_images`) with columns for filename, posted date, caption, and post URL.
3. Create a public storage bucket for images.
4. Copy the Supabase project URL and API key into n8n's Supabase credential.

### 3. Instagram / Meta
1. Create a Facebook Page and convert an Instagram account to Professional (Business or Creator).
2. Link the Instagram account to the Facebook Page via Meta Business Suite.
3. Create a Meta Developer App, add the "Manage messaging & content on Instagram" use case, and add the required permissions (`instagram_basic`, `instagram_content_publish`, `pages_show_list`, `pages_read_engagement`).
4. Generate a User Access Token via Graph API Explorer with those permissions, then exchange it for a long-lived token (~60 days).
5. Retrieve the Instagram Business Account ID linked to the Facebook Page.
6. Add the long-lived token and Instagram Business Account ID to the relevant n8n HTTP Request nodes.

### 4. Gemini
1. Get a free API key from Google AI Studio.
2. Add it to the HTTP Request node calling the Gemini API for caption generation.

### 5. Activate
Once all credentials are connected and the workflow has been tested manually, replace the manual trigger with a Schedule node and activate the workflow.

## Notes

- Instagram's API only accepts publicly accessible image URLs, which is why Supabase Storage sits between Google Drive and Instagram in the pipeline rather than posting directly from Drive.
- Access tokens for the Instagram Graph API are long-lived (~60 days) but not permanent — they will need to be refreshed periodically for long-running deployments.
- Development Mode on the Meta Developer App restricts posting to accounts with a role on the app (owner, admin, or tester) — this is sufficient for a personal/demo deployment but would require Meta's App Review process to post on behalf of other users' accounts in production.
