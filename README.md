# Personal Portfolio Website

A modern, responsive static website portfolio to showcase your technical skills, work experience, and projects.

## Features

- ✨ Responsive design that works on all devices
- 🎨 Modern, professional styling
- 📱 Mobile-friendly navigation
- 🎯 Smooth scrolling and animations
- 🚀 Fast loading and SEO-friendly
- 💼 Easy to customize and update

## File Structure

```
portfolio/
├── index.html       # Main HTML file
├── style.css        # Stylesheet
├── script.js        # JavaScript for interactivity
└── README.md        # This file
```

## How to Customize

### 1. Basic Information
Edit `index.html` and replace:
- `Your Name` - Your actual name
- `your.email@example.com` - Your email address
- `Your Name - Portfolio` - Page title

### 2. Update Sections

#### About Section
- Modify the about text in the "About Me" section (lines 53-58)
- Add or remove paragraphs as needed

#### Skills
- Update the four skill categories:
  - Languages
  - Frameworks & Libraries
  - Tools & Technologies
  - Other Skills
- Edit the `<li>` items in each category

#### Experience
- Add or modify job entries in the experience section
- Update job title, company, dates, and description
- Duplicate the `experience-item` div to add more jobs

#### Projects
- Add your project details in the projects section
- Update project title, description, technologies, and links
- Duplicate the `project-card` div to add more projects

#### Contact
- Update email address (change `your.email@example.com`)
- Add your social media profiles:
  - LinkedIn
  - GitHub
  - Twitter or other platforms

### 3. Styling Customization

Edit `style.css` to modify:
- **Colors**: Change the `:root` variables at the top
  - `--primary-color`: Main brand color (currently blue #2563eb)
  - `--text-dark`, `--text-light`: Text colors
  - `--bg-light`, `--bg-white`: Background colors
- **Fonts**: Modify the `font-family` in the `body` selector
- **Spacing**: Adjust padding and margins as needed

## Hosting Options

### Option 1: GitHub Pages (Free & Recommended)
1. Create a GitHub account (if you don't have one)
2. Create a new repository named `your-username.github.io`
3. Upload all files (index.html, style.css, script.js) to the repository
4. Your portfolio will be live at `https://your-username.github.io`

### Option 2: Netlify (Free & Easy)
1. Go to https://netlify.com
2. Sign up for a free account
3. Drag and drop your portfolio folder to deploy
4. Get a free custom domain or use Netlify's provided URL

### Option 3: Vercel (Free)
1. Go to https://vercel.com
2. Sign up with your GitHub account
3. Import your GitHub repository
4. Your site will be deployed automatically

### Option 4: Traditional Hosting
1. Purchase hosting from providers like:
   - Hostinger
   - Bluehost
   - GoDaddy
   - AWS S3
2. Upload your files via FTP or file manager
3. Point your domain to your hosting

## Local Preview

To view your portfolio locally before hosting:
1. Open `index.html` in your web browser
2. Or use a local server:
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Python 2
   python -m SimpleHTTPServer 8000
   
   # Node.js (install http-server first)
   npx http-server
   ```
3. Visit `http://localhost:8000` in your browser

## Tips for Success

1. **Be Specific**: Use concrete examples and metrics in your descriptions
   - Instead of "Built a website", say "Built a React e-commerce site that processes 1000+ daily transactions"

2. **Keep it Updated**: Regularly update with new projects and skills

3. **Add Real Links**: 
   - Make sure all project links work
   - Link to actual GitHub repositories
   - Add working contact information

4. **High-Quality Content**:
   - Use clear, professional language
   - Proofread for typos
   - Include project screenshots or links

5. **Optimize for Search**:
   - Update the `<title>` tag with your name
   - Add relevant keywords to descriptions

## SEO Tips

Add a meta description in `index.html` `<head>`:
```html
<meta name="description" content="Portfolio of [Your Name]. Full Stack Developer specializing in [Your Specialties].">
```

## Mobile Optimization

This portfolio is fully responsive and mobile-optimized. Test it on different devices:
- Desktop browsers
- Tablets
- Mobile phones (iOS and Android)

## Next Steps

1. Customize all content sections
2. Add your projects and experience
3. Test locally
4. Deploy to your chosen hosting platform
5. Share your portfolio link with recruiters and potential clients

## License

Feel free to use and modify this template for your personal portfolio.

---

**Last Updated**: 2026
**Version**: 1.0
