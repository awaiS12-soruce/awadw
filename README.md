# Unlawl Bot - Website

A modern, responsive website for the Unlawl Discord Bot featuring advanced moderation tools, fun commands, and comprehensive community management features.

## 🌟 Features

- **Modern Design**: Dark theme with gradient animations and smooth transitions
- **Responsive Layout**: Optimized for desktop, tablet, and mobile devices
- **Interactive Elements**: Scroll animations, counter effects, and hover interactions
- **Performance Optimized**: Fast loading with efficient JavaScript and CSS
- **SEO Friendly**: Semantic HTML structure with proper meta tags

## 📁 Project Structure

```
website/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and animations
├── script.js           # JavaScript functionality
└── README.md          # This file
```

## 🚀 Deployment to Netlify

### Option 1: Deploy via GitHub (Recommended)

1. **Create a GitHub Repository**
   - Go to [GitHub.com](https://github.com)
   - Click "New repository"
   - Name it something like `unlawl-bot-website`
   - Make it public or private as preferred
   - Don't initialize with README (we already have one)

2. **Upload Files to GitHub**
   ```bash
   # Initialize git in your website folder
   cd website/
   git init

   # Add all files
   git add .

   # Create initial commit
   git commit -m "Initial commit - Unlawl Bot website"

   # Add your GitHub repository as remote
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

   # Push to GitHub
   git push -u origin master
   ```

3. **Deploy to Netlify**
   - Go to [Netlify.com](https://netlify.com)
   - Sign up/Login
   - Click "Add new site" → "Import an existing project"
   - Choose "Deploy with GitHub"
   - Authorize Netlify to access your GitHub
   - Select your repository
   - Branch: `master` or `main`
   - Build command: Leave empty (static site)
   - Publish directory: `./` (root directory)
   - Click "Deploy site"

4. **Custom Domain (Optional)**
   - Go to Site settings → Domain management
   - Add your custom domain or use the provided netlify.app subdomain

### Option 2: Manual Deploy

1. **Zip the files**
   ```bash
   cd website/
   zip -r ../unlawl-bot-website.zip .
   ```

2. **Deploy via Netlify Dashboard**
   - Go to [Netlify.com](https://netlify.com)
   - Click "Add new site" → "Deploy manually"
   - Drag and drop your ZIP file
   - Or upload via the web interface

## 🎨 Customization

### Colors
The website uses CSS custom properties for easy theming:
```css
:root {
    --primary-color: #5865f2;    /* Discord brand color */
    --secondary-color: #57f287;  /* Success green */
    --accent-color: #fee75c;     /* Warning yellow */
    --danger-color: #ed4245;     /* Error red */
}
```

### Bot Information
Update the following in `index.html`:
- Bot name and description
- Command examples
- Statistics numbers
- Feature descriptions
- Social links

### Images
- Replace favicon and meta image tags
- Add your bot's logo/avatar
- Update social media icons

## 📱 Responsive Design

The website is fully responsive with breakpoints at:
- Desktop: 1200px+
- Tablet: 768px - 1199px
- Mobile: Below 768px

## ⚡ Performance Features

- **Lazy Loading**: Images and animations load when needed
- **Optimized Assets**: Compressed CSS and JavaScript
- **Smooth Animations**: 60fps animations with hardware acceleration
- **Efficient JavaScript**: Event delegation and throttled scroll handlers

## 🛠️ Development

### Local Development
1. Open `index.html` in your browser
2. Use a local server for best results:
   ```bash
   # Using Python
   python -m http.server 8000

   # Using Node.js
   npx serve .

   # Using PHP
   php -S localhost:8000
   ```

### Browser Support
- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

## 📊 Analytics (Optional)

Add Google Analytics or other tracking:
1. Get your tracking ID
2. Add to `<head>` section in `index.html`:
   ```html
   <!-- Global site tag (gtag.js) - Google Analytics -->
   <script async src="https://www.googletagmanager.com/gtag/js?id=GA_TRACKING_ID"></script>
   <script>
     window.dataLayer = window.dataLayer || [];
     function gtag(){dataLayer.push(arguments);}
     gtag('js', new Date());
     gtag('config', 'GA_TRACKING_ID');
   </script>
   ```

## 🔧 Troubleshooting

### Common Issues

**Website not loading**
- Check file paths in HTML
- Ensure all files are in the same directory
- Try a different browser

**Styles not applying**
- Check CSS file path
- Clear browser cache
- Check for JavaScript errors

**JavaScript not working**
- Check console for errors
- Ensure script.js is loaded after HTML
- Check for conflicting scripts

### Performance Issues
- Minimize and compress CSS/JS for production
- Optimize images
- Use CDN for external resources

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For support or questions:
- Create an issue on GitHub
- Join our Discord server
- Check the documentation

## 🔄 Updates

The website is designed to be easily updated:
- Change content in `index.html`
- Modify styles in `styles.css`
- Add functionality in `script.js`
- Deploy changes to see updates instantly

---

**Made with ❤️ for the Discord community**

*Last updated: 2024*
