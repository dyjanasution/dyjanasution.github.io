# Quick Customization Guide

This guide provides quick reference for the most common customizations you'll want to make.

## 1. Update Your Name and Title

**File**: [index.html](index.html)

**Location**: Lines 50-55 (Hero section)

```html
<h1 class="hero-title">
    <span class="gradient-text">Machine Learning</span>
    <br>Engineer & Researcher
</h1>
<p class="hero-subtitle">Transforming data into intelligent solutions</p>
```

## 2. Change Colors

**File**: [style.css](style.css)

**Location**: Lines 1-30 (CSS Variables)

```css
:root {
    /* Background Colors */
    --bg-primary: #0a0e27;          /* Main dark background */
    --bg-secondary: #151b3d;        /* Card backgrounds */
    --bg-tertiary: #1a2244;         /* Elevated elements */

    /* Neon Accent Colors */
    --neon-blue: #00d4ff;           /* Primary accent */
    --neon-purple: #a855f7;         /* Secondary accent */
    --neon-pink: #ec4899;           /* Tertiary accent */
    --neon-green: #10b981;          /* Success/positive */
    --neon-orange: #f59e0b;         /* Warning/highlight */
}
```

### Popular Color Schemes

**Cyberpunk Theme**:
```css
--neon-blue: #00ffff;
--neon-purple: #ff00ff;
--neon-pink: #ff0080;
```

**Ocean Theme**:
```css
--neon-blue: #0077be;
--neon-purple: #5e60ce;
--neon-pink: #7209b7;
```

**Matrix Theme**:
```css
--neon-blue: #00ff41;
--neon-purple: #00ff41;
--neon-pink: #39ff14;
```

## 3. Update Contact Information

**File**: [index.html](index.html)

**Location**: Lines 450-470 (Contact section)

```html
<a href="mailto:your.email@example.com" class="contact-method">
    <i class="fas fa-envelope"></i>
    <span>your.email@example.com</span>
</a>
<a href="https://linkedin.com/in/yourprofile" class="contact-method">
    <i class="fab fa-linkedin"></i>
    <span>linkedin.com/in/yourprofile</span>
</a>
<a href="https://github.com/yourprofile" class="contact-method">
    <i class="fab fa-github"></i>
    <span>github.com/yourprofile</span>
</a>
```

## 4. Add Your Skills

**File**: [index.html](index.html)

**Location**: Lines 130-160 (Skills section)

```html
<div class="skill-category">
    <h4><i class="fas fa-code"></i> Languages</h4>
    <div class="skill-tags">
        <span class="skill-tag">Python</span>
        <span class="skill-tag">Your Skill</span>
        <!-- Add more skills -->
    </div>
</div>
```

### Skill Icons Reference

- `<i class="fas fa-code"></i>` - Programming
- `<i class="fas fa-robot"></i>` - ML/AI
- `<i class="fas fa-tools"></i>` - Tools
- `<i class="fas fa-database"></i>` - Data
- `<i class="fas fa-cloud"></i>` - Cloud
- `<i class="fas fa-chart-line"></i>` - Analytics

## 5. Add a Project

**File**: [index.html](index.html)

**Location**: Lines 180-250 (Projects section)

**Template**:
```html
<div class="project-card" data-category="your-category">
    <div class="project-image">
        <div class="project-overlay">
            <div class="project-links">
                <a href="your-demo-url" class="project-link">
                    <i class="fas fa-external-link-alt"></i>
                </a>
                <a href="your-github-url" class="project-link">
                    <i class="fab fa-github"></i>
                </a>
            </div>
        </div>
        <img src="assets/projects/your-image.jpg"
             alt="Your Project"
             onerror="this.style.background='linear-gradient(135deg, #667eea 0%, #764ba2 100%)'">
    </div>
    <div class="project-content">
        <div class="project-category">Your Category</div>
        <h3 class="project-title">Your Project Title</h3>
        <p class="project-description">
            Describe your project, its impact, and key achievements.
            Keep it concise and highlight the most important metrics.
        </p>
        <div class="project-tech">
            <span>Tech 1</span>
            <span>Tech 2</span>
            <span>Tech 3</span>
        </div>
    </div>
</div>
```

### Project Categories

- `data-category="cv"` - Computer Vision
- `data-category="nlp"` - Natural Language Processing
- `data-category="deep-learning"` - Deep Learning
- `data-category="mlops"` - MLOps
- `data-category="rl"` - Reinforcement Learning

## 6. Add Work Experience

**File**: [index.html](index.html)

**Location**: Lines 360-420 (Experience section)

**Template**:
```html
<div class="timeline-item">
    <div class="timeline-dot"></div>
    <div class="timeline-content">
        <div class="timeline-date">2022 - Present</div>
        <h3 class="timeline-title">Your Job Title</h3>
        <h4 class="timeline-company">Company Name</h4>
        <p class="timeline-description">
            Brief description of your role and responsibilities.
        </p>
        <ul class="timeline-achievements">
            <li>Achievement or impact #1 with metrics</li>
            <li>Achievement or impact #2 with metrics</li>
            <li>Achievement or impact #3 with metrics</li>
        </ul>
        <div class="timeline-tech">
            <span>Technology 1</span>
            <span>Technology 2</span>
            <span>Technology 3</span>
        </div>
    </div>
</div>
```

## 7. Update Research Metrics

**File**: [index.html](index.html)

**Location**: Lines 340-350 (Research metrics)

```html
<div class="metric-card">
    <i class="fas fa-file-alt"></i>
    <div class="metric-value">12</div>
    <div class="metric-label">Publications</div>
</div>
```

### Available Icons

- `fas fa-file-alt` - Publications
- `fas fa-quote-right` - Citations
- `fas fa-star` - GitHub Stars
- `fas fa-users` - Collaborations
- `fas fa-award` - Awards
- `fas fa-code-branch` - Projects

## 8. Modify Animation Speed

**File**: [style.css](style.css)

**Location**: Lines 20-25

```css
/* Faster animations */
--transition-fast: 0.15s ease;
--transition-normal: 0.25s ease;
--transition-slow: 0.4s ease;

/* Slower animations */
--transition-fast: 0.3s ease;
--transition-normal: 0.5s ease;
--transition-slow: 0.8s ease;
```

## 9. Adjust Section Spacing

**File**: [style.css](style.css)

**Location**: Lines 26-30

```css
/* More compact */
--spacing-lg: 3rem;
--spacing-xl: 4rem;

/* More spacious */
--spacing-lg: 5rem;
--spacing-xl: 8rem;
```

## 10. Change Font Family

**File**: [style.css](style.css)

**Location**: Lines 34-35

```css
/* Add Google Fonts link to HTML first */
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700;800&display=swap" rel="stylesheet">

/* Then update CSS */
--font-primary: 'Poppins', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
```

### Recommended Font Pairs

**Modern Tech**:
```css
--font-primary: 'Inter', sans-serif;
--font-mono: 'JetBrains Mono', monospace;
```

**Professional**:
```css
--font-primary: 'Roboto', sans-serif;
--font-mono: 'Source Code Pro', monospace;
```

**Contemporary**:
```css
--font-primary: 'Poppins', sans-serif;
--font-mono: 'Fira Code', monospace;
```

## Common Tasks

### Remove a Section

1. Delete the `<section>` element from [index.html](index.html)
2. Remove the corresponding navigation link

### Add Social Media Icons

**File**: [index.html](index.html) (Footer)

```html
<a href="your-url" target="_blank" aria-label="Platform Name">
    <i class="fab fa-platform-icon"></i>
</a>
```

**Icon Classes**:
- GitHub: `fab fa-github`
- LinkedIn: `fab fa-linkedin`
- Twitter: `fab fa-twitter`
- Instagram: `fab fa-instagram`
- Medium: `fab fa-medium`
- YouTube: `fab fa-youtube`
- Stack Overflow: `fab fa-stack-overflow`

### Change Button Styles

**File**: [style.css](style.css)

**Location**: Lines 400-430

```css
.btn-primary {
    background: linear-gradient(135deg, #your-color-1 0%, #your-color-2 100%);
    /* Adjust other properties */
}
```

### Disable Animations

**File**: [style.css](style.css)

Add at the end:

```css
/* Disable all animations */
* {
    animation: none !important;
    transition: none !important;
}
```

### Change Logo

**File**: [index.html](index.html)

**Location**: Lines 15-19 (Navigation)

```html
<div class="nav-logo">
    <span class="logo-bracket">&lt;</span>
    <span class="logo-text">Your Name</span>
    <span class="logo-bracket">/&gt;</span>
</div>
```

Or replace with an image:

```html
<div class="nav-logo">
    <img src="assets/logo.png" alt="Your Name" style="height: 40px;">
</div>
```

## Testing Checklist

After customization:

- [ ] Test on desktop (1920x1080)
- [ ] Test on tablet (768x1024)
- [ ] Test on mobile (375x667)
- [ ] Check all links work
- [ ] Verify images load correctly
- [ ] Test contact form
- [ ] Check smooth scrolling
- [ ] Verify animations work
- [ ] Test in multiple browsers
- [ ] Check accessibility (contrast, keyboard navigation)

## Need More Help?

1. Check comments in the code files
2. Review the main [README.md](README.md)
3. Inspect elements in browser DevTools
4. Search for specific questions online

---

**Pro Tip**: Use browser DevTools (F12) to test changes in real-time before editing the actual files!
