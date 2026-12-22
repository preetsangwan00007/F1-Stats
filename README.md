# Formula 1 Race Weekend Experience

A premium, responsive Formula 1 concept site built with plain HTML and CSS. It follows the supplied design direction: cinematic photography, a black-and-charcoal palette, racing-red highlights, condensed headings, ticket-style booking content, and mobile-friendly layouts.

## Included files

```text
apex-grid/
├── index.html
├── styles.css
└── assets/
    ├── hero-car.jpeg
    └── suzuka.jpeg
```

- `index.html` contains the full page and all working section links.
- `styles.css` contains every visual style, layout, animation, and responsive rule.
- The two files in `assets/` are copies of the images you supplied, used in the hero, garage, circuit, booking, and closing sections.

## Run locally in VS Code

1. Open the `apex-grid` folder in VS Code.
2. Open `index.html` in a browser, or install the **Live Server** VS Code extension and select **Go Live**.
3. Replace `hello@apexgrid.example` in `index.html` with your own email before publishing.

No JavaScript, Bootstrap, Tailwind, package installation, or build step is required. Google Fonts are used for the condensed racing typography; the site will use local fallback fonts if it is opened offline.

## Publish it on GitHub Pages

Create an empty GitHub repository named `apex-grid`. Do not add a second README when GitHub creates the repository, because this project already includes one.

From the VS Code terminal while you are inside the `apex-grid` folder, run:

```powershell
git init
git add .
git commit -m "Build Apex Grid landing page"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/apex-grid.git
git push -u origin main
```

Then, on GitHub:

1. Open the repository and choose **Settings**.
2. Select **Pages** in the sidebar.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder, then save.
5. GitHub will show your live link, normally `https://YOUR-USERNAME.github.io/apex-grid/`.

The site uses relative asset links, so it will work on GitHub Pages without any code changes.

## Edit the design

The main colors are at the top of `styles.css`:

```css
--black: #08090a;
--charcoal: #17181b;
--red: #ff3025;
--white: #f5f5f2;
```

Race entries are clearly marked as sample 2026 weekends. Update the dates, locations, price, email address, and social links before using the site publicly.
