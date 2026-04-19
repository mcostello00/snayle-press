# Snayle Press — Website

Brochure site for Snayle Press, an imprint of Snayle Industries.

Live at: [snaylepress.com](https://snaylepress.com)

---

## Structure

```
index.html          # Snayle Press publisher homepage
spanish/
  index.html        # Un semestre en la Ciudad de México — Spanish series page
```

### index.html — Publisher homepage

The Snayle Press institutional page. Positions the press as a language education publisher. Covers:
- What we publish (graded fiction, educator resources, multiple formats)
- Current series (Spanish live, French coming soon)
- Publishing philosophy
- Educator information and contact

### spanish/index.html — Spanish series page

The Un semestre en la Ciudad de México series landing page. Covers:
- All three published titles with cover images and Amazon links
- Series description and character information
- Educator features
- Direct Buy on Amazon links per book

---

## Adding pages

When the French series is ready:
- Create a `french/` folder
- Add `french/index.html` following the same structure as `spanish/index.html`
- Update `index.html` to remove the "coming soon" opacity on the French series entry and add a link to `/french`

---

## Deployment

Hosted on Cloudflare Pages. Deploys automatically on push to `main`.

No build step — plain HTML, CSS, and base64-embedded images. No dependencies, no node_modules, no package.json.

---

## Design

- Fonts: Playfair Display (headings) + Libre Baskerville (body) via Google Fonts
- Palette: Cream #F5F0E8 / Near-black #1A1612 / Burgundy #6B2D2D
- Full design documentation: BRAND_Snayle_Industries_v1.docx

---

## Contact

hello@snaylepress.com
