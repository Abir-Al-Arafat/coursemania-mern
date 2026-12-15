# Project Memory & Agent Instructions (`coursemania-mern`)

## Frontend Styling & Tailwind Theme Invariants (`frontend/`)
If the frontend ever renders unstyled HTML or white/invisible text on a blank background, verify these three files first:

1. **`frontend/postcss.config.js`**: Must export `tailwindcss` and `autoprefixer` plugins.
2. **`frontend/src/index.css`**: Must keep `@tailwind base;`, `@tailwind components;`, `@tailwind utilities;`, the Poppins Google Font import, and custom utility classes (`.text-gradient`, `.bg-black-gradient`, `.bg-blue-gradient`, `.bg-gray-gradient`, `.bg-discount-gradient`, `.box-shadow`, etc.).
3. **`frontend/tailwind.config.js`**: Must scan `["./index.html", "./src/**/*.{js,ts,jsx,tsx}"]` and include these exact `theme.extend` tokens (do NOT overwrite with bare defaults):
   - **Colors:**
     - `primary`: `#00040f` (main dark navy-black background; text across the app assumes this dark background)
     - `secondary`: `#00f6ff`
     - `dimWhite`: `rgba(255, 255, 255, 0.7)`
     - `dimBlue`: `rgba(9, 151, 124, 0.1)`
   - **Font Family:**
     - `poppins`: `["Poppins", "sans-serif"]`
   - **Screens:**
     - `xs`: `480px`, `ss`: `620px`, `sm`: `768px`, `md`: `1060px`, `lg`: `1200px`, `xl`: `1700px`

## Config & Security Rules
- Never leave `tailwind.config.js`, `postcss.config.js`, or `vite.config.ts` empty.
- Keep config files clean and lightweight (< 5 KB) with zero obfuscated code or hidden trailing whitespace.