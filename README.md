# Shambhu.dev — Portfolio

A single-page portfolio with a full Star Wars–inspired intro — fading tagline, scrolling opening crawl, animated starfield with parallax — followed by an editorial, antique-gold themed main site.

**Live demo:** _add your GitHub Pages link here once deployed_

---

## Features

- **Cinematic intro** — tagline fade → classic scrolling crawl (skippable), in the original bold gold Star Wars-style typography
- **Animated background** — twinkling stars, drifting moons, nebula glow, film grain texture, vignette, subtle mouse-parallax
- **Custom cursor glow** on desktop
- **Editorial main design** — serif display type, mono labels, Roman-numeral chapter markers, refined dossier-style panels with 3D tilt-on-hover
- **Fully responsive**, with a reduced-motion fallback for accessibility
- **Zero dependencies, zero build step** — one HTML file, plain CSS/JS, photo embedded directly (no separate image file needed)

## Sections

| Section | Content |
|---|---|
| Hero | Name, target roles, call-to-action |
| About Me | Bio + photo ID card |
| Skills | Languages, Web, Data Analytics, Data Science |
| Projects | FinGuard AI (capstone), Campus Grievance System, Tourist Safety Monitoring |
| Experience & Education | Timeline |
| Contact | Email, GitHub, LinkedIn |

## Tech Stack

- HTML5 / CSS3 (custom properties, clip-path, keyframe animations)
- Vanilla JavaScript (no libraries)
- Google Fonts: Orbitron (intro only), Cormorant Garamond, Space Mono, Manrope

## Project Structure

```
.
├── index.html      # entire site — markup, styles, script, and photo (base64) in one file
├── README.md
└── LICENSE
```

> Everything, including your photo, lives inside `index.html`. Nothing else is required to host it.

## Getting Started (run locally)

No installation needed. Either:

1. Double-click `index.html` to open it directly in your browser, **or**
2. Serve it locally:
   ```bash
   python3 -m http.server 8000
   ```
   Then open `http://localhost:8000`.

## Deploying to GitHub Pages

1. Create a new repository on GitHub (e.g. `portfolio`) — leave it empty.
2. From inside this project folder, run:
   ```bash
   git init
   git add .
   git commit -m "Initial commit — portfolio site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/portfolio.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder: `/ (root)` → **Save**.
4. Wait 1–2 minutes. Your site goes live at:
   ```
   https://<your-username>.github.io/portfolio/
   ```
5. Pin the repo on your GitHub profile, and add the live link to your bio, resume, and LinkedIn.

## Customization

- **Contact links** — update the email, GitHub, and LinkedIn links in the Contact section (`id="contact"`) in `index.html`.
- **Project repo link** — the FinGuard AI card links to `github.com/yourusername/finguard-ai` — update or remove.
- **Photo** — find `<img src="data:image/jpeg;base64,...">` inside the `.id-photo` block and replace the base64 string with your own (any base64-to-image converter tool works, or ask an AI assistant to re-embed a new photo for you).
- **Content** — About Me, Skills, Projects, and Timeline are plain HTML blocks inside `<main>` — edit the text directly.
- **Colors** — all colors are CSS variables at the top of the `<style>` block (`--gold`, `--blue`, `--bg`, etc.).

## License

MIT — free to use, modify, and share.

## Author

**Shambhu** — Final-year B.Tech CSE student, aspiring Data Analyst / Software Developer.
