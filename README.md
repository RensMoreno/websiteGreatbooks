# FOLIO // MAXIMA

**A Neo-Brutalist & Maximalist Literary Archive Web Application**

`FOLIO // MAXIMA` is a single-file, zero-dependency web application for cataloging, exploring, and sharing books, poems, epics, plays, and other literary works. Combining **Neo-Brutalist structural rigor** (4px pitch-ink borders, hard offset shadows, raw monospace telemetry) with **Maximalist visual density** (layered dot-grid textures, rotated stamp stickers, kinetic ticker ribbons, and high-voltage color blocking), it turns a personal reading list into an interactive curatorial exhibition.

---

## ✨ Key Features

### 1. Multi-View Top Navigation
* **★ Highlighted (Archive Grid):** A responsive bento-grid showcase with real-time search (by title, author, year, or curator note) and category filters (`All`, `Books`, `Poems`, `Epics`, `Plays`, `Other`).
* **✎ Authors (Creator Directory):** Dynamically groups archived works by author, computing each creator's active span and indexing their works chronologically.
* **⧖ Timeline (Chronological Spine):** Plots every literary work on an alternating vertical timeline from oldest to newest, supporting both **BCE** (negative year integers) and **CE** dates.

### 2. Square Pop-Up Composer Modal (`+ Add Literary Work`)
* **True Square Brutalist Dialog:** Captures work title, literary form, author, year written, curatorial rationale (*"Why is it added to the list?"*), and an external source URL.
* **Client-Side Image Compression:** Uploaded cover images (`JPG`, `PNG`, `WEBP`) are automatically scaled and compressed via an offscreen HTML5 `<canvas>` before storage so `localStorage` quotas are never exceeded.
* **Generative Cover Art Fallback:** If no cover image is uploaded, the app dynamically generates a bespoke Maximalist-Brutalist SVG cover tailored to the work's title, author, and era.

### 3. Verified External Hyperlinks & Dossier View
* **Safe URL Normalization:** Saved links are sanitized and converted into verified external hyperlink buttons (`target="_blank" rel="noopener noreferrer"`) that take visitors directly to external editions or texts.
* **Dossier Inspect Modal:** Clicking any card's cover or title opens an expanded detail view with full curatorial notes and direct source links.

### 4. Local Persistence & Starter Canon
* **Automatic `localStorage` Sync:** All additions and deletions persist automatically in the browser under `folio_maxima_works_v1`.
* **Pre-Loaded Starter Collection:** Ships with 6 canonical works (*The Odyssey*, *The Divine Comedy*, *Noli Me Tángere*, *The Waste Land*, *Invisible Cities*, and *Song of Myself*) and a **Restore Defaults** reset control.

---

## 🛠️ Tech Stack & Architecture

* **HTML5:** Semantic structure, accessible ARIA modals, and inline SVG cover generation.
* **CSS3:** Custom properties (design tokens), CSS Grid & Flexbox layouts, keyframe marquee ticker, and layered radial/linear background patterns.
* **Vanilla JavaScript (ES6+):** Client-side view routing, state management, `FileReader` + `<canvas>` image processing, XSS escaping, and `localStorage` persistence.
* **Typography (Google Fonts):** `Archivo Black`, `Playfair Display`, `Space Grotesk`, and `Space Mono`.

---

## 🚀 Getting Started

No build tools, package managers, or backend servers are required.

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/folio-maxima.git](https://github.com/your-username/folio-maxima.git)
   cd folio-maxima
   ```

2. **Launch the application:**
   * Open `index.html` directly in any modern web browser, **or**
   * Serve locally using VS Code Live Server or Python:
     ```bash
     python3 -m http.server 8080
     ```
     Then visit `http://localhost:8080`.

---

## 📖 Usage Guide

* **Adding a Literary Work:** Click **`+ Add Literary Work`** in the top-right navigation bar to open the square composer modal.
* **Entering BCE Dates:** Prefix ancient dates with a minus sign (e.g., `-750` renders as `750 BCE`; `1922` renders as `1922 CE`).
* **Customizing the Theme:** Edit the CSS variables inside `:root` at the top of `index.html` to adjust the color palette or border weights:
  ```css
  :root {
    --bg-paper: #F6F1E7;
    --ink: #0D0D0D;
    --volt: #FFE600;
    --magenta: #FF2E93;
    --cobalt: #1D4ED8;
    --vermilion: #FF5722;
    --acid-mint: #00E676;
    --lavender: #C4B5FD;
  }
  ```

---

## 📂 Project Structure

```text
folio-maxima/
├── index.html      # Complete integrated HTML, CSS, and JavaScript application
└── README.md       # Project documentation
```

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
