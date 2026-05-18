# 🌐 Responsive Landing Page — Pure HTML & CSS

A fully responsive multi-section landing page built with **vanilla HTML and CSS only** — no frameworks, no JavaScript for layout. Every interactive and responsive behaviour is achieved through modern CSS techniques.

---

## 📸 Sections

| Section | Description |
|---|---|
| **Header / Nav** | Sticky navigation with logo, links, and CTA button |
| **Hero** | Full-viewport hero with gradient circle background and floating images |
| **Special Features** | Split-screen layout with floating card overlay |
| **Products** | Responsive card grid |
| **About** | Dark overlay background section with auto-numbered feature cards |
| **Modes** | Pure-CSS accordion (no JavaScript) |
| **Contact** | Full-height contact form section |
| **Footer** | Multi-row footer with social links |

---

## 🛠️ CSS Techniques Used

### Layout

#### Flexbox
Used throughout as the primary layout system:
```css
display: flex;
justify-content: space-between;
align-items: center;
flex-direction: column;
flex-grow: 1;
gap: 2rem;
```
Applied in: navbar, hero, features, about, contacts, footer.

#### CSS Grid
Used for the product card section:
```css
display: grid;
grid-template-columns: repeat(3, 1fr);
gap: 8%;
```
Collapses to `repeat(2, 1fr)` on tablet and `repeat(1, 1fr)` on mobile.

---

### Responsive Design

#### `clamp()` — Fluid Scaling
Font sizes and dimensions scale smoothly between a minimum and maximum without hard breakpoints:
```css
font-size: clamp(2.25rem, 1.6rem + 3.25vw, 5.5rem);   /* h1 */
font-size: clamp(1.05rem, 0.885rem + 0.825vw, 1.875rem); /* paragraph */
width: clamp(300px, 87.3%, 1200px);                      /* nav container */
```

#### Percentages & Relative Units
Layout widths use `%` to stay proportional to the parent container. Heights use `vh`. Padding uses `%` to scale with layout size.

#### Media Queries
Three breakpoint groups are defined in `media.css`:

```css
/* Mobile */
@media (max-width: 600px) { ... }

/* Tablet */
@media (min-width: 800px) and (max-width: 1200px) { ... }

/* Desktop */
@media (min-width: 600px) { ... }
```

Responsive behaviours include:
- Hamburger menu on mobile/tablet
- Single-column card grid on mobile, two-column on tablet
- Stacked layouts for about and contacts sections
- Adjusted image sizes and border-radius values

---

### CSS Counters
Auto-numbers the About features and Modes items without hardcoding or JavaScript:
```css
/* Reset on parent */
counter-reset: my-counter;

/* Increment on each child */
counter-increment: my-counter;

/* Display in ::before */
content: counter(my-counter);
```

---

### Pseudo-elements

#### `::before`
Used to inject auto-incremented numbers into feature and mode items:
```css
.modes .mode > .text-container::before {
  counter-increment: x;
  content: "0" counter(x);
}
```

---

### Pseudo-classes

#### `:hover`
Navigation links highlight on hover with background and color change:
```css
header nav .links a:hover {
  background-color: #20292c;
  color: #ffffff;
}
```

#### `:checked` — Pure CSS Accordion
The Modes section expands/collapses using a hidden checkbox and the sibling selector — **no JavaScript**:
```css
.modes .mode input:checked ~ label {
  background: linear-gradient(90deg, #00d1ff 0%, #1a83ff 100%);
  transform: translate(0, -50%) rotate(45deg);
}

.modes .mode input:checked ~ .text-container p span {
  display: block;
}
```

#### `::placeholder`
Styled the submit button's placeholder text to match the white text on gradient background:
```css
.contacts input#submit::placeholder {
  color: white;
  opacity: 1;
}
```

---

### Gradient Techniques

#### Gradient Border (padding-box / border-box trick)
```css
background:
  linear-gradient(white, white) padding-box,
  linear-gradient(180deg, #4dfbfb 0%, #788eff 100%) border-box;
border: 10px solid transparent;
```

#### Overlay on Background Image
```css
background-image:
  linear-gradient(rgba(0, 0, 0, 0.8), rgba(0, 0, 0, 0.8)),
  url(about-background.jpg);
```

#### Frosted Glass Cards
```css
background-image: linear-gradient(
  rgba(255, 255, 255, 0.205),
  rgba(255, 255, 255, 0.104)
);
backdrop-filter: blur(20px);
```

---

### Pure CSS Hamburger Menu
Built with a hidden `<input type="checkbox">` and a `<label>` as the visual button. Toggling the checkbox shows/hides the nav links via the `:checked` sibling selector — no JavaScript.

```css
#menu-toggle {
  display: none;
}

.menu-toggle:checked ~ nav ul.links {
  display: flex;
  flex-direction: column;
  position: absolute;
  background-color: rgba(255, 255, 255, 0.75);
  backdrop-filter: blur(12px);
}
```

---

## 📁 File Structure

```
/
├── index.html         # Full page markup
├── style.css          # Core styles
├── media.css          # Responsive media queries
├── Group.png          # Logo image
└── about-background.jpg
```

---

## 🚀 Getting Started

No build tools or dependencies needed.

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
# Open index.html in your browser
```

Or just drag `index.html` into any browser.

---

## 📄 License

MIT — free to use and adapt.
