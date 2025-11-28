# Silent Space - Vanilla HTML/CSS/JavaScript Template

A complete dark minimalist landing page template built with pure HTML, CSS, and vanilla JavaScript. No frameworks or libraries required.

## 📁 Files Included

### HTML Pages
- **index.html** - Home page with hero section, featured work, philosophy teaser, and CTA
- **studio.html** - Studio page with services, process, and gallery
- **philosophy.html** - Philosophy page with core principles, manifesto, and influences

### Styling & Scripts
- **styles.css** - Complete stylesheet with responsive design and animations
- **script.js** - Vanilla JavaScript for interactions, scroll animations, and utilities


## 🚀 Quick Start
Local Development

1. Download all files to a folder
2. Open `index.html` in your web browser
3. All pages are linked and ready to use


## 🎨 Design Features

### Color Scheme
- **Background**: #000000 (Black)
- **Text Primary**: #FFFFFF (White)
- **Text Secondary**: #808080 (Gray)
- **Accent**: #E0E0E0 (Light Gray)

### Typography
- **Headings**: Roboto Bold (700 weight)
- **Body**: Roboto Regular (400 weight)
- **Fonts**: Loaded from Google Fonts CDN

### Responsive Breakpoints
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

## ✨ Features

### Animations
- Fade-in animations on scroll
- Smooth page transitions
- Image hover effects with scale transform
- Staggered element animations

### Interactions
- Smooth scrolling
- Active navigation states
- Button hover effects
- Link interactions
- Keyboard navigation support

### Performance
- Lazy loading ready
- Optimized CSS
- Minimal JavaScript
- Fast load times

## 🔧 Customization

### Change Colors
Edit the CSS variables in `styles.css`:

```css
:root {
    --bg-primary: #000000;
    --text-primary: #FFFFFF;
    --text-secondary: #808080;
    --text-light: #E0E0E0;
}
```

### Change Fonts
Replace font imports in `styles.css`:

```css
@font-face {
    font-family: 'your-font';
    src: url('your-font-url') format('woff2');
}
```

### Add New Pages
1. Create a new `.html` file
2. Copy the header and footer from existing pages
3. Add your content in the main section
4. Link it in navigation menus

### Modify Animations
Edit animation durations and delays in `styles.css`:

```css
@keyframes fadeInUp {
    from {
        opacity: 0;
        transform: translateY(2rem);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}
```

## 📱 Responsive Design

All pages are fully responsive:
- Mobile-first approach
- Flexible grid layouts
- Responsive typography
- Touch-friendly buttons

Test on different devices:
- iPhone (375px)
- iPad (768px)
- Desktop (1920px+)

## ♿ Accessibility

- Semantic HTML structure
- Proper heading hierarchy
- Alt text for images
- Keyboard navigation support
- Color contrast compliance
- Focus states for interactive elements

## 🔗 Navigation

### Home Page (index.html)
- Hero section with CTA buttons
- Featured work gallery
- Philosophy teaser
- Call to action section

### Studio Page (studio.html)
- Studio introduction
- Services grid (Architecture, Product Design, Visual Identity)
- Process section (Listen, Distill, Create, Refine)
- Recent work gallery
- Footer with contact info

### Philosophy Page (philosophy.html)
- Philosophy introduction
- Core principles (4 sections with images)
- Manifesto section
- Influences section
- Inspirational quote
- Footer with contact info

## 📸 Images

All images are linked from external sources. To use local images:

1. Download images to a local folder
2. Replace image URLs in HTML:

```html
<!-- Before -->
<img src="https://static.wixstatic.com/media/..." alt="Description">

<!-- After -->
<img src="images/your-image.jpg" alt="Description">
```

## 🎯 JavaScript Functions

Available utility functions in `window.SilentSpace`:

```javascript
// Scroll to element
SilentSpace.scrollToElement('#section-id');

// Get scroll position
const pos = SilentSpace.getScrollPosition();

// Check if element is in viewport
const inView = SilentSpace.isElementInViewport(element);

// Debounce function
const debouncedFunc = SilentSpace.debounce(myFunction, 300);

// Throttle function
const throttledFunc = SilentSpace.throttle(myFunction, 100);
```

## 🐛 Troubleshooting

### Images not loading
- Check image URLs are correct
- Ensure images are accessible
- Use relative paths for local images

### Styles not applying
- Clear browser cache (Ctrl+Shift+Delete)
- Check CSS file is linked correctly
- Verify no CSS conflicts

### Animations not working
- Check JavaScript is enabled
- Verify script.js is loaded
- Check browser console for errors

### Navigation not working
- Ensure all HTML files are in same folder
- Check file names match href attributes
- Verify links use correct paths

## 🌐 Browser Support

- Chrome/Edge: Latest 2 versions
- Firefox: Latest 2 versions
- Safari: Latest 2 versions
- Mobile browsers: iOS Safari 12+, Chrome Android

## 📝 License

This template is free to use and modify for personal and commercial projects.

## 💡 Tips

1. **Performance**: Minimize CSS and JavaScript for production
2. **SEO**: Update meta tags and descriptions
3. **Analytics**: Add Google Analytics or similar
4. **Forms**: Implement form handling with backend service
5. **CMS**: Consider adding a headless CMS for content management

## 🚀 Deployment

### Deploy to GitHub Pages
1. Create a GitHub repository
2. Push files to main branch
3. Enable GitHub Pages in settings
4. Site will be live at `username.github.io/repo-name`

### Deploy to Netlify
1. Connect GitHub repository
2. Set build command: (leave empty)
3. Set publish directory: (root folder)
4. Deploy

### Deploy to Vercel
1. Import project from GitHub
2. Configure settings
3. Deploy

## 📞 Support

For issues or questions:
1. Check browser console for errors
2. Verify all files are in correct location
3. Test in different browser
4. Clear cache and reload