# NarrateBI v2 - Deployment Guide

## Overview
NarrateBI is an AI-powered report generator that uses Claude to transform raw metrics into compelling narratives.

## Architecture
- **Frontend**: HTML/JavaScript (single-page app)
- **Backend**: Vercel Serverless Functions (`/api/generate.js`)
- **AI**: Claude API (via Anthropic)

## Deployment to Vercel

### Step 1: Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit: NarrateBI v2"
git remote add origin https://github.com/YOUR_USERNAME/narrate-bi.git
git push -u origin main
```

### Step 2: Connect to Vercel
1. Go to [vercel.com](https://vercel.com)
2. Click "Add New..." → "Project"
3. Select your GitHub repository
4. Click "Import"

### Step 3: Set Environment Variables
1. In Vercel project settings → "Environment Variables"
2. Add:
   - **Key**: `ANTHROPIC_API_KEY`
   - **Value**: Your API key from [console.anthropic.com](https://console.anthropic.com)
3. Click "Save"

### Step 4: Deploy
1. Click "Deploy"
2. Wait for deployment to complete
3. Your app will be live at `https://your-project.vercel.app`

## Local Development

You can run locally to test before deploying:

```bash
# Using Vercel CLI (recommended)
npm i -g vercel
vercel dev

# Then visit http://localhost:3000
```

The app will automatically call `/api/generate` for report generation.

## Features
- ✅ CSV/Excel file import
- ✅ Multiple report tones (formal, casual, technical)
- ✅ Custom audience targeting
- ✅ Real-time streaming responses
- ✅ Report history and saving
- ✅ Team workspace (with Supabase)

## Security
- API key is **never** exposed to the browser
- All requests go through your Vercel backend
- Environment variables are secure and private

## Troubleshooting

### "Network error - check your API key"
- ✓ Make sure environment variable `ANTHROPIC_API_KEY` is set on Vercel
- ✓ Verify the API key is valid at console.anthropic.com
- ✓ Redeploy after adding environment variable

### "405 Method Not Allowed"
- ✓ Make sure you're sending a POST request
- ✓ Verify the endpoint is `/api/generate`

### "API key not configured on server"
- ✓ The `ANTHROPIC_API_KEY` environment variable is not set
- ✓ Go to Vercel project settings and add it

## Support
For issues or questions, open an issue on GitHub.

---

**Happy narrating! 🎯**
