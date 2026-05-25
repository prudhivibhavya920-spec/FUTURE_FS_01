# ✦ Bhavya Sri Prudhivi — Personal Portfolio

A premium, dark-themed personal portfolio website for **Bhavya Sri Prudhivi** — Full Stack Developer & CS Student.

🔗 **Live Demo:** [bhavyasriprudhivi.github.io](https://bhavyasriprudhivi.github.io) *(after deploying)*

---

## 🌟 Features

- **Custom Cursor** — Animated gold cursor with a trailing ring
- **Particle Background** — Floating gold & white ambient particles (canvas)
- **Scroll Progress Bar** — Gold gradient bar at the top of the page
- **Typing Animation** — Rotating role titles in the hero section
- **Smooth Scroll Reveal** — Sections fade-in on scroll via IntersectionObserver
- **3D Project Cards** — Mouse-tracked perspective tilt on project cards
- **Skill Bars** — Animated progress bars triggered on scroll
- **Certification Orbit** — SVG orbital diagram for certifications (desktop)
- **Contact Form** — Formspree-powered contact form with success state
- **Fully Responsive** — Mobile-first, hamburger nav on small screens

---

## 📁 Project Structure

```
bhavya-portfolio/
├── index.html        # Complete single-file portfolio
├── README.md         # This file
└── .gitignore        # Standard ignore rules
```

> Everything — HTML, CSS, and JS — lives in `index.html`. No frameworks, no build tools, no dependencies to install.

---

## 🎨 Design System

| Token          | Value                                |
|----------------|--------------------------------------|
| Background     | `#08080A` (near black)               |
| Primary Gold   | `#D4AF37`                            |
| Bright Gold    | `#FFD700`                            |
| Dark Gold      | `#B8960C`                            |
| Display Font   | Cormorant Garamond (serif)           |
| Mono Font      | Space Mono                           |
| Body Font      | Outfit (sans-serif)                  |

---

## 📄 Sections

| # | Section | Description |
|---|---------|-------------|
| 1 | **Hero** | Name, typing animation, bio, CTA buttons, photo |
| 2 | **About** | Personal story, stats (GPA, projects, certifications) |
| 3 | **Skills** | Animated skill nodes with progress bars |
| 4 | **Projects** | Crop AI & Lung Cancer Prediction with 3D tilt cards |
| 5 | **Education** | Timeline journey (School → Junior College → B.Tech) |
| 6 | **Certifications** | Orbital diagram with IBM, Cisco, Scalar credentials |
| 7 | **Contact** | Links (LinkedIn, GitHub, Email) + contact form |

---

## 🚀 Running Locally

### VS Code — Live Server (Recommended)
1. Open the project folder in VS Code
2. Install the **Live Server** extension (if not already)
3. Right-click `index.html` → **Open with Live Server**
4. Opens at `http://127.0.0.1:5500`

### Browser Direct
1. Double-click `index.html` — opens instantly in your browser

---

## ⚙️ Setup — Before Deploying

### 1. Add Your Photo
Replace the placeholder `<img>` in the hero section with your actual photo:
```html
<img src="your-photo.jpg" alt="Bhavya Sri Prudhivi" />
```
Or host it on a CDN and use the URL directly.

### 2. Connect the Contact Form
The form uses [Formspree](https://formspree.io) (free tier: 50 submissions/month):
1. Go to [formspree.io](https://formspree.io) and create a free account
2. Create a new form — you'll get a unique ID like `xpzgkqrb`
3. Replace `YOUR_FORM_ID` in `index.html`:
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

### 3. Update Social Links
Find and replace the placeholder links:
```html
<a href="https://github.com/bhavyasriprudhivi" target="_blank">
<a href="https://linkedin.com/in/bhavyasriprudhivi" target="_blank">
```

---

## 🌍 Deploy on GitHub Pages (Free)

```bash
# 1. Initialize git
git init

# 2. Stage all files
git add .

# 3. Commit
git commit -m "Initial commit — Bhavya Sri Prudhivi Portfolio"

# 4. Set branch to main
git branch -M main

# 5. Add remote (replace with your GitHub username)
git remote add origin https://github.com/bhavyasriprudhivi/bhavyasriprudhivi.github.io.git

# 6. Push
git push -u origin main
```

> **Pro Tip:** Name your repo exactly `bhavyasriprudhivi.github.io` and your site goes live at `https://bhavyasriprudhivi.github.io` automatically — no extra config.

For any other repo name: **Settings → Pages → Source: main / root → Save**

---

## 📦 External Dependencies (CDN — no install needed)

| Library | Purpose |
|---------|---------|
| Google Fonts | Cormorant Garamond, Space Mono, Outfit |
| Formspree | Contact form backend (free) |

---

## 📝 Quick Customization Guide

| What | Where in `index.html` |
|---|---|
| Name & bio | Hero + About sections |
| Profile photo | `<img>` inside `.hero-photo-frame` |
| Skill percentages | `data-pct` on each `.skill-bar` |
| Projects | `.project-card` blocks |
| Education | `.edu-item` blocks |
| Certifications | `.cert-item` + `.cert-card-mobile` blocks |
| Colors | `:root` variables at top of `<style>` |
| Social links | Contact section anchors |

---

*Built with pure HTML · CSS · JavaScript — zero frameworks, zero build steps*  
*Crafted with ♥ by Bhavya Sri Prudhivi*
