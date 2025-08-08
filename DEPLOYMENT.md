# Deployment Guide

This guide will help you deploy your portfolio website to various hosting platforms.

## 🚀 Quick Deploy Options

### 1. GitHub Pages (Free)
1. **Create a GitHub Repository**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourusername/portfolio.git
   git push -u origin main
   ```

2. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Click "Settings" → "Pages"
   - Select "Deploy from a branch"
   - Choose "main" branch and "/ (root)" folder
   - Click "Save"

3. **Your site will be available at**: `https://yourusername.github.io/portfolio`

### 2. Netlify (Free)
1. **Drag & Drop Method**
   - Go to [netlify.com](https://netlify.com)
   - Drag your project folder to the deploy area
   - Your site will be live instantly

2. **Git Integration**
   - Connect your GitHub repository
   - Netlify will auto-deploy on every push

### 3. Vercel (Free)
1. **Install Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **Deploy**
   ```bash
   vercel
   ```

3. **Follow the prompts and your site will be live**

### 4. Surge.sh (Free)
1. **Install Surge**
   ```bash
   npm install --global surge
   ```

2. **Deploy**
   ```bash
   surge
   ```

## 🌐 Custom Domain Setup

### 1. Purchase a Domain
- **Namecheap**: Affordable domains
- **GoDaddy**: Popular choice
- **Google Domains**: Clean interface

### 2. Configure DNS
For GitHub Pages:
- Add CNAME record: `yourusername.github.io`
- Point your domain to GitHub Pages

For Netlify:
- Add CNAME record: `your-site.netlify.app`
- Configure in Netlify dashboard

## 📱 Performance Optimization

### 1. Image Optimization
```bash
# Install image optimization tools
npm install -g imagemin-cli
npm install -g imagemin-mozjpeg imagemin-pngquant

# Optimize images
imagemin assets/* --out-dir=assets/optimized
```

### 2. Minify CSS and JS
```bash
# Install minification tools
npm install -g clean-css-cli uglify-js

# Minify CSS
cleancss -o styles.min.css styles.css

# Minify JS
uglifyjs script.js -o script.min.js
```

### 3. Enable Compression
For Netlify, create `netlify.toml`:
```toml
[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-XSS-Protection = "1; mode=block"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"

[[headers]]
  for = "*.css"
  [headers.values]
    Cache-Control = "public, max-age=31536000"

[[headers]]
  for = "*.js"
  [headers.values]
    Cache-Control = "public, max-age=31536000"
```

## 🔧 Environment-Specific Configurations

### 1. Production Build
Create a build script in `package.json`:
```json
{
  "scripts": {
    "build": "npm run optimize-images && npm run minify",
    "optimize-images": "imagemin assets/* --out-dir=dist/assets/",
    "minify": "cleancss -o dist/styles.min.css styles.css && uglifyjs script.js -o dist/script.min.js"
  }
}
```

### 2. Environment Variables
For dynamic content, use environment variables:
```javascript
// script.js
const API_URL = process.env.API_URL || 'https://api.example.com';
const CONTACT_EMAIL = process.env.CONTACT_EMAIL || 'default@example.com';
```

## 📊 Analytics Setup

### 1. Google Analytics
Add to `<head>` in `index.html`:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### 2. Google Search Console
1. Add your site to Google Search Console
2. Verify ownership (usually via HTML file or meta tag)
3. Submit sitemap

## 🔒 Security Headers

### 1. Content Security Policy
Add to `<head>`:
```html
<meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self' 'unsafe-inline' https://www.googletagmanager.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: https:; connect-src 'self' https://www.google-analytics.com;">
```

### 2. Security Headers (Netlify)
```toml
[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-XSS-Protection = "1; mode=block"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
    Permissions-Policy = "camera=(), microphone=(), geolocation=()"
```

## 📈 Monitoring

### 1. Uptime Monitoring
- **UptimeRobot**: Free uptime monitoring
- **Pingdom**: Advanced monitoring
- **StatusCake**: Comprehensive monitoring

### 2. Performance Monitoring
- **Google PageSpeed Insights**: Performance analysis
- **GTmetrix**: Detailed performance reports
- **WebPageTest**: Advanced testing

## 🚨 Troubleshooting

### Common Issues

1. **Images Not Loading**
   - Check file paths
   - Ensure images are in the correct directory
   - Verify file permissions

2. **CSS Not Loading**
   - Check file path in HTML
   - Verify CSS file exists
   - Check for syntax errors

3. **JavaScript Errors**
   - Open browser console (F12)
   - Check for syntax errors
   - Verify file paths

4. **Mobile Responsiveness**
   - Test on different devices
   - Use browser dev tools
   - Check viewport meta tag

### Debug Checklist
- [ ] All files are in the correct directory
- [ ] File names match exactly (case-sensitive)
- [ ] No syntax errors in HTML, CSS, or JS
- [ ] Images are optimized and web-ready
- [ ] All links are working
- [ ] Contact form is functional
- [ ] Theme toggle works
- [ ] Mobile menu works
- [ ] All animations are smooth

## 📞 Support

If you encounter issues:
1. Check the troubleshooting section above
2. Review browser console for errors
3. Test on different browsers
4. Check hosting platform documentation
5. Open an issue on GitHub

---

**Happy Deploying! 🎉** 