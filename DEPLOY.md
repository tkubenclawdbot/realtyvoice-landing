# RealtyVoice AI - Deployment Guide

## Quick Deploy Options

### Option 1: Vercel (Recommended - Free)
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy (from this directory)
cd ~/clawd/projects/realtyvoice
vercel

# Follow prompts, then your site is live!
```

### Option 2: Netlify (Free)
```bash
# Install Netlify CLI
npm i -g netlify-cli

# Deploy
cd ~/clawd/projects/realtyvoice
netlify deploy --prod --dir=.
```

### Option 3: GitHub Pages (Free)
1. Create a new repo: `realtyvoice-landing`
2. Push this directory:
   ```bash
   cd ~/clawd/projects/realtyvoice
   git init
   git add .
   git commit -m "Initial landing page"
   git remote add origin https://github.com/YOUR_USERNAME/realtyvoice-landing.git
   git push -u origin main
   ```
3. Go to repo Settings → Pages → Deploy from main branch
4. Site will be at: `https://YOUR_USERNAME.github.io/realtyvoice-landing`

### Option 4: Drag & Drop
- **Vercel:** Go to vercel.com, drag the folder
- **Netlify:** Go to netlify.com/drop, drag the folder

## Files Included
- `index.html` - Main landing page (self-contained, no build needed)
- `agent-prompts.md` - AI agent conversation flows
- `agent-survey.md` - Customer validation survey
- `DEPLOY.md` - This file

## Custom Domain
After deploying, add a custom domain in Vercel/Netlify settings:
- Suggested: `realtyvoice.ai` or `realtyvoiceai.com`
- Check availability at Namecheap, Porkbun, or Cloudflare

## Analytics (Optional)
Add before `</head>`:
```html
<!-- Plausible Analytics (privacy-friendly) -->
<script defer data-domain="yourdomain.com" src="https://plausible.io/js/script.js"></script>
```

## Form Handling
The waitlist form currently has no backend. Options:
1. **Formspree:** Add `action="https://formspree.io/f/YOUR_ID"` to form
2. **Netlify Forms:** Add `netlify` attribute to form tag
3. **Google Forms:** Embed or redirect to Google Form

---
*Ready to deploy in under 5 minutes!*
