# Product Preview Card Component

A clean, minimalist e-commerce product preview card for **Gabrielle Essence Eau De Parfum**, built with pure HTML5 and CSS3. This project focuses on modern card layout structure, custom local typography, and precise alignment using CSS Flexbox.

## Preview

![Product Preview Card](./card-screenshot.png)

## Features

- **Two-Column Card Layout:** Equal 50/50 split (`700px × 500px`) pairing the product photography with structured product details using CSS Flexbox.
- **Full-Viewport Centering:** Centered vertically and horizontally (`100vh`) against a warm cream background (`#F2EAE2`).
- **Custom Typography:** Local font integration via `@font-face`, combining **Fraunces** for editorial headings and pricing with **Montserrat** for descriptions and labels.
- **Clear Visual Hierarchy:** Styled category tag, product title, description, active vs. strikethrough pricing (`$149.99` / `$169.99`), and an **Add to Cart** call-to-action button (`#3C8067`).

## Built With

- **HTML5**
- **CSS3** (Flexbox, `@font-face`, custom border-radius & typography styling)

## Project Structure

```text
Front1/
├── css/
│   └── card.css
├── font/
│   ├── Fraunces_72pt-Regular.ttf
│   └── Montserrat-Regular.ttf
├── html/
│   └── card.html
└── image/
    └── image-product-desktop.jpg
```

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Z-Kiyaee/Front-1.git](https://github.com/Z-Kiyaee/Front-1.git)
   ```
2. **Open the project:**
   Navigate to `D:/Repositories/Front-1/Front1/html/card.html` and open it directly in any web browser, or launch it using a local development server (such as VS Code Live Server).

## Planned Improvements

- Add responsive breakpoints (`@media`) to adapt the card layout for mobile screens.
- Add `:hover` and `:focus` states to the **Add to Cart** button.
- Refactor container `<div>` elements into semantic HTML tags (`<main>`, `<article>`, `<button>`).
