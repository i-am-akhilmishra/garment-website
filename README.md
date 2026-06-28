# ORAT — Garment Export House Website

A professional, multi-page static website for **ORAT** — a garment manufacturing and export house targeting foreign retail clients.

## Pages

| File | Page |
|------|------|
| `index.html` | Home — Hero, Stats, About Preview, Products, Why Us, Clients, Certs |
| `about.html` | About Us — Story, Capabilities, Values |
| `products.html` | Products — Apparel, Accessories, Home Textiles, Sustainable Range |
| `sustainability.html` | Sustainability — Pillars, Initiatives, Certifications |
| `contact.html` | Contact Us — Info Cards, Enquiry Form |
| `careers.html` | Careers — Benefits, Open Positions |
| `blog.html` | Blog — Featured Post, Article Grid, Newsletter |

## Tech Stack

- **HTML5 + CSS3 + Vanilla JavaScript** — no build tools needed
- **Google Fonts** — Cormorant Garamond (serif) + Inter (sans)
- **Responsive** — works on all screen sizes
- **Animations** — scroll-triggered fade animations, animated counters

## Deployment Options (Free)

### Option 1 — GitHub Pages (Recommended, FREE)
1. Go to your GitHub repo → Settings → Pages
2. Set Source: `main` branch, `/ (root)` folder
3. Click Save → your site goes live at `https://yourusername.github.io/garment-website/`
4. Point your purchased domain to this in the Custom Domain field

### Option 2 — Netlify (FREE)
1. Go to [netlify.com](https://netlify.com) → New Site from Git
2. Connect your GitHub repo
3. Deploy → Add your custom domain in Site Settings

### Option 3 — Vercel (FREE)
1. Go to [vercel.com](https://vercel.com) → Import Project
2. Select your GitHub repo → Deploy
3. Add your custom domain in Settings

## Customization Checklist

- [ ] Replace `ORAT` with your actual brand name throughout all HTML files
- [ ] Update address, phone, email in all footers and `contact.html`
- [ ] Add real product photos in `assets/` folder and update `<img>` tags
- [ ] Replace stat numbers with your actual figures
- [ ] Add your actual client logos
- [ ] Add your actual certifications
- [ ] Update the `about.html` founding story with real details
- [ ] Set up email for the contact form (use [EmailJS](https://emailjs.com) — free tier)
- [ ] Add Google Analytics tag before `</head>`
- [ ] Add Google Maps embed in `contact.html`

## Contact Form Email Setup (EmailJS — Free)

1. Sign up at [emailjs.com](https://emailjs.com)
2. Connect your Gmail or business email
3. Get your `Service ID`, `Template ID`, and `Public Key`
4. Replace the `setTimeout` simulation in `js/main.js` with the EmailJS send call:

```js
emailjs.send('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', {
  from_name: data.firstName + ' ' + data.lastName,
  from_email: data.email,
  company: data.company,
  message: data.message
}, 'YOUR_PUBLIC_KEY');
```

## Folder Structure

```
garment-website/
├── index.html
├── about.html
├── products.html
├── sustainability.html
├── contact.html
├── careers.html
├── blog.html
├── css/
│   └── style.css
├── js/
│   └── main.js
└── assets/
    ├── favicon.svg
    └── hero-bg.jpg       ← add your hero background image here
```

---

Built with care for ORAT. Ready for global clients.
