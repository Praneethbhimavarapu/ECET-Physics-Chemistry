# AP ECET 2026 — Mock Test Portal

A free, offline-capable mock test portal for AP ECET 2026 (Diploma Holders in Engineering). Covers **Physics** and **Chemistry** with 100 questions each, timed at 90 minutes — no server or database required.

---

## 📁 File Structure

```
apecet-website/
├── index.html       ← Main app (all-in-one: HTML + CSS + JS + questions)
├── robots.txt       ← Search engine crawler rules
├── sitemap.xml      ← Site map for SEO (update your domain)
├── netlify.toml     ← Netlify deployment config
├── vercel.json      ← Vercel deployment config
└── README.md        ← This file
```

---

## 🚀 Deployment Options

### Option 1 — Netlify (Recommended, Free)

1. Go to [netlify.com](https://netlify.com) and sign up / log in
2. Drag and drop this entire folder onto the Netlify dashboard
3. Your site goes live instantly with a `.netlify.app` URL
4. Optionally connect a custom domain in Site Settings → Domain Management

### Option 2 — Vercel (Free)

1. Go to [vercel.com](https://vercel.com) and sign up / log in
2. Install Vercel CLI: `npm i -g vercel`
3. Run `vercel` inside this folder and follow the prompts
4. Or use the Vercel dashboard → Import Project → Upload folder

### Option 3 — GitHub Pages (Free)

1. Create a new GitHub repository
2. Push all files to the `main` branch
3. Go to Settings → Pages → Source: `main` branch, `/ (root)`
4. Your site will be live at `https://yourusername.github.io/repo-name`

### Option 4 — Local / Self-hosted

Just open `index.html` in any browser — no server needed. The app is fully self-contained.

For a local server: `npx serve .` or `python -m http.server 8080`

---

## ✏️ Customisation

- **Update domain**: Replace `https://your-domain.com` in `sitemap.xml` and `robots.txt` with your actual URL.
- **Add more questions**: Edit the `PHY_QUESTIONS` or `CHE_QUESTIONS` arrays inside `index.html`.
- **Change time limit**: Find `timeLeft = 90 * 60` in `index.html` and update the `90`.

---

## 📋 Features

- ✅ 100 Physics questions across 7 units
- ✅ 100 Chemistry questions across 10 units
- ✅ 90-minute countdown timer
- ✅ Question navigator palette
- ✅ Answer review with correct / wrong / skipped filters
- ✅ Score ring with percentage
- ✅ No login, no backend, no tracking — fully private
- ✅ Mobile responsive

---

## 📜 Syllabus Covered

**Physics:** Units & Dimensions · Vectors · Kinematics · Work Power Energy · Acoustics · Heat · Modern Physics

**Chemistry:** Atomic Structure · Chemical Bonding · Solutions · Acids & Bases · Electrochemistry · Water Technology · Corrosion · Polymers · Fuels · Environmental Chemistry

---

*Built for AP ECET 2026 aspirants. Best of luck! 🎓*
