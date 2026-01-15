# Witch of Mountain Winds — Clean & Organic Eco‑Cosmetics

> **A premium, minimalist e‑commerce landing page showcasing natural, sustainable skincare.**

[Live Demo](https://VvynnykV.github.io/eco-cosmetics/) • [Design (Figma)](https://www.figma.com/design/Fz588JKGuPS2Bk21De4KE5/Brand-of-eco-cosmetics-_FE-students?node-id=21779-631&t=pcKte59a21tA3CgS-0)

---

## 🌿 Project Summary

**Witch of Mountain Winds** is a sophisticated landing page for a premium eco‑cosmetics brand. The project emphasizes clean design, accessibility, and sustainable product messaging. It demonstrates a modern front‑end workflow (Parcel, SCSS, linting) and a focus on performance and cross‑browser compatibility.

This repository contains the static front‑end code for the landing page, handcrafted UI components, and build scripts for local development and production deployment.

---

## 🔭 Live Preview

Open the live demo to explore the finished page:

* [https://VvynnykV.github.io/eco-cosmetics/](https://VvynnykV.github.io/eco-cosmetics/)

---

## 🎨 Design Reference

The UI/UX is implemented according to the provided Figma layout:

* Figma: [https://www.figma.com/design/Fz588JKGuPS2Bk21De4KE5/Brand-of-eco-cosmetics-_FE-students?node-id=21779-631&t=pcKte59a21tA3CgS-0](https://www.figma.com/design/Fz588JKGuPS2Bk21De4KE5/Brand-of-eco-cosmetics-_FE-students?node-id=21779-631&t=pcKte59a21tA3CgS-0)

---

## 🛠️ Tech Stack

**Core**

* HTML5 — semantic, accessible markup
* CSS3 / SCSS — SASS modules, variables, and mixins
* JavaScript (ES6+) — modular client‑side behavior

**Build & Tooling**

* Parcel (v2.12.0) — bundling and asset optimization
* Gulp-based boilerplate — development workflow (optional)

**Quality & Style**

* ESLint — JavaScript linting
* Stylelint (v16.7.0) — SCSS linting
* LintHTML — HTML validation
* Prettier — code formatting
* BEM — CSS naming convention for maintainability

**Deployment**

* GitHub Pages — CI/CD for static hosting

---

## ⚡ Key Features

* **Responsive & Adaptive Layout**: Mobile (320px) → Tablet (768px) → Desktop (1440px).
* **Modern Product Grid**: Minimal and elegant catalog for cleansers, toners, serums, and more.
* **Interactive Navigation**: Smooth scroll, sticky header, and hamburger menu for mobile.
* **Custom UI Components**: Sliders, product cards with hover states, and lightweight modals.
* **Performance Optimized**: Bundled and compressed assets; optimized images for fast loading.
* **Cross‑Browser Tested**: Chrome, Firefox, Safari, Edge (latest versions).
* **Accessibility Minded**: Semantic HTML, keyboard navigable menus, and visible focus states.

---

## 📁 Project Structure (example)

```
├─ public/                # Static assets, favicon, index.html
├─ src/
│  ├─ scss/               # SCSS partials, variables, mixins (BEM)
│  ├─ js/                 # ES6 modules, components, utilities
│  ├─ img/                # Optimized images and icons
│  └─ index.html
├─ .eslintrc.js
├─ .stylelintrc
├─ package.json
└─ README.md
```

---

## ⚙️ Getting Started

Clone the repository:

```bash
git clone https://github.com/VvynnykV/eco-cosmetics.git
cd eco-cosmetics
```

Install dependencies:

```bash
npm install
```

Run a local development server:

```bash
npm start
```

Build for production:

```bash
npm run build
```

Deploy (GitHub Pages):

```bash
# example: if using gh-pages package or CI pipeline, follow your project setup
npm run deploy
```

---

## 🧰 Scripts (common)

* `npm start` — start dev server with HMR
* `npm run build` — build optimized production bundle
* `npm run lint` — run linters (ESLint, Stylelint, HTML)
* `npm run format` — run Prettier across the codebase
* `npm run deploy` — deploy to GitHub Pages (configure as needed)

> Adjust command names to match your `package.json`.

---

## 🔍 Code Quality & Conventions

* Follow **BEM** for class naming and componentization.
* Keep components small and reusable (separate styles per block).
* Use `:focus-visible` and ARIA attributes to improve accessibility.
* Run linters and formatters before opening PRs.

---

## 🤝 Contributing

Contributions are welcome. Suggested workflow:

1. Fork the repo and create a feature branch: `git checkout -b feat/your-feature`
2. Install dependencies and run linters locally
3. Commit changes with clear messages
4. Open a pull request describing the change and testing steps

Please follow the established code style and keep commits atomic.

---



## ✉️ Contact & Author

**Author:** VvynnykV

* GitHub: [https://github.com/VvynnykV](https://github.com/VvynnykV)
* Live demo: [https://VvynnykV.github.io/eco-cosmetics/](https://VvynnykV.github.io/eco-cosmetics/)

---

## Acknowledgements

* Design and branding inspiration from the provided Figma file.
* Parcel, SASS, and the open source tooling that made this project possible.

---

