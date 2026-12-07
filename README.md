# Jarvis Landing Page

A single-file, static landing page for **Jarvis**, a voice-first AI desktop assistant for Windows, with support for macOS and Linux.

The page is one self-contained HTML file. It has no build step, no framework, and no local dependencies beyond Google Fonts.

## Contents

- [Overview](#overview)
- [Page sections](#page-sections)
- [Getting started](#getting-started)
- [Updating the release version](#updating-the-release-version)
- [Updating the download link](#updating-the-download-link)
- [Customizing the design](#customizing-the-design)
- [Accessibility](#accessibility)
- [Motion and performance](#motion-and-performance)
- [Browser support](#browser-support)
- [Deployment](#deployment)
- [Project structure](#project-structure)
- [License and ownership](#license-and-ownership)

## Overview

The page introduces Jarvis and walks visitors through what it does:

- Talking to the assistant by wake word, push-to-talk, or always-listening mode
- Choosing an AI model from OpenAI, Anthropic Claude, Google Gemini, OpenRouter, Groq, and others
- Voice recognition and synthesis options, including offline Whisper and Vosk
- Built-in skills, app launching, and optional computer control
- A full-screen overlay HUD (Ctrl + `)
- Five visual themes
- A Windows download with system requirements and a SmartScreen note

## Page sections

| # | Section | Purpose |
|---|---------|---------|
| 1 | Hero | Headline, tagline, download and "See features" buttons, platform labels, animated orb |
| 2 | Live demo | Simulated typed voice commands and replies in a HUD-style panel |
| 3 | Features | Three feature panels and six capability cards |
| 4 | Overlay | Animated walkthrough of the Ctrl + ` overlay with gauges, tasks, captures, and app launches |
| 5 | Themes | Tabbed preview of five themes, with keyboard navigation |
| 6 | Download | Windows download button, version label, requirements, and SmartScreen warning |
| 7 | End card | Closing call to action |

A fixed navigation bar at the top links to the demo, features, themes, and download sections.

## Getting started

No installation is needed.

1. Download or clone the repository.
2. Open `jarvis.html` in a modern browser.

To preview locally with a server, run any static server from the folder that contains the file, for example:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/jarvis.html`.

## Updating the release version

The version shown in the download section is set by one constant near the top of the `<script>` block:

```javascript
const APP_VERSION = "1.0.0"; // Update this constant for each release.
```

Change this value when you publish a new installer. The label in the download section updates automatically.

## Updating the download link

The download URL appears in four places: the hero, the download section, and the end card. Each one points to:

```
https://github.com/amartyakaware7/jarvis-releases/releases/latest/download/Jarvis-Setup.exe
```

Because it uses the `latest` path, the link stays current as long as the installer keeps the same file name. If you rename the installer, search the file for `Jarvis-Setup.exe` and update every match.

## Customizing the design

Colors, spacing, and easing live in CSS custom properties at the top of the `<style>` block:

| Variable | Default | Used for |
|----------|---------|----------|
| `--bg` | `#03060b` | Page background |
| `--cyan` | `#00e5ff` | Primary accent |
| `--blue` | `#2f6bff` | Secondary accent |
| `--amber` | `#ffb347` | Warm accent (theme preview, warnings) |
| `--text` | `#d7f3ff` | Body text |
| `--muted` | `#7d93a8` | Secondary text |
| `--glass` | `rgba(10, 22, 36, 0.55)` | Panel background |
| `--line` | `rgba(0, 229, 255, 0.12)` | Borders and dividers |
| `--ease` | `cubic-bezier(.2, .7, .1, 1)` | Default easing curve |
| `--pad` | `clamp(16px, 4vw, 64px)` | Horizontal page padding |
| `--max` | `1280px` | Maximum content width |

Change a value in one place and it updates across the page.

### Fonts

The page loads **Orbitron** (headings and labels) and **Inter** (body text) from Google Fonts. To change them, update the `<link>` tag in the `<head>` and the font-family values in the CSS.

## Accessibility

The page includes:

- Semantic landmarks (`header`, `nav`, `main`, `section`, `footer`) and labelled sections
- Keyboard support for the theme tabs (Arrow keys, Home, End)
- Visible focus outlines on interactive elements
- ARIA labels on icon-only buttons, gauges, and decorative-versus-meaningful graphics
- `aria-live` regions for the typed demo and the overlay
- Respect for `prefers-reduced-motion`, which turns off looping animations and shows final states

Test any changes with the keyboard and a screen reader before release.

## Motion and performance

- Animations use `transform` and `opacity` where possible to stay smooth.
- Scroll effects are throttled with `requestAnimationFrame`.
- Off-screen demos pause automatically using `IntersectionObserver`.
- Users who set reduced motion see the finished state without loops or typing effects.
- The grain and scanline overlays are fixed-position and pointer-free, so they do not block clicks.

The page uses `backdrop-filter` for its glass panels. On low-powered devices, you can reduce or remove these effects if scrolling feels slow.

## Browser support

Tested against current versions of Chrome, Edge, Firefox, and Safari. The page uses modern features including:

- CSS `@property` (for the animated gradient border)
- CSS `mask` and `backdrop-filter`
- `IntersectionObserver`
- `svh` viewport units (with a `vh` fallback)

Older browsers may show a plainer design or skip some animations, but the content stays readable.

## Deployment

Because the page is one static file, you can host it anywhere that serves HTML:

- **GitHub Pages:** push `jarvis.html` to a repository, rename it to `index.html`, and enable Pages in the repository settings.
- **Netlify or Vercel:** drag the folder into the dashboard or connect the repository.
- **Any web server:** upload the file to the web root.

Set the page title, description, and Open Graph tags in the `<head>` before publishing. The `og:image` tag is not set in this version. Add an image URL if you want link previews to show artwork.

## Project structure

```
.
├── jarvis.html     # The complete landing page (HTML, CSS, and JavaScript)
└── README.md       # This file
```

Inside `jarvis.html`:

1. `<head>`: meta tags, Google Fonts, and the `<style>` block
2. `<body>`: background layers, SVG symbol sprite, navigation, and `<main>` with the seven sections
3. `<footer>`
4. `<script>`: version label, nav state, parallax, reveal animations, the live demo, the overlay HUD, the theme tabs, and smooth scrolling

## License and ownership

© 2026 Amartya. All rights reserved.

This page and its contents belong to the owner. Do not reuse the design, copy, or code without permission.
