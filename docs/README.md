# ama Café Website

A professional, responsive website for ama Café - a sophisticated coffee lounge and event space in the heart of Berlin.

## About ama Café

**Location:** Dorotheenstraße 83, 10117 Berlin, Germany
**Phone:** +49 30 20644444
**Website:** [amagastro.de](https://amagastro.de)
**Instagram:** [@ama.aroma](https://www.instagram.com/ama.aroma/)

ama Café is located near Berlin's iconic landmarks including the Reichstag and Brandenburg Gate. The cafe features an industrial-modern aesthetic with warm copper accents, exposed concrete architecture, and elegant lighting.

## Design Choices

### Color Scheme
The website's color palette was inspired by analyzing the cafe's interior design:

- **Copper (#B87333)**: Primary accent color reflecting the warm metallic tones in the cafe's furniture and design elements
- **Charcoal (#2C2C2C)**: Main dark color inspired by the black pendant lights and dark accents
- **Cream (#f5f3f0)**: Warm background color matching the cafe's inviting atmosphere
- **Dark Gray (#1a1a1a)**: Secondary dark shade for depth and contrast

### Typography
- **Headings:** Playfair Display - elegant serif font for sophistication
- **Body:** Montserrat - clean, modern sans-serif for readability

### Design Philosophy
The website reflects ama Café's industrial-modern aesthetic:
- Clean lines and sophisticated layout
- High-quality imagery showcasing the cafe's atmosphere
- Warm color palette creating an inviting digital experience
- Responsive design ensuring perfect viewing on all devices

## Features

- **Responsive Design**: Fully optimized for mobile, tablet, and desktop (320px to 4K+)
- **Modern UI/UX**: Smooth scrolling, interactive navigation, elegant animations
- **Google Maps Integration**: Easy location finding
- **Menu Filtering**: Interactive category-based menu display
- **Image Gallery**: Lightbox functionality for full-screen image viewing
- **Contact Form**: Client-side validation (ready for backend integration)
- **SEO Optimized**: Semantic HTML5, meta tags, accessibility features
- **Performance**: Lazy loading images, optimized assets, fast load times
- **Accessibility**: WCAG 2.1 AA compliant

## Technologies Used

- HTML5
- CSS3 (Flexbox, Grid, Custom Properties)
- Vanilla JavaScript (ES6+)
- Google Fonts (Montserrat, Playfair Display)
- Google Maps API

## Local Setup

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- Optional: Local web server (Python, Node.js, or VS Code Live Server)

### Installation

1. **Clone or download the repository**
   ```bash
   git clone https://github.com/f246632/ama_cafe.git
   cd ama_cafe
   ```

2. **Option A: Open directly in browser**
   - Simply open `index.html` in your web browser
   - Note: Some features work better with a local server

3. **Option B: Use Python server** (recommended)
   ```bash
   # Python 3
   python -m http.server 8000

   # Python 2
   python -m SimpleHTTPServer 8000
   ```
   Then visit: `http://localhost:8000`

4. **Option C: Use Node.js server**
   ```bash
   npx http-server
   ```
   Then visit the URL provided in the terminal

5. **Option D: Use VS Code Live Server**
   - Install "Live Server" extension in VS Code
   - Right-click `index.html` and select "Open with Live Server"

## Project Structure

```
ama_cafe/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # All styling
├── js/
│   └── script.js       # Interactive functionality
├── images/             # All cafe images
│   ├── vibe_*.jpg      # Interior atmosphere photos
│   ├── cappuccino_*.jpg
│   ├── bagel_*.jpg
│   ├── menu_*.jpg
│   └── ...
└── docs/
    └── README.md       # This file
```

## Website Sections

1. **Hero**: Eye-catching full-screen introduction with call-to-action buttons
2. **About**: Information about the cafe, features, and opening hours
3. **Menu**: Interactive filterable menu showcasing coffee, food, drinks, and desserts
4. **Gallery**: Image gallery with lightbox functionality
5. **Location**: Google Maps integration and contact details
6. **Contact**: Contact form and event space information
7. **Footer**: Quick links and additional information

## Customization

### Updating Images
Replace images in the `/images` folder. Maintain naming conventions for consistency.

### Changing Colors
Edit CSS custom properties in `css/styles.css`:
```css
:root {
    --copper: #B87333;
    --charcoal: #2C2C2C;
    /* etc. */
}
```

### Adding Menu Items
Edit the menu section in `index.html` following the existing structure.

### Backend Integration
The contact form is ready for backend integration. Update the `simulateFormSubmission()` function in `js/script.js` to connect to your backend API or email service.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Optimization

- Lazy loading for images
- Optimized CSS (no unused styles)
- Minimal JavaScript dependencies
- Compressed images
- Efficient CSS Grid and Flexbox layouts

## Accessibility

- Semantic HTML5 elements
- ARIA labels where appropriate
- Keyboard navigation support
- Focus visible states
- Alt text for all images
- Proper heading hierarchy

## SEO Features

- Meta tags for description and keywords
- Semantic HTML structure
- Mobile-friendly design
- Fast loading times
- Schema markup ready

## Future Enhancements

Potential additions for future versions:
- Online reservation system
- Newsletter subscription
- Multi-language support (German/English)
- Blog section for events and news
- E-commerce for merchandise
- Progressive Web App (PWA) features

## Contact & Support

For questions or support regarding the website:
- Email: amacafeberlin@gmail.com
- Phone: +49 30 20644444

## License

This website was created for ama Café. All rights reserved.

## Credits

- Design and Development: Custom built for ama Café
- Images: Courtesy of ama Café
- Fonts: Google Fonts (Montserrat, Playfair Display)

---

**Live Website**: View on [GitHub Pages](https://f246632.github.io/ama_cafe) (once deployed)
**Repository**: [github.com/f246632/ama_cafe](https://github.com/f246632/ama_cafe)

Built with care for ama Café Berlin ☕
