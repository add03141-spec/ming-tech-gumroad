# Ming Tech Kits — Gumroad Storefront

A fast, zero-build, pure HTML5 / CSS3 / Vanilla JS single-page digital storefront for **Ming Tech Kits** (Digital Kits & Source Packs), showcasing the four kits sold on **Gumroad**. Deployed on GitHub Pages.

Live URL:  
https://add03141-spec.github.io/ming-tech-gumroad/

Gumroad store profile:  
https://addictor68.gumroad.com/

## Products

### AI Agent & Prompt Kits

1. **AI Agent Production Starter & Prompt Kit** — $9 USD (one-time purchase, instant `.zip` download via Gumroad)  
   Gumroad: https://addictor68.gumroad.com/l/romwqs  
   Preview: `assets/pins/agent-fix-outputs-9.jpg`
2. **AI Content & SEO Automation Prompt Pack** — $9 USD (one-time purchase, instant `.zip` download via Gumroad)  
   Gumroad: https://addictor68.gumroad.com/l/cpedap  
   Preview: `assets/pins/ai-content-seo-pack-9.jpg`

### Web Utility & Micro-Tool Source Packs

3. **Web Converter & Utility Tools Source Pack** — $12 USD (one-time purchase, instant `.zip` download via Gumroad)  
   Gumroad: https://addictor68.gumroad.com/l/iffwhd  
   Preview: `assets/pins/web-tools-grid-12.jpg`
4. **Developer & SEO Micro-Tools Source Pack** — $12 USD (one-time purchase, instant `.zip` download via Gumroad)  
   Gumroad: https://addictor68.gumroad.com/l/micvdw  
   Preview: `assets/pins/dev-seo-micro-tools-12.jpg`

## Pin images (`assets/pins/`, 1000×1500 JPG)

| File | Product | Angle |
| --- | --- | --- |
| `agent-fix-outputs-9.jpg` | AI Agent Production Starter & Prompt Kit ($9) | Before / after comparison |
| `agent-ship-hours-9.jpg` | AI Agent Production Starter & Prompt Kit ($9) | What's inside / file list |
| `ai-content-seo-pack-9.jpg` | AI Content & SEO Automation Prompt Pack ($9) | Blog to Pins |
| `web-tools-grid-12.jpg` | Web Converter & Utility Tools Source Pack ($12) | 6-in-1 grid |
| `web-tools-no-ads-12.jpg` | Web Converter & Utility Tools Source Pack ($12) | No-ads comparison |
| `dev-seo-micro-tools-12.jpg` | Developer & SEO Micro-Tools Source Pack ($12) | 6-tool grid |

Public image URLs follow the pattern `https://add03141-spec.github.io/ming-tech-gumroad/assets/pins/<file>`.

## Structure

- `index.html` — Responsive landing page (brand header, hero, 4 product cards in two categories with Gumroad links, 6-image Pin Preview Gallery, why-buy-once, FAQ, footer)
- `css/style.css` — Crisp editorial design system (light slate surfaces, deep slate ink, slate-blue accent, rose CTAs), mobile-first for Pinterest traffic
- `js/main.js` — Mobile menu toggle and copyright year helper
- `favicon.svg` — Brand SVG favicon
- `robots.txt` & `sitemap.xml` — Basic SEO files
- `.nojekyll` — Direct static serving on GitHub Pages
- `assets/pins/` — All six Pin images (self-contained)

## Contact

Support: add03141@gmail.com

## Deployment

No build step required. Enable GitHub Pages in repository settings: **Source: Deploy from a branch**, **Branch: `main` / `(root)`**.
