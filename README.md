# Modern Personal Portfolio Website

A stunning, fully responsive personal portfolio website built with HTML, CSS, and JavaScript. Features a modern design with dark/light theme toggle, smooth animations, and glassmorphism effects.

## ✨ Features

### 🎨 Design & UI
- **Modern Glassmorphism Design**: Beautiful glass-like cards with backdrop blur effects
- **Dark/Light Theme Toggle**: Seamless theme switching with persistent preferences
- **Animated Background**: Moving grid pattern with floating particles
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Smooth Animations**: Micro-interactions and hover effects throughout

### 🚀 Sections
1. **Hero Section**: Floating profile image with animated glow effect
2. **About Me**: Glowing border card with statistics
3. **Projects**: Grid-based cards with hover animations and tech badges
4. **Research Work**: Dedicated section for academic work with download options
5. **Education**: Timeline-based layout with achievements
6. **Skills**: Animated skill bars with technology logos
7. **Testimonials**: Auto-playing carousel with navigation controls
8. **Contact**: Animated form with social media links

### 🎯 Interactive Features
- **Smooth Scrolling**: Navigation with smooth section transitions
- **Mobile Navigation**: Hamburger menu for mobile devices
- **Form Validation**: Contact form with real-time validation
- **Testimonials Carousel**: Auto-playing with manual controls
- **Skill Animations**: Progress bars that animate on scroll
- **Parallax Effects**: Subtle parallax scrolling for depth
- **Cursor Trail**: Interactive cursor trail effect

### 📱 Responsive Features
- **Mobile-First Design**: Optimized for all screen sizes
- **Touch-Friendly**: Large touch targets for mobile devices
- **Flexible Grid**: CSS Grid and Flexbox for responsive layouts
- **Optimized Images**: Responsive images with proper sizing

## 🛠️ Technologies Used

- **HTML5**: Semantic markup with accessibility features
- **CSS3**: Modern CSS with custom properties, Grid, Flexbox
- **JavaScript (ES6+)**: Vanilla JavaScript with modern features
- **Font Awesome**: Icons for UI elements
- **Google Fonts**: Inter font family for typography

## 📁 Project Structure

```
portfolio-website/
├── index.html              # Main HTML file
├── styles.css              # Complete CSS styles
├── script.js               # JavaScript functionality
├── assets/                 # Images and assets
│   ├── profile.png         # Your profile image
│   ├── project1.jpg        # Project screenshots
│   ├── project2.jpg
│   ├── project3.jpg
│   ├── avatar1.jpg         # Testimonial avatars
│   ├── avatar2.jpg
│   ├── avatar3.jpg
│   ├── resume.pdf          # Downloadable resume
│   ├── favicon.ico         # Website favicon
│   └── README.md           # Assets documentation
└── README.md               # Project documentation
```

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- Basic knowledge of HTML, CSS, and JavaScript (for customization)

### Installation

1. **Clone or Download**
   ```bash
   git clone <repository-url>
   # or download the ZIP file
   ```

2. **Open the Project**
   - Navigate to the project directory
   - Open `index.html` in your web browser
   - Or use a local server for better development experience

3. **Local Server (Optional)**
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve .
   
   # Using PHP
   php -S localhost:8000
   ```

4. **View the Website**
   - Open your browser and go to `http://localhost:8000`

## 🎨 Customization Guide

### 1. Personal Information
Edit `index.html` to update your personal details:
- Name and title in the hero section
- About me content
- Project descriptions and links
- Education timeline
- Contact information

### 2. Colors and Theme
Modify CSS variables in `styles.css`:
```css
:root {
    --primary-color: #6366f1;    /* Main brand color */
    --secondary-color: #8b5cf6;  /* Secondary color */
    --accent-color: #06b6d4;     /* Accent color */
    /* ... other variables */
}
```

### 3. Images and Assets
Replace placeholder images in the `assets/` directory:
- `profile.png`: Your professional headshot
- `project1.jpg`, `project2.jpg`, `project3.jpg`: Project screenshots
- `avatar1.jpg`, `avatar2.jpg`, `avatar3.jpg`: Testimonial avatars
- `resume.pdf`: Your downloadable resume
- `favicon.ico`: Website favicon

### 4. Projects Section
Update project information in the HTML:
```html
<div class="project-card">
    <div class="project-image">
        <img src="assets/your-project.jpg" alt="Project Name">
    </div>
    <div class="project-content">
        <h3>Your Project Name</h3>
        <p>Project description</p>
        <div class="project-tech">
            <span class="tech-badge">Technology</span>
        </div>
    </div>
</div>
```

### 5. Skills Section
Modify skill levels and technologies:
```html
<div class="skill-item">
    <div class="skill-logo">
        <i class="fab fa-python"></i>
    </div>
    <div class="skill-info">
        <span class="skill-name">Python</span>
        <div class="skill-bar">
            <div class="skill-progress" data-progress="95"></div>
        </div>
    </div>
</div>
```

### 6. Contact Information
Update contact details and social media links:
```html
<div class="contact-item">
    <div class="contact-icon">
        <i class="fas fa-envelope"></i>
    </div>
    <div class="contact-details">
        <h4>Email</h4>
        <p>your.email@example.com</p>
    </div>
</div>
```

## 🎯 SEO Optimization

The website includes:
- Semantic HTML structure
- Meta tags for social sharing
- Open Graph tags
- Proper heading hierarchy
- Alt text for images
- Descriptive page title

## 📱 Browser Support

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 🚀 Performance Features

- **Optimized CSS**: Efficient selectors and minimal redundancy
- **Lazy Loading**: Images load as needed
- **Smooth Animations**: Hardware-accelerated CSS animations
- **Minimal JavaScript**: Lightweight and efficient code
- **Responsive Images**: Proper sizing for different devices

## 🔧 Advanced Customization

### Adding New Sections
1. Add HTML structure in `index.html`
2. Add corresponding CSS in `styles.css`
3. Add any JavaScript functionality in `script.js`

### Custom Animations
Add new keyframes in `styles.css`:
```css
@keyframes yourAnimation {
    0% { /* initial state */ }
    100% { /* final state */ }
}
```

### Additional Features
- **Blog Section**: Add a blog or articles section
- **Portfolio Gallery**: Image gallery for projects
- **Services Section**: List your services
- **Pricing Section**: If you offer services
- **Blog Integration**: Connect to a CMS

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📞 Support

If you have any questions or need help with customization:
1. Check the documentation above
2. Review the code comments
3. Open an issue on GitHub

## 🎉 Credits

- **Font Awesome**: Icons
- **Google Fonts**: Inter font family
- **CSS Grid & Flexbox**: Modern layout techniques
- **Glassmorphism Design**: Modern UI trend

---

**Made with ❤️ for showcasing your amazing work!** 