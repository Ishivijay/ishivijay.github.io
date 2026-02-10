# Resume Website

A professional GitHub Pages site showcasing my resume.

## Features

- 📄 Embedded PDF viewer
- 📱 Fully responsive design
- 🎨 Modern, clean interface
- ⬇️ PDF download option
- 🔗 Contact links

## Deployment to GitHub Pages

### Option 1: Using GitHub Web Interface

1. Create a new repository on GitHub (name it `yourusername.github.io` for a user site, or any name for a project site)
2. Upload these files to the repository:
   - `index.html`
   - `style.css`
   - `Ishi_CV.pdf`
   - `README.md`
3. Go to repository Settings → Pages
4. Under "Source", select the branch (usually `main`) and folder (usually `/ (root)`)
5. Click Save
6. Your site will be published at `https://yourusername.github.io/` or `https://yourusername.github.io/repository-name/`

### Option 2: Using Git Command Line

```bash
# Initialize git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit: Add resume website"

# Add remote repository (replace with your GitHub repo URL)
git remote add origin https://github.com/yourusername/repository-name.git

# Push to GitHub
git branch -M main
git push -u origin main
```

Then follow steps 3-6 from Option 1 to enable GitHub Pages.

## Customization

### Update Contact Information

Edit the contact links in `index.html`:

```html
<!-- Find and update these lines in the contact section -->
<a href="mailto:your.email@example.com" class="contact-link">
<a href="https://linkedin.com/in/yourprofile" target="_blank" class="contact-link">
<a href="https://github.com/yourusername" target="_blank" class="contact-link">
```

### Change Color Scheme

Edit the CSS variables in `style.css`:

```css
:root {
    --primary-color: #2563eb;      /* Main blue color */
    --primary-dark: #1e40af;       /* Darker blue for hovers */
    --text-primary: #1f2937;       /* Main text color */
    --text-secondary: #6b7280;     /* Secondary text color */
}
```

### Update Name and Title

Edit the title and header in `index.html`:

```html
<title>Resume - Your Name</title>
<h1>Your Name</h1>
```

## Browser Compatibility

The site works on all modern browsers including:
- Chrome
- Firefox
- Safari
- Edge

## License

Feel free to use this template for your own resume website!
