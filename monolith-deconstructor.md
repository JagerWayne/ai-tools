# Task: Decompose Monolithic `index.html` into a GitHub Pages–Ready Multi-File Web Application

## 1. Role & Objective
You are acting as a Senior Frontend Architect. Your objective is to refactor a single, monolithic `index.html` file into a clean, multi-file static web application separated into HTML, CSS, and multiple modular JavaScript files, optimized for deployment on **GitHub Pages** while preserving 100% of existing functionality, styling, and runtime behavior.

## 2. Technical Context & Stack
- **Core Stack:** Vanilla HTML5, CSS3, and ES2022+ JavaScript (`<script type="module">`).
- **Hosting & Serving Environment:** **GitHub Pages** (static HTTPS hosting on Linux, often served from a repository subpath like `https://<user>.github.io/<repo>/`). Zero build steps, bundlers, or server-side execution.
- **Target Input:** `./index.html` (monolithic file containing markup, inline styles, and inline scripts).
- **Target Output Structure:**
  ```text
  ./
  ├── index.html          # Semantic HTML shell + asset links (~100 lines or less)
  ├── css/
  │   └── styles.css      # Extracted styles (split further by domain if >130 lines)
  └── js/
      ├── main.js         # Entry point, initialization, and top-level wiring
      ├── state.js        # Application state, constants, and persistence
      ├── dom.js          # DOM element references and UI rendering helpers
      ├── events.js       # Event listeners and user interaction handlers
      └── utils.js        # Pure helper/utility functions (add domain modules as needed)
  ```

## 3. Requirements & Scope

### Functional Requirements
1. **Complete Separation of Concerns:**
   - Remove all `<style>` blocks and static inline `style` attributes from `index.html` and move them into `./css/`.
   - Remove all inline `<script>` blocks from `index.html` and decompose them into cohesive ES modules inside `./js/`.
2. **File Size & Cohesive Function Boundary Constraint (~100 Lines/File):**
   - Target **approximately 100 lines per file** (acceptable soft range: **70–130 lines**).
   - **Function Integrity Rule:** Never split a function, class, method, or CSS rule block across files solely to hit a strict 100-line count. Keep every function whole inside the module where it logically belongs; let module boundaries fall naturally between cohesive groups of functions.
   - If a single CSS or JS file significantly exceeds ~130 lines, split it by logical feature/responsibility (e.g., `css/layout.css` + `css/components.css`, or `js/render.js` + `js/storage.js`).
3. **GitHub Pages Compatibility:**
   - **Relative Paths Only:** Use `./css/...` and `./js/...` (never root-relative `/css/...` or `/js/...`) so all assets resolve correctly on both root domains and `github.io/<repo-name>/` subpaths.
   - **Strict Case Sensitivity:** Use lowercase filenames and match every `import`, `<link>`, and `<script>` path casing identically (GitHub Pages serves from case-sensitive Linux filesystems).
4. **100% Behavioral & Visual Parity:**
   - Preserve every feature, calculation, animation loop, timer, keyboard shortcut, storage key, and visual style from the original `index.html`.
   - Convert inline HTML event attributes (`onclick="..."`, `onchange="..."`) to `addEventListener` bindings inside JS modules.

### Non-Functional Requirements & Constraints
- **Module Scope Safety:** Because `<script type="module">` executes in strict mode with lexical scope rather than global `window` scope, explicitly `export` and `import` all shared state, constants, and functions.
- **Zero Build Step / Zero Dependencies:** Do not introduce npm packages, frameworks, Jekyll processing dependencies, or bundlers (Webpack/Vite).
- **Clean Code:** Use descriptive file and function names and include a brief 1–2 line header comment at the top of each file describing its responsibility.

## 4. Anti-Patterns & Guardrails (Strict Do-Not-Do)
- **DO NOT** use root-leading paths (`/js/main.js` or `/css/styles.css`) — they break on GitHub Pages project subpaths.
- **DO NOT** chop a function in half or create artificial wrapper files just to force an exact 100-line count.
- **DO NOT** leave unused code, commented-out legacy blocks, or `// TODO` placeholders behind.
- **DO NOT** change existing CSS class names, IDs, or `localStorage`/`sessionStorage` keys in ways that break existing layout or saved user state.
- **DO NOT** use bare module specifiers (e.g., `import x from 'utils'`); always use explicit relative paths with `.js` extensions (e.g., `import { x } from './utils.js'`).

## 5. Implementation Sequence
1. **Audit `index.html`:** Read the entire `index.html` file. Inventory all HTML sections, CSS rule groups, global variables, functions, event handlers, and initialization sequences.
2. **Design File Map:** Group functions and styles by responsibility so each planned file lands near ~100 lines without breaking any function apart. Output the proposed file tree and estimated line counts before creating files.
3. **Extract CSS:** Create `./css/styles.css` (and additional CSS files if needed to stay near ~100 lines) and link them in `index.html` `<head>` using `./css/...`.
4. **Extract JS Modules:** Create `./js/*.js` modules with explicit `export`/`import` contracts. Wire `./js/main.js` into `index.html` via `<script type="module" src="./js/main.js"></script>`.
5. **Clean `index.html`:** Verify `index.html` contains only clean structural HTML, metadata, relative `<link>` tags, and the module `<script>` entry tag.
6. **Audit & Verify:** Check line counts, path casing, and local static HTTP behavior.

## 6. Verification & Success Criteria
Complete all checks before finishing:
- [ ] **Line-Count Check:** Run `wc -l index.html css/*.css js/*.js` — confirm each file is near ~100 lines (or at the nearest natural function boundary) and no single function is split across files.
- [ ] **GitHub Pages Path & Casing Audit:** Confirm zero root-leading `/` asset paths exist in `index.html`, CSS `url(...)` rules, or JS `import` statements, and all filename casings match disk paths 1:1.
- [ ] **Zero Inline Code:** Confirm `index.html` contains zero `<style>` tags and zero inline JS logic.
- [ ] **Runtime Verification:** Serve locally via a static HTTP server (e.g., `python3 -m http.server 8080` or `npx serve .`) and confirm zero console errors, zero 404s, and identical UI/functionality compared to the original `index.html`.