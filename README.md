# Machine Learning Engineer Portfolio

A modern, professional web portfolio designed for machine learning engineers, featuring a dark mode aesthetic with neon accents, smooth animations, and responsive design.

## Features

- **Modern Dark Theme**: Tech-inspired dark mode with gradient accents and neon colors
- **Responsive Design**: Fully responsive layout that works on all devices
- **Smooth Animations**: Engaging animations and transitions throughout
- **Interactive Elements**: Hover effects, parallax scrolling, and dynamic content
- **Performance Optimized**: Lazy loading, debounced scroll events, and efficient animations
- **Neural Network Visualization**: Animated neural network in the hero section
- **Project Showcase**: Grid layout for displaying ML projects
- **Research Publications**: Dedicated section for academic work
- **Timeline Experience**: Visual timeline for work experience
- **Contact Form**: Functional contact form with validation

## Sections

1. **Hero**: Eye-catching introduction with animated background
2. **About**: Personal introduction with skills and expertise
3. **Projects**: Showcase of ML projects with categories
4. **Research**: Publications and research metrics
5. **Experience**: Professional timeline with achievements
6. **Contact**: Contact information and form

## Customization Guide

### 1. Personal Information

Edit `index.html` to update:
- Name and title in the hero section
- About section description
- Contact information (email, LinkedIn, GitHub, Twitter)
- Footer text

### 2. Projects

To add/edit projects, modify the project cards in the Projects section:

```html
<div class="project-card" data-category="cv">
    <div class="project-image">
        <img src="assets/projects/your-project.jpg" alt="Project Name">
    </div>
    <div class="project-content">
        <div class="project-category">Category</div>
        <h3 class="project-title">Your Project Title</h3>
        <p class="project-description">Project description...</p>
        <div class="project-tech">
            <span>Technology 1</span>
            <span>Technology 2</span>
        </div>
    </div>
</div>
```

### 3. Skills

Update the skills section in `index.html` under the "Technical Skills" area. Add or remove skill tags as needed:

```html
<span class="skill-tag">Your Skill</span>
```

### 4. Research Publications

Edit the publications in the Research section:

```html
<div class="publication-item">
    <div class="publication-content">
        <h3 class="publication-title">Your Paper Title</h3>
        <p class="publication-meta">
            <span class="publication-venue">Conference Name</span>
            <span class="publication-authors">Author Role</span>
        </p>
        <p class="publication-description">Paper description...</p>
    </div>
</div>
```

### 5. Experience

Add your work experience to the timeline:

```html
<div class="timeline-item">
    <div class="timeline-dot"></div>
    <div class="timeline-content">
        <div class="timeline-date">Start - End Date</div>
        <h3 class="timeline-title">Job Title</h3>
        <h4 class="timeline-company">Company Name</h4>
        <p class="timeline-description">Description...</p>
        <ul class="timeline-achievements">
            <li>Achievement 1</li>
            <li>Achievement 2</li>
        </ul>
    </div>
</div>
```

### 6. Adding Images

Place your project images in the `assets/projects/` folder:

```
assets/
└── projects/
    ├── project1.jpg
    ├── project2.jpg
    ├── project3.jpg
    └── ...
```

**Recommended image specifications:**
- Format: JPG, PNG, or WebP
- Dimensions: 800x600px or similar aspect ratio (4:3)
- File size: < 500KB (optimized for web)
- Quality: 80-90%

If an image is not found, the portfolio will display a gradient background as a fallback.

### 7. Color Customization

Modify the color scheme in `style.css` by updating the CSS variables:

```css
:root {
    --bg-primary: #0a0e27;          /* Main background */
    --bg-secondary: #151b3d;        /* Secondary background */
    --neon-blue: #00d4ff;           /* Accent color 1 */
    --neon-purple: #a855f7;         /* Accent color 2 */
    --neon-pink: #ec4899;           /* Accent color 3 */
    /* ... more variables */
}
```

### 8. Contact Form Integration

The contact form currently shows a notification on submit. To integrate with a backend:

1. **Option 1: Email Service (EmailJS, Formspree)**
   - Sign up for a service like [EmailJS](https://www.emailjs.com/) or [Formspree](https://formspree.io/)
   - Update the form handling in `script.js`

2. **Option 2: Custom Backend**
   - Create an API endpoint
   - Update the form submission code:

```javascript
contactForm.addEventListener('submit', async (e) => {
    e.preventDefault();
    const formData = new FormData(contactForm);
    const data = Object.fromEntries(formData);

    try {
        const response = await fetch('/api/contact', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(data)
        });

        if (response.ok) {
            showNotification('Message sent successfully!', 'success');
            contactForm.reset();
        }
    } catch (error) {
        showNotification('Error sending message', 'error');
    }
});
```

## File Structure

```
myPortfolio/
├── index.html          # Main HTML file
├── style.css           # Styles and animations
├── script.js           # JavaScript functionality
├── README.md           # This file
└── assets/
    └── projects/       # Project images folder
```

## Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Custom properties, Grid, Flexbox, animations
- **JavaScript**: Vanilla JS (no frameworks)
- **Font Awesome**: Icons (loaded from CDN)

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Tips

1. **Optimize Images**: Use tools like [TinyPNG](https://tinypng.com/) or [Squoosh](https://squoosh.app/)
2. **Enable Caching**: Configure your server to cache static assets
3. **Use CDN**: Consider using a CDN for Font Awesome and other libraries
4. **Minify Files**: Minify CSS and JavaScript for production
5. **Lazy Loading**: Images already use lazy loading (keep it enabled)

## Deployment

### Option 1: GitHub Pages (Free)

1. Create a GitHub repository
2. Push your code to the repository
3. Go to Settings > Pages
4. Select the main branch as source
5. Your site will be live at `https://yourusername.github.io/repository-name/`

### Option 2: Netlify (Free)

1. Create a [Netlify](https://www.netlify.com/) account
2. Drag and drop your portfolio folder
3. Your site will be live instantly with a custom URL

### Option 3: Vercel (Free)

1. Create a [Vercel](https://vercel.com/) account
2. Import your project from GitHub
3. Deploy with one click

### Option 4: Traditional Hosting

Upload all files to your web hosting via FTP/SFTP to the public_html or www directory.

## Customization Examples

### Change Gradient Colors

```css
/* In style.css */
--gradient-primary: linear-gradient(135deg, #your-color-1 0%, #your-color-2 100%);
```

### Adjust Animation Speed

```css
/* In style.css */
--transition-fast: 0.2s ease;    /* Faster animations */
--transition-normal: 0.3s ease;  /* Normal speed */
--transition-slow: 0.5s ease;    /* Slower animations */
```

### Add More Project Categories

Add a data-category attribute to project cards and create filter buttons:

```html
<button class="filter-btn" data-filter="nlp">NLP</button>
<button class="filter-btn" data-filter="cv">Computer Vision</button>
```

## Accessibility

The portfolio includes:
- Semantic HTML5 elements
- ARIA labels for icon links
- Keyboard navigation support
- Sufficient color contrast
- Responsive text sizing

## License

This portfolio template is free to use for personal and commercial projects. Attribution is appreciated but not required.

## Support

For questions or issues:
1. Check the code comments in each file
2. Review this README
3. Search for similar issues online

## Credits

- **Font Awesome**: Icons
- **Google Fonts**: Typography (optional - currently using system fonts)
- **Design**: Custom modern dark theme

---

## Quick Start Checklist

- [ ] Update personal information in hero section
- [ ] Add your profile photo (optional)
- [ ] Customize the about section with your story
- [ ] Add your skills and technologies
- [ ] Include your projects with images
- [ ] List your publications/research
- [ ] Add work experience to timeline
- [ ] Update contact information
- [ ] Add project images to assets folder
- [ ] Test responsive design on mobile
- [ ] Configure contact form integration
- [ ] Deploy to hosting platform

---

**Built with ❤ for machine learning engineers showcasing their work**
