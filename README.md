# Maria Mindal — Portfolio

A museum-quality portfolio website for contemporary fine art photographer and Web3 artist **Maria Mindal**.

**Live site:** [mariamindal.art](https://mariamindal.art) (after DNS and GitHub Pages setup)

## Pages

| Page | Description |
|------|-------------|
| [Home](index.html) | Full-screen hero, artist introduction, featured artworks |
| [About](about.html) | Biography, artist statement, portraits |
| [Collections](collections.html) | NFT collections with artwork galleries |
| [Exhibitions](exhibitions.html) | Chronological exhibition timeline & publications |
| [CV](cv.html) | Professional CV with downloadable PDF |
| [Contact](contact.html) | Email, Instagram, marketplace links |

## Local Preview

No build step required — this is a static HTML/CSS/JS site.

```bash
# Option 1: Python
cd mariamindal.art
python3 -m http.server 8080

# Option 2: npx
npx serve .
```

Open [http://localhost:8080](http://localhost:8080)

## Deploy to GitHub Pages

### 1. Create a GitHub repository

```bash
cd mariamindal.art
git init
git add .
git commit -m "Initial portfolio website for Maria Mindal"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/mariamindal.art.git
git push -u origin main
```

### 2. Enable GitHub Pages

1. Go to your repository on GitHub
2. **Settings → Pages**
3. Under **Build and deployment**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` → `/ (root)`
4. Click **Save**

Your site will be available at `https://YOUR_USERNAME.github.io/mariamindal.art/` within a few minutes.

### 3. Custom domain (mariamindal.art)

A `CNAME` file is included with `mariamindal.art`.

1. In **Settings → Pages → Custom domain**, enter `mariamindal.art`
2. At your domain registrar, add DNS records:

   | Type | Name | Value |
   |------|------|-------|
   | A | @ | `185.199.108.153` |
   | A | @ | `185.199.109.153` |
   | A | @ | `185.199.110.153` |
   | A | @ | `185.199.111.153` |
   | CNAME | www | `YOUR_USERNAME.github.io` |

3. Enable **Enforce HTTPS** in GitHub Pages settings

## Project Structure

```
mariamindal.art/
├── index.html              # Home
├── about.html
├── collections.html
├── exhibitions.html
├── cv.html
├── contact.html
├── css/main.css            # Styles
├── js/
│   ├── data.js             # All site content
│   └── main.js             # Navigation, lightbox, animations
├── assets/
│   ├── images/
│   │   ├── artworks/       # Optimized artwork images
│   │   ├── exhibitions/    # Exhibition & press photos
│   │   └── portrait/       # Artist portraits & hero
│   └── CV.pdf              # Downloadable CV
├── CNAME                   # Custom domain
├── .nojekyll               # GitHub Pages config
└── README.md
```

## Updating Content

All text content lives in `js/data.js`:

- `BIOGRAPHY`, `ARTIST_STATEMENT` — About page source
- `COLLECTIONS` — Artwork collections with images and marketplace links
- `EXHIBITIONS` — Exhibition timeline
- `PUBLICATIONS` — Press features
- `MARKETPLACES` — NFT platform links

To add a new artwork, place the image in `assets/images/artworks/` and add an entry to the relevant collection in `data.js`.

## Technical Notes

- **Images:** Resized to max 1600px width; PNG artworks converted to JPEG for web performance
- **Accessibility:** Skip links, ARIA labels, keyboard-navigable lightbox, reduced-motion support
- **Responsive:** Mobile navigation, flexible grids, fluid typography
- **No dependencies:** Pure HTML/CSS/JS — no npm build required

## License

All artwork and content © Maria Mindal. All rights reserved.
