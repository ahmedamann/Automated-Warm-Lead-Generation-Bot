# Automated Warm Lead Generation Bot

This n8n workflow automatically discovers and qualifies warm leads from multiple Reddit job-related subreddits. It aggregates posts, filters duplicates, uses AI to identify genuine hiring intent, and logs qualified leads into a Google Sheet.

## How It Works

1. **Triggers**
   - Runs every 15 minutes via **Schedule Trigger** (or manually via the manual trigger).

2. **Data Collection**
   - Fetches the latest 15 posts from:
     - `r/forhire`
     - `r/designjobs`
     - `r/techjobs`
   - All posts are merged into a single data stream.

3. **Duplicate Prevention**
   - Each post is stored in a Postgres table (`processed`).
   - Posts already seen (matching `post_id`) are skipped automatically.

4. **AI Lead Qualification**
   - Content is passed to a Groq-powered LLM for classification.
   - The model returns:
     - `is lead` (boolean)
     - `confidence score` (0–10)
     - `summary` (short AI-written description)

5. **Lead Extraction & Formatting**
   - Only posts classified as warm leads are transformed and prepared for export.

6. **Lead Logging**
   - Qualified leads are appended to a connected Google Sheet, including:
     - Timestamp  
     - Lead Title  
     - URL  
     - Source subreddit  
     - AI Summary  
     - Confidence Score  

## Purpose

This workflow turns Reddit job boards into an automated lead-generation engine—ideal for freelancers, agencies, and service providers looking to quickly identify and track real hiring opportunities.

## Requirements

- n8n instance  
- Reddit RSS access  
- Postgres database  
- Google Sheets credentials  
- Groq API key
