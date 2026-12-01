# A1TP — Coffee Curing Software for TallyPrime

Static landing page for **A1TP's Coffee Curing Solution for TallyPrime**, ready to deploy on GitHub Pages.

## Features
- Single-page responsive website (desktop & mobile)
- Built-in offline language switcher: **English**, **ಕನ್ನಡ (Kannada)**, **தமிழ் (Tamil)**, and **മലയാളം (Malayalam)**
- Interactive billing workflow tabs, FAQ accordion, and WhatsApp demo booking modal
- Zero external runtime dependencies

## Project Structure
```text
.
├── index.html                           # Main website
├── .nojekyll                            # Serves static files directly on GitHub Pages
├── .gitignore
├── .github/
│   └── workflows/
│       └── deploy-pages.yml             # Automatic GitHub Pages deployment on push to main
└── README.md
```

## Launch Live on GitHub Pages

Repository: `https://github.com/a1tp/A1tp-Landing-page.git`

1. **Push this project** from the project directory:
   ```bash
   git init -b main
   git add .
   git commit -m "Initial commit: A1TP Coffee Curing landing page"
   git remote add origin https://github.com/a1tp/A1tp-Landing-page.git
   git push -u origin main
   ```
2. **Enable GitHub Pages**:
   - Open https://github.com/a1tp/A1tp-Landing-page/settings/pages
   - Under **Build and deployment → Source**, choose **GitHub Actions** (recommended, uses `.github/workflows/deploy-pages.yml`) — or choose **Deploy from a branch** (`main` / `/ (root)`).
3. Once the workflow finishes, your site will be live at:
   `https://a1tp.github.io/A1tp-Landing-page/`

## Before Going Live
- Replace the placeholder customer testimonials in `index.html` with approved customer feedback.
- Update or remove the demo disclaimer notes in `index.html` if publishing the final production copy.
