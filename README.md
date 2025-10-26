# AlotOfAds

Dark-themed, privacy-first ad-discovery MVP built with Next.js + Tailwind.

### To Deploy on Vercel
1. Go to [https://vercel.com/new](https://vercel.com/new)
2. Import this repository from your GitHub account (`Elikley-prog`)
3. Keep all defaults → click **Deploy**
4. After ~30 seconds your live site will be ready at  
   `https://alotofads.vercel.app`

---

## Tech
- **Next.js 15+**
- **Tailwind CSS**
- **Dark navy background, black cards**
- Placeholder ad grids for Google Ads & Ezoic (banner, sidebar, video)

---

## File tree

alotofads/
├─ app/
│ ├─ page.jsx # homepage with search bar
│ ├─ [topic]/page.jsx # dynamic topic ad page
│
├─ components/
│ ├─ Header.jsx
│ ├─ PrivacyBanner.jsx
│ ├─ AdNetworkSection.jsx
│
├─ public/
│ ├─ favicon.ico
│
├─ tailwind.config.js
├─ package.json
└─ README.md
---

### Features
- White bold **AlotOfAds** logo on dark-blue background  
- Search bar redirects to `/topic` pages  
- Privacy banner (no tracking / no personalization)  
- Two networks: **Google**, **Ezoic**  
- Each network has ad types: *Banner*, *Sidebar*, *Video*  
- Each ad type scrolls horizontally through placeholder ad cards  
- Fully responsive  

---

### Next Steps After Deploy
1. Go to your Vercel dashboard → **Settings → Domains** → add `alotofads.com` (optional).  
2. Replace placeholder ad `<div>`s with real ad-network scripts once approved.  
3. Adjust colors or fonts in `/app/globals.css` or Tailwind config.  
4. Add SEO and privacy pages later.

---

### Author
Built by **Elikley-prog** with guidance from ChatGPT (GPT-5).
