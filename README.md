# CodeCraze

Premium code resources for developers — a single-page storefront that
showcases ready-to-use web tools, UI components and animations, each with a
live demo and a download link.

Built by **Tirth Kapatel** with plain HTML, CSS and JavaScript. No framework,
no build step: the whole site is one `index.html`.

## What's inside

- **Product showcase** — cards for 25+ mini-projects, including VoltVision,
  TaskFlow, SafePass, AirLink, InstaFrame, YT Grabber, BMI Calculator,
  QR Generator, Bio Generator, Snap2Pdf, a glassmorphism login page, 3D and
  cursor effects, games and loading animations.
- **Live demos** — most products link to a working demo hosted on GitHub
  Pages, so visitors can try before they download.
- **Downloads** — product source is shared through Google Drive download
  links on each card.
- **Dark / light theme** — a theme toggle in the header switches the whole
  page between dark and light mode.
- **About + contact** — mission section and a contact form (name, email,
  message) for questions and feedback.

## Run it locally

No install and no build step:

```bash
git clone https://github.com/Tirthkapatel/CodeCraze.git
cd CodeCraze
# open index.html in any modern browser, or serve it:
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project structure

```
CodeCraze/
├── index.html    # the entire site: markup, styles and script in one file
└── Favicon1.png  # site favicon
```

Product images and demo/download links are loaded from external hosts
(Dropbox images, GitHub Pages demos, Google Drive downloads), so an internet
connection is needed to see the page exactly as designed.

## Roadmap

- [ ] Move product data into a separate JSON file so cards are data-driven
- [ ] Add search / category filter for the product grid
- [ ] Self-host product images instead of hotlinking

---

Built by [Tirth Kapatel](https://github.com/Tirthkapatel).
