# Vision Academy School Website

A modern, responsive website for Vision Academy - a CBC (Competency-Based Curriculum) based educational institution offering programs from Kindergarten to Junior Secondary School.

## Features

### 📚 Core Features
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **CBC Curriculum Information**: Detailed breakdown of all educational levels
- **Online Application Form**: Easy-to-use application system for new students
- **Contact Form**: Direct communication channel with the school
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Interactive Navigation**: Smooth scrolling and active link highlighting

### 🎓 Academic Levels Covered
1. **Pre-Primary (PP1 & PP2)** - Ages 4-6
2. **Lower Primary (Grades 1-3)** - Ages 6-9
3. **Upper Primary (Grades 4-6)** - Ages 9-12
4. **Junior Secondary (Grades 7-9)** - Ages 12-15

### 🎨 Website Sections
- **Home**: Hero section with call-to-action buttons
- **About**: Mission, vision, and core values
- **Academics**: Comprehensive curriculum information
- **Admissions**: Requirements and application form
- **Gallery**: Visual showcase (ready for images)
- **Contact**: Contact information and inquiry form

## File Structure

```
vision-academy/
│
├── index.html          # Main HTML file
├── styles.css          # CSS stylesheet
├── script.js           # JavaScript functionality
└── README.md          # Documentation
```

## Setup Instructions

### Option 1: Simple Setup (Local Viewing)
1. Download all files (index.html, styles.css, script.js)
2. Keep all files in the same folder
3. Double-click `index.html` to open in your browser

### Option 2: Web Hosting
1. Upload all files to your web hosting service
2. Ensure files are in the root directory or public_html folder
3. Access via your domain name

### Option 3: GitHub Pages
1. Create a new GitHub repository
2. Upload all files
3. Go to Settings > Pages
4. Select main branch and save
5. Access via the provided GitHub Pages URL

## Customization Guide

### Changing School Information

#### Update School Name
Search and replace "Vision Academy" in `index.html` with your school name.

#### Update Contact Information
In `index.html`, find the contact section and update:
- Phone numbers
- Email addresses
- Physical address
- Office hours

```html
<!-- Find and update these sections -->
<p>+254 700 000 000<br>+254 733 000 000</p>
<p>info@visionacademy.ac.ke<br>admissions@visionacademy.ac.ke</p>
```

#### Update Colors
In `styles.css`, modify the color variables:

```css
:root {
    --primary-color: #2c3e50;      /* Main color */
    --secondary-color: #3498db;    /* Accent color */
    --accent-color: #e74c3c;       /* Button color */
    --success-color: #27ae60;      /* Success color */
}
```

### Adding Real Images

#### Logo
Replace the icon in the navigation:
```html
<!-- In index.html, replace -->
<i class="fas fa-graduation-cap"></i>
<!-- With -->
<img src="logo.png" alt="Vision Academy Logo" style="height: 40px;">
```

#### Hero Section Background
Add a background image to the hero section in `styles.css`:
```css
.hero {
    background-image: url('images/hero-bg.jpg');
    background-size: cover;
    background-position: center;
}
```

#### Gallery Images
Replace placeholders in `index.html`:
```html
<!-- Replace -->
<div class="gallery-placeholder">
    <i class="fas fa-chalkboard-teacher"></i>
    <p>Classroom Activities</p>
</div>
<!-- With -->
<img src="images/classroom.jpg" alt="Classroom Activities">
```

## Form Integration

### Connecting Forms to Backend

The forms currently show alerts. To connect to a backend:

#### Option 1: EmailJS (Free, No Backend Required)
1. Sign up at [EmailJS](https://www.emailjs.com/)
2. Add this script to `index.html` before closing `</body>`:
```html
<script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
```
3. Update form submission in `script.js`

#### Option 2: PHP Backend
Create a `submit-application.php` file:
```php
<?php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $name = $_POST['studentName'];
    $email = $_POST['email'];
    // Process form data
    // Send email
    // Save to database
}
?>
```

Update form action in `index.html`:
```html
<form id="applicationForm" action="submit-application.php" method="POST">
```

#### Option 3: Google Forms
1. Create a Google Form with matching fields
2. Get the form action URL
3. Replace form action in HTML

## Features Explanation

### Responsive Navigation
- Mobile hamburger menu activates on screens < 768px
- Smooth scrolling to sections
- Active link highlighting based on scroll position

### Form Validation
- Real-time email validation
- Phone number format checking
- Required field validation
- Visual feedback on errors

### Animations
- Fade-in effects on scroll
- Hover effects on cards and buttons
- Smooth transitions throughout

### Back to Top Button
- Appears after scrolling 300px
- Smooth scroll to top
- Fixed position in bottom-right corner

## Browser Compatibility

- ✅ Chrome (recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Opera
- ⚠️ Internet Explorer (limited support)

## Performance Optimization Tips

1. **Image Optimization**
   - Compress images before uploading
   - Use WebP format where possible
   - Implement lazy loading for images

2. **Minification**
   - Minify CSS and JavaScript files for production
   - Use online tools like [CSS Minifier](https://cssminifier.com/)

3. **Caching**
   - Add cache headers if using a web server
   - Use CDN for Font Awesome icons

## Adding New Features

### Adding a News/Events Section
1. Create a new section in `index.html`:
```html
<section id="news" class="news">
    <div class="container">
        <div class="section-header">
            <h2>Latest News</h2>
        </div>
        <!-- News items here -->
    </div>
</section>
```

2. Add corresponding styles in `styles.css`
3. Add navigation link

### Adding a Student Portal Login
1. Create login button in navigation
2. Create modal or separate page for login
3. Integrate with your student management system

### Adding Photo Gallery with Lightbox
1. Replace gallery placeholders with actual images
2. Implement lightbox functionality (already scaffolded in script.js)
3. Add image thumbnails and full-size versions

## SEO Optimization

Add these meta tags to `<head>` in `index.html`:

```html
<meta name="description" content="Vision Academy - CBC based education from Kindergarten to Junior Secondary in Nairobi, Kenya">
<meta name="keywords" content="CBC school Kenya, Vision Academy, Nairobi school, Junior Secondary">
<meta name="author" content="Vision Academy">

<!-- Open Graph for social media -->
<meta property="og:title" content="Vision Academy - CBC Based Education">
<meta property="og:description" content="Quality education from Kindergarten to Junior Secondary">
<meta property="og:image" content="images/school-logo.jpg">
<meta property="og:url" content="https://yourwebsite.com">
```

## Security Considerations

1. **Form Submissions**: Implement CSRF protection
2. **Input Validation**: Always validate on server-side
3. **SQL Injection**: Use prepared statements if saving to database
4. **XSS Protection**: Sanitize all user inputs
5. **HTTPS**: Use SSL certificate for secure connections

## Support and Maintenance

### Regular Updates
- Keep Font Awesome CDN link updated
- Update browser compatibility list
- Review and update contact information
- Add new student testimonials and photos

### Analytics Integration
Add Google Analytics to track visitors:
```html
<!-- Add to <head> -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_TRACKING_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_TRACKING_ID');
</script>
```

## Troubleshooting

### Forms not submitting
- Check browser console for JavaScript errors
- Verify all form field names match JavaScript code
- Ensure form has proper action and method attributes

### Styles not loading
- Verify CSS file path is correct
- Check for CSS syntax errors
- Clear browser cache

### Mobile menu not working
- Verify JavaScript file is loaded
- Check for JavaScript errors in console
- Ensure hamburger ID matches JavaScript selector

## Credits

- **Icons**: Font Awesome 6.4.0
- **Design**: Custom responsive design
- **Fonts**: System fonts (Segoe UI, etc.)

## License

This website template is provided as-is for educational institutions. Feel free to modify and use for your school.

## Contact

For technical support or questions about this website:
- Email: webmaster@visionacademy.ac.ke
- Phone: +254 700 000 000

---

**Vision Academy** - Empowering learners through competency-based education