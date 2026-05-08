# Ice Guardians Media — Static Website

## Brand Colors
- Blue: #175EC3
- Gold: #FFDE52
- Background: #07142b

## Pages
- `index.html` — Homepage
- `episodes.html` — All Episodes
- `hosts.html` — Brett Hull & Kelly Chase bios
- `sponsors.html` — Sponsorship info & contact
- `merch.html` — Merch store (links to b-clutch.com)
- `sitemap.xml` — SEO sitemap
- `robots.txt` — Search engine instructions

## Deploying to Vercel

### Option A — Drag & Drop (easiest)
1. Go to vercel.com and log in
2. Click "Add New Project"
3. Click "Deploy from folder" or drag the entire `iceguardians` folder
4. Click Deploy — done!

### Option B — Via GitHub (recommended for ongoing updates)
1. Create a free GitHub account at github.com
2. Create a new repository called "iceguardians-website"
3. Upload all files to the repo
4. In Vercel, click "Add New Project" → Import from GitHub
5. Select the repo → Deploy

### Connecting your domain (iceguardiansmedia.com)
1. After deploying, go to your project in Vercel
2. Click "Settings" → "Domains"
3. Add `iceguardiansmedia.com`
4. Vercel gives you DNS records (two lines)
5. Log into your domain registrar (GoDaddy, Namecheap, etc.)
6. Update the DNS records with what Vercel provides
7. Wait 5–30 minutes — your domain now points to the new site!

## Updating Episodes
To add a new episode, open `episodes.html` and copy an existing `.ep-card` block,
updating the guest name, episode title, number, duration, and date.

## To Do Before Launch
- [ ] Add real OG image at /images/og-image.jpg (1200x630px)
- [ ] Add actual episode YouTube links to each ep-play button href
- [ ] Upload the IG logo PNG to /images/logo.png and reference in nav
- [ ] Update episode list with all current episodes
- [ ] Submit sitemap.xml to Google Search Console after launch
