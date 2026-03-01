# Sadiq Ahmed - Professional Photography Website

A modern, responsive freelance photography portfolio website built with HTML, CSS, and JavaScript.

## 📋 Features

- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Portfolio Gallery** - Filterable gallery system with categories (Portrait, Events, Landscape, Commercial)
- **About Section** - Showcase your photography expertise and specializations
- **Contact Form** - Professional contact section with email, phone, and social links
- **Modern UI** - Clean, professional design with smooth animations
- **Mobile Menu** - Hamburger menu for mobile navigation
- **Smooth Scrolling** - Navigation links with smooth scroll behavior

## 📁 Project Structure

```
Sadiq Website/
├── index.html       # Main HTML file with all sections
├── styles.css       # All styling and responsive design
├── script.js        # JavaScript for interactivity
└── README.md        # This file
```

## 🎨 Color Scheme

- **Primary Color**: #1a1a1a (Dark)
- **Accent Color**: #d4af37 (Gold)
- **Text Color**: #333 (Dark Gray)
- **Background**: #f9f9f9 (Light Gray)

## 📝 How to Customize

### 1. Update Contact Information

Open `index.html` and find the Contact Section. Replace:
- Phone number: `+1 (555) 123-4567`
- Email: `hello@sadiqahmed.com`
- Location: `New York, NY, USA`
- Social media links

### 2. Update Portfolio Images

Replace the placeholder images in the gallery with your own work:
```html
<img src="your-image-url" alt="Your Photo Description">
```

You can use:
- Local image paths: `images/portfolio1.jpg`
- Image hosting services: Unsplash, Pexels, or your own server

### 3. Modify About Section

Update the biography and specializations in the About Section:
- Change the photographer's bio text
- Add/remove specializations as needed
- Replace the profile image

### 4. Customize Colors

Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #1a1a1a;
    --accent-color: #d4af37;
    --text-color: #333;
    --light-bg: #f9f9f9;
    --white: #ffffff;
    --light-gray: #e8e8e8;
}
```

## 🚀 Getting Started

1. **Open in Browser**: Simply open `index.html` in your web browser
2. **Edit Content**: Modify the HTML file to add your information
3. **Add Your Images**: Replace placeholder images with your portfolio photos
4. **Deploy**: Upload all files to your web hosting service

## 💻 Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with animations
- **JavaScript (Vanilla)** - No frameworks required
- **Font Awesome** - Icon library
- **Responsive Grid** - Mobile-friendly layout

## ✨ JavaScript Features

- **Portfolio Filtering** - Click filter buttons to show/hide categories
- **Form Validation** - Basic validation for contact form
- **Smooth Navigation** - Smooth scroll to sections
- **Mobile Menu Toggle** - Hamburger menu for mobile devices
- **Scroll Animations** - Fade-in effects on page load
- **Active Navigation** - Highlights current section in navbar

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 641px - 1199px
- **Mobile**: 480px - 640px
- **Small Mobile**: Below 480px

## 🔧 Advanced Customization

### Adding New Portfolio Category

1. Add a new filter button in the gallery filter section:
```html
<button class="filter-btn" data-filter="new-category">New Category</button>
```

2. Add the data-category attribute to gallery items:
```html
<div class="gallery-item" data-category="new-category">
```

### Connecting the Contact Form

To actually send emails, you'll need a backend service. Options:
- Formspree (https://formspree.io/)
- EmailJS (https://www.emailjs.com/)
- Your own server

## 📞 Contact Form Integration

To enable actual email sending, modify the form submission in `script.js`:

```javascript
// Example with Formspree
contactForm.addEventListener('submit', async (e) => {
    e.preventDefault();
    const response = await fetch('https://formspree.io/f/YOUR_FORM_ID', {
        method: 'POST',
        body: new FormData(contactForm)
    });
    if (response.ok) {
        alert('Message sent successfully!');
        contactForm.reset();
    }
});
```

## 🎯 SEO Tips

- Add meta descriptions for each page
- Use descriptive alt text for images
- Include keywords in your content
- Create a sitemap.xml
- Submit to Google Search Console

## 📈 Performance Tips

- Optimize images to reduce file size
- Use a CDN for image hosting
- Enable browser caching
- Minify CSS and JavaScript for production
- Lazy load images for better performance

## 🛠️ Troubleshooting

**Images not showing?**
- Check image paths are correct
- Ensure images are publicly accessible
- Use full URLs for external images

**Form not working?**
- Check browser console for errors
- Ensure form fields have proper names
- Implement backend or service for actual submissions

**Mobile menu not toggling?**
- Check JavaScript is loaded correctly
- Verify class names match between HTML and JS

## 📄 License

Free to use and modify for your photography business.

## 🚀 Next Steps

1. Replace all placeholder images with your portfolio photos
2. Update contact information
3. Customize colors and fonts to match your brand
4. Deploy to a web hosting service
5. Connect your contact form to an email service
6. Set up analytics (Google Analytics)
7. Optimize for search engines (SEO)

---

Built with ❤️ for photographers by Sadiq Ahmed
