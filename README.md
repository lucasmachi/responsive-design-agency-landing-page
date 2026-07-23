# Creative Digital Design — Agency Landing Page

Responsive landing page for a fictional digital design agency, built with semantic HTML5, CSS Grid and Flexbox for adaptive layouts.

##  Features

- Semantic HTML5 structure (`header`, `nav`, `main`, `section`, `article`, `footer`)
- Responsive layout using **Flexbox** (header, navigation, intro, testimonials, contact form) and **CSS Grid** (services section)
- Relative units (`rem`, `vh`, `%`, `fr`) for flexible sizing across screen sizes
- Media queries for tablet and mobile breakpoints
- CSS custom properties (variables) for a consistent color palette
- CSS keyframe animation on the header title
- Hover effects and smooth transitions on service cards
- Contact form with name, email and message fields

##  Tech stack

- HTML5
- CSS3 (Grid, Flexbox, custom properties, keyframe animations, media queries)

##  Project structure

```
.
├── index.html
├── styles.css
├── logo.png
├── designgrafico.jpg
├── webdesign.jpg
├── appdev.jpg
├── mkt.jpg
├── consultoria.jpg
├── acompanhamento.jpg
└── README.md
```


## 📱 Responsiveness

The layout adapts to smaller screens via a media query at `768px`:
- The services grid collapses from 3 columns to 1
- Testimonials stack vertically
- The navigation menu switches to a column layout
- The Home and About Us sections stack instead of sitting side by side

## 🚀 How to run

No build step required — it's a static site.

1. Clone the repository:
   ```bash
   git clone https://github.com/lucasmachi/responsive-design-agency-landing-page.git
   ```
2. Open `index.html` directly in your browser, or serve it locally:
   ```bash
   npx serve .
   ```

## 👤 Author

Developed by **Lucas Machi** as part of a Front-End Development course (EBAC).
