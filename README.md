# FSD Frontend Education Program

An educational/starter frontend project built on Webpack 5 for rapid development of static websites and landing pages without heavy frameworks (React, Vue, Svelte).

---

## 🛠 Tech Stack

| Category         | Tools                                                    |
| ---------------- | -------------------------------------------------------- |
| **Bundler**      | Webpack 5, webpack-cli, webpack-dev-server               |
| **Templating**   | Pug (instead of HTML)                                    |
| **Styles**       | SCSS (Sass), PostCSS (Autoprefixer), BEM methodology     |
| **JavaScript**   | ES6+, Babel (@babel/preset-env)                          |
| **Optimization** | Terser (JS), Optimize CSS Assets, MiniCssExtractPlugin   |
| **Code Quality** | Stylelint (SCSS), ESLint-ready configuration             |
| **Dev Server**   | BrowserSync (port 4000) + webpack-dev-server (port 8080) |
| **Fonts**        | Montserrat (Regular, Bold) — local in `src/font/`        |

---

## 📁 Project Structure

```
FSD-frontend-education-program/
├── dist/                    # Production build (generated automatically)
├── src/
│   ├── pug/
│   │   ├── pages/           # Site pages (entry points)
│   │   │   └── index.pug
│   │   ├── layout/
│   │   │   └── default.pug  # Base template (layout)
│   │   └── includes/        # Reusable components
│   │       ├── header.pug
│   │       ├── footer.pug
│   │       └── FormAuthorization.pug
│   ├── scss/
│   │   ├── style.scss       # Main stylesheet (entry point)
│   │   ├── _vars.scss       # Variables (colors, spacing, breakpoints)
│   │   ├── _settings.scss   # Settings (reset, base styles)
│   │   ├── _mixins.scss     # Mixins (fonts, breakpoint, burger menu)
│   │   ├── _simple-grid.scss# Simple grid system
│   │   ├── _font.scss       # Font imports
│   │   ├── mixins/          # Additional mixins
│   │   │   ├── _font-face.scss
│   │   │   ├── _burger.scss
│   │   │   └── _breakpoint.scss
│   │   ├── blocks/          # BEM blocks (components)
│   │   │   ├── navbar.scss
│   │   │   ├── header.scss
│   │   │   ├── footer.scss
│   │   │   └── btn.scss
│   │   └── vendor/
│   │       └── reset.scss   # CSS Reset
│   ├── js/
│   │   └── script.js        # Main JS file
│   ├── font/                # Local fonts (woff, ttf, svg)
│   ├── img/                 # Images (Logo.svg, etc.)
│   └── index.js             # Webpack entry point (imports js + scss)
├── webpack.config.js        # Webpack configuration
├── package.json
├── package-lock.json
└── README.md
```

### Development Commands

| Command         | Description                                                                 |
| --------------- | --------------------------------------------------------------------------- |
| `npm run dev`   | Development build to `dist/` (source-map, no hashes)                        |
| `npm run build` | **Production build** to `dist/` (minification, contenthash, folder cleanup) |
| `npm start`     | Start dev server with **HMR** + BrowserSync                                 |

> **Important:** Running `npm start` opens two URLs:
>
> - `http://localhost:8080` — webpack-dev-server (primary)
> - `http://localhost:4000` — BrowserSync (scroll/form sync across tabs/devices)

---

## ⚙️ Webpack Configuration Highlights

### Automatic Page Detection

All `.pug` files in `src/pug/pages/` automatically become HTML pages:

```js
// webpack.config.js
const PAGES_DIR = `${PATHS.src}/pug/pages/`;
const PAGES = fs
  .readdirSync(PAGES_DIR)
  .filter((fileName) => fileName.endsWith(".pug"));
```

### Code Splitting

In production, `node_modules` is extracted to a separate `vendors.[contenthash].js` chunk:

```js
splitChunks: {
  cacheGroups: {
    vendor: {
      name: 'vendors',
      test: /node_modules/,
      chunks: 'all',
      enforce: true
    }
  }
}
```

### Asset Handling

- **Fonts** → `dist/font/[name].[contenthash].[ext]`
- **Images** → `dist/img/` (via CopyWebpackPlugin)
- **CSS** → `dist/css/[name].[contenthash].css` (MiniCssExtractPlugin)

### Browserslist

```json
"browserslist": ["> 1%", "last 3 versions"]
```

Autoprefixer and Babel transpilation are configured for this target.

---

## 🎨 SCSS Architecture

The project uses a **BEM-like structure** organized in layers:

```
style.scss (entry point)
├── @import 'vars'           // Variables
├── @import 'settings'       // Reset, base styles
├── @import 'mixins'         // Mixins
├── @import 'font'           // Fonts
├── @import 'simple-grid'    // Grid system
├── blocks/                  // Blocks (components)
│   ├── navbar
│   ├── header
│   ├── footer
│   └── btn
└── vendor/reset             // Normalize/Reset
```

### Useful Mixins (`scss/mixins/`)

| Mixin              | Purpose                                            |
| ------------------ | -------------------------------------------------- |
| `_breakpoint.scss` | Responsive breakpoints (`@include bp(md) { ... }`) |
| `_font-face.scss`  | Local font imports                                 |
| `_burger.scss`     | Ready-to-use burger menu styles                    |

---

## 📝 Working with Pug

### Layout Inheritance

```pug
// index.pug
extends ../layout/default

block variables
    - var title = 'FSD | home';

block content
    .container
        // Page content
```

### Including Components

```pug
// In layout or page
include ../includes/header
include ../includes/footer
// Or as a mixin
//- include ../includes/FormAuthorization
```

---

## 🔧 Customization

### Adding a New Page

1. Create `src/pug/pages/about.pug`
2. Extend `layout/default.pug`
3. On next run, `dist/about.html` will appear

### Adding a New Style Block

1. Create `src/scss/blocks/new-block.scss`
2. Import in `style.scss`: `@import 'blocks/new-block';`

### Changing Breakpoints

Edit variables in `src/scss/_vars.scss` and the mixin in `src/scss/mixins/_breakpoint.scss`.

---

## 📦 Deployment

The `dist/` folder is ready for hosting on any static host:

- Netlify, Vercel, GitHub Pages
- Nginx/Apache (serve the `dist/` folder)
- Any CDN

> **Important:** Run `npm run build` before deploying — this enables minification, filename hashing, and folder cleanup.

---

## 📄 License

ISC License — free for educational and commercial use.
