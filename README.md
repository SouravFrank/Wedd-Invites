# Wedd-Invites 💍

A growing catalog of beautiful, static HTML wedding invitation templates. Each design is a complete, self-contained invitation — zero dependencies, no build step, ready to customize and deploy.

## 📚 Template Catalog

| Template | Style | Features |
|----------|-------|----------|
| `template-classic.html` | Classic elegant with floral accents | Timeless, romantic, serif typography |
| `template-modern.html` | Clean minimalist with photo gallery | Modern, spacious, image-focused |
| `template-interactive.html` | Interactive with music & animations | Engaging, animated, multimedia-rich |

*More templates added regularly — check the repo root for latest additions.*

## ✨ Core Features

- 🎨 **Multiple Designs** - Distinct styles for different wedding vibes
- 📱 **Fully Responsive** - Mobile-first, works on any device
- 🎵 **Multimedia Ready** - Background music, photo galleries, videos
- 🖼️ **Optimized Assets** - WebP images, compressed audio for fast loading
- 🔗 **Zero Dependencies** - Pure HTML/CSS/JS, runs anywhere
- 🌐 **Deploy Anywhere** - GitHub Pages, Netlify, Vercel, Firebase, any static host
- 🎨 **Easy Customization** - CSS variables, well-organized code, clear comments

## 🚀 Quick Start

### Browse & Preview

```bash
# Clone the catalog
git clone https://github.com/SouravFrank/Wedd-Invites.git
cd Wedd-Invites

# Open any template directly in browser
open template-classic.html
```

### Customize a Template

1. **Pick a template** - Copy the HTML file (e.g., `cp template-classic.html my-wedding.html`)
2. **Edit content** - Replace names, date, venue, story text
3. **Swap assets** - Add your photos to `assets/`, update references
4. **Tweak colors** - Modify CSS variables at the top of the file
5. **Deploy** - Push to GitHub Pages, drag to Netlify, or upload anywhere

### Deploy to GitHub Pages

1. Go to **Settings → Pages** in your forked repository
2. Select **Deploy from branch** → `main` → `/ (root)`
3. Live at `https://yourusername.github.io/Wedd-Invites/`

### Deploy to Netlify/Vercel

Drag & drop the folder, or connect the repo — zero config needed.

## 📂 Project Structure

```
Wedd-Invites/
├── template-classic.html       # Classic elegant template
├── template-modern.html        # Modern minimalist template
├── template-interactive.html   # Interactive multimedia template
├── assets/
│   ├── placeholder-bride.webp  # Placeholder bride photo
│   ├── placeholder-groom.webp  # Placeholder groom photo
│   ├── placeholder-music.mp3   # Placeholder background music
│   └── placeholder-music.ogg   # OGG fallback
└── README.md
```

## 🎨 Template Structure

Each template follows a consistent pattern for easy customization:

```html
<!-- CSS Variables (top of file) -->
<style>
  :root {
    --primary-color: #c9a962;      /* Gold accent */
    --secondary-color: #2d2d2d;    /* Dark text */
    --bg-color: #fdfbf7;           /* Cream background */
    --font-heading: 'Playfair Display', serif;
    --font-body: 'Inter', sans-serif;
  }
</style>

<!-- Content Sections -->
<section class="hero">           <!-- Names, date, tagline -->
<section class="story">          <!-- Couple's story -->
<section class="details">        <!-- Venue, time, dress code -->
<section class="gallery">        <!-- Photo grid -->
<section class="rsvp">           <!-- RSVP link/button -->
<section class="footer">         <!-- Thanks, contact -->
```

## 🛠️ Adding a New Template

1. Create `template-<name>.html` in root
2. Follow the structure above
3. Use CSS variables for theming
4. Reference assets from `assets/`
5. Add entry to the catalog table in this README
6. Test on mobile & desktop

## 📄 License

MIT License — free to use, modify, and distribute for personal or commercial projects.

## 🤝 Contributing

New templates welcome! PRs should:
- Be self-contained single HTML files
- Use CSS variables for easy theming
- Include responsive design
- Have optimized assets (< 100KB images, < 2MB audio)
- Follow the existing code style

## 💌 Contact

Sourav Frank - [@SouravFrank](https://github.com/SouravFrank)

Catalog: [https://github.com/SouravFrank/Wedd-Invites](https://github.com/SouravFrank/Wedd-Invites)

---

Built as a reusable template library for developers and couples alike.