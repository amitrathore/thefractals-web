# The Fractals ☀️

Modern, responsive website for The Fractals.

## 🚀 Deploying to GitHub Pages with Custom Domain

### One-time Setup

1. Push this repository to GitHub:
```bash
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/thefractals-web.git
git push -u origin main
```

2. Enable GitHub Pages:
   - Go to your repository settings on GitHub
   - Navigate to "Pages" in the left sidebar
   - Under "Source", select "main" branch
   - Click "Save"

3. Configure Custom Domain (thefractals.co):

   **A. In GitHub:**
   - In the same "Pages" settings
   - Under "Custom domain", enter: `thefractals.co`
   - Click "Save"
   - Check "Enforce HTTPS" (may take a few minutes to become available)

   **B. In Your Domain Registrar (where you bought thefractals.co):**

   Add these DNS records:

   For the apex domain (thefractals.co):
   ```
   Type: A
   Name: @ (or leave blank)
   Value: 185.199.108.153

   Type: A
   Name: @ (or leave blank)
   Value: 185.199.109.153

   Type: A
   Name: @ (or leave blank)
   Value: 185.199.110.153

   Type: A
   Name: @ (or leave blank)
   Value: 185.199.111.153
   ```

   For www subdomain (recommended):
   ```
   Type: CNAME
   Name: www
   Value: YOUR_USERNAME.github.io
   ```

   **C. Wait for DNS Propagation:**
   - DNS changes can take 24-48 hours to fully propagate
   - You can check status at https://dnschecker.org
   - Your site will be live at `https://thefractals.co`

### Making Updates

After making changes to your site:
```bash
git add .
git commit -m "Update content"
git push
```

GitHub Pages will automatically rebuild and deploy your site within a few minutes.

## 📁 Project Structure

- `index.html` - Main HTML structure
- `styles.css` - All styling and design
- `script.js` - Interactive features and animations

## 🎨 Customization

All colors are defined as CSS variables in `styles.css` for easy theming:
- `--color-primary`: Main accent color (gold)
- `--color-secondary`: Secondary accent (orange)
- `--color-accent-blue`: Blue accent
- `--color-accent-purple`: Purple accent

## 📱 Features

- Fully responsive design
- Smooth scroll navigation
- Scroll-based animations
- Modern gradient effects
- Optimized for performance
