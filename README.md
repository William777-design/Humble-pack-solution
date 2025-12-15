# Humble Pack — Printing Company Website

A modern, fully responsive multipage website for a custom printing company specializing in bags, t-shirts, and cards.

## 🎨 Features

### Dark & Light Mode
- **Automatic detection** of system color preference
- **Manual toggle** with sun/moon buttons in header
- **Persistent selection** saved to localStorage
- **Smooth transitions** between themes
- Optimized contrast in both modes

### Pages
- **Home** (`index.html`) — Hero section, feature highlights, CTAs
- **Services** (`services.html`) — Detailed product descriptions (bags, t-shirts, cards)
- **Gallery** (`gallery.html`) — Portfolio showcase with 6 project examples
- **About** (`about.html`) — Company story, values, and mission
- **Contact** (`contact.html`) — Quote request form, FAQ, contact info

### Design & UX
- ✨ **Animations & Transitions** — Smooth page loads, hover effects, staggered reveals
- 📱 **Fully Responsive** — Mobile, tablet, and desktop optimized
- ⚡ **Performance** — No external dependencies, pure HTML/CSS/JS
- ♿ **Accessible** — WCAG standards, proper semantics, keyboard navigation
- 🌈 **Brand Colors** — Orange (#ff6a00) + white theme
- 🎯 **Microinteractions** — Form feedback, button states, success messages

### Developer Features
- CSS custom properties (variables) for easy theming
- Smooth transitions and animations
- Reduced motion support for accessibility
- Print-friendly styles
- SEO-optimized meta tags

## 🚀 How to Use

### Preview
Simply open `index.html` in your browser:
```bash
Start-Process 'c:\Users\Admin\Desktop\humble pack\index.html'
```

Or right-click the file in Explorer → Open with → Your browser

### Navigation
- Use the top navigation menu to browse pages
- Click the theme toggle (☀️/🌙) to switch between light and dark modes
- Mobile menu appears as hamburger button on smaller screens
- All links persist your theme choice across pages

### File Structure
```
humble pack/
├── index.html          # Home page
├── services.html       # Services page
├── gallery.html        # Gallery page
├── about.html          # About page
├── contact.html        # Contact & quote page
├── styles.css          # All styling (light + dark mode)
├── script.js           # Theme toggle + interactions
└── README.md           # This file
```

## 🎨 Theming

### Light Mode (Default)
- Clean white background
- Dark text for high contrast
- Soft shadows
- Activated by: System preference or user choice

### Dark Mode
- Charcoal background (#0f0f0f)
- Light text (#ffffff)
- Enhanced shadows for depth
- Smooth color transitions (0.3s)

### Customization
Edit color variables in `styles.css` `:root` section:
```css
:root {
  --brand: #ff6a00;
  --bg: #ffffff;
  --text-primary: #111111;
  --text-secondary: #6b6b6b;
  /* ... more variables ... */
}
```

## 📋 Form Handling

The contact form saves data locally (no server needed). To integrate with email:
1. Use services like **Formspree**, **Basin**, or **Netlify Forms**
2. Update the `form` action attribute
3. Example: `<form action="https://formspree.io/f/your-form-id" method="POST">`

## ♿ Accessibility

- **Color Contrast**: WCAG AA compliant in both modes
- **Focus States**: Visible focus indicators on all interactive elements
- **Reduced Motion**: Respects `prefers-reduced-motion` preference
- **Semantic HTML**: Proper heading hierarchy, alt text, aria labels
- **Keyboard Navigation**: Full keyboard support on all pages
- **Form Labels**: Properly associated labels for all inputs

## 📱 Browser Support

- Chrome, Firefox, Safari (latest versions)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Android)
- All modern browsers with CSS custom properties support

## 🔧 Improvements Made

1. **Dark Mode** — Complete light/dark theme system with auto-detection
2. **Animations** — Fade-in, slide-up/down animations on page load and hover
3. **Typography** — Improved line heights (1.6-1.8), letter spacing, font sizes
4. **Shadows** — Three-tier shadow system (sm, md, lg) for depth
5. **Buttons** — Gradient backgrounds, hover effects, smooth transitions
6. **Forms** — Enhanced styling, better focus states, success feedback
7. **Hover States** — Cards lift up, text changes color, borders appear
8. **Mobile Menu** — Hamburger animation, auto-close on link click
9. **Gallery Items** — Staggered animations, hover lift effect
10. **Accessibility** — Better color contrast, improved focus states, keyboard support

## 💡 Quick Tips

- **Toggle theme**: Click the sun/moon icon in the header (top right)
- **Your choice persists** across all pages and sessions
- **Mobile menu**: Tap the hamburger icon (≡) to open/close navigation
- **Smooth scrolling**: Click any internal link for smooth scroll behavior
- **Submit form**: Try the contact form for instant feedback message

## 📄 License

Free to use for your printing business.

---

**Made with ❤️ for Humble Pack**
