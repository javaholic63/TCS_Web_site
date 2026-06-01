# TCS Digital Commerce — Website

A responsive, static marketing site for TCS Digital Commerce, a Shopify Partner ecommerce agency.

## Pages
- **index.html** — Home (hero, stats, services overview, process, testimonial, CTA)
- **services.html** — Services (detailed offerings, process, engagement models)
- **team.html** — Team (member cards, culture/values, careers)

## Structure
```
TCS_Web_site/
├── index.html
├── services.html
├── team.html
└── assets/
    ├── css/styles.css     # All styling, brand palette, responsive rules
    ├── js/main.js         # Mobile nav, scroll reveal, footer year
    └── images/logo.jpg    # Brand logo (copied from logo_v2.JPG)
```

## Brand
- Palette derived from the logo: navy `#0a2a66` → blue `#1565d8` → electric blue `#2b8aff`
- Font: Inter (Google Fonts), with system-font fallback
- Fully responsive (desktop, tablet, mobile) with an accessible mobile menu

## Run locally
It's a static site — just open `index.html` in a browser, or serve it:

```powershell
# Option 1: open directly
start index.html

# Option 2: simple local server (if Python is installed)
python -m http.server 8000
# then visit http://localhost:8000
```

## Customize
- **Logo**: replace `assets/images/logo.jpg`
- **Colors**: edit the CSS variables in `:root` at the top of `assets/css/styles.css`
- **Content**: edit text directly in the HTML files
- **Contact details / team members**: update placeholders (email, phone, names, photos)

### Placeholders to replace before going live
- Email: `hello@tcsdigitalcommerce.com`, `careers@tcsdigitalcommerce.com`
- Phone: `+1 (000) 000-0000`
- Team names, roles, bios, and social links
- Stats and testimonial on the home page
