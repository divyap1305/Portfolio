> **Note**: Durable release notes have been moved to CHANGELOG.md. This file can be archived later.

# 🚀 Deployment Guide for Vercel

This guide will help you deploy your portfolio to Vercel in minutes.

## What is Vercel?

Vercel is a cloud platform optimized for deploying static sites and frontend applications. It's:
- **Free** for personal projects
- **Fast** with global CDN
- **Easy** with GitHub integration
- **Professional** with custom domains

## Deployment Methods

### Method 1: Deploy via GitHub (Recommended) ⭐

#### Step 1: Initialize Git Repository
```bash
# Navigate to your project folder
cd portfolio-divya

# Initialize git
git init

# Add all files
git add .

# Create first commit
git commit -m "Initial commit: portfolio website"

# Rename branch to main
git branch -M main
```

#### Step 2: Create GitHub Repository
1. Go to [github.com/new](https://github.com/new)
2. Name it `portfolio-divya`
3. Click "Create repository"
4. Follow the commands shown:

```bash
# Link local repo to GitHub
git remote add origin https://github.com/YOUR_USERNAME/portfolio-divya.git

# Push to GitHub
git push -u origin main
```

#### Step 3: Deploy on Vercel
1. Visit [vercel.com](https://vercel.com)
2. Click "Sign Up" → Choose "Continue with GitHub"
3. Authorize Vercel to access your GitHub
4. Click "New Project"
5. Select `portfolio-divya` repository
6. Leave settings as default
7. Click "Deploy"
8. Wait ~1 minute for deployment
9. Get your live URL! 🎉

### Method 2: Direct Upload to Vercel

1. Visit [vercel.com/new/static](https://vercel.com/new/static)
2. Click "Continue with GitHub" (or email)
3. Drag and drop your `portfolio-divya` folder
4. Wait for deployment
5. Done! Your site is live

### Method 3: Using Vercel CLI

```bash
# Install Vercel CLI globally
npm i -g vercel

# Navigate to project folder
cd portfolio-divya

# Deploy
vercel

# Follow prompts:
# - Link to existing project: No
# - Set project name: portfolio-divya
# - Set directory: ./
# - Override settings: No (if prompted)

# Visit the provided URL to see your site live
```

## Custom Domain Setup

### Add Custom Domain to Vercel

1. Go to your Vercel dashboard
2. Select your project (`portfolio-divya`)
3. Click "Settings" → "Domains"
4. Enter your custom domain (e.g., `divya.com`)
5. Choose DNS provider option
6. Update DNS records as shown:

**Example DNS Records:**
```
Type    Name    Value
CNAME   www     cname.vercel-dns.com.
A       @       76.76.19.132
```

7. Click "Add" and wait for verification (usually 24 hours)

### Using GoDaddy as DNS Provider
1. Login to GoDaddy
2. Go to "DNS" settings
3. Add the CNAME record for www subdomain
4. Add the A record for root domain
5. Wait for propagation

### Using Cloudflare as DNS Provider
1. Add your domain to Cloudflare
2. Update nameservers at your registrar
3. In Cloudflare dashboard, create:
   - CNAME record: `www` → `cname.vercel-dns.com`
   - A record: `@` → `76.76.19.132`

## Post-Deployment Checklist

- [x] Site is live on Vercel
- [ ] Test on mobile devices
- [ ] Check page load speed (Lighthouse)
- [ ] Verify all links work
- [ ] Check social media links
- [ ] Test contact form/email
- [ ] Add custom domain (optional)
- [ ] Set up monitoring/analytics

## Performance Optimization

### Check Lighthouse Score
1. Right-click on your site
2. Select "Inspect"
3. Go to "Lighthouse" tab
4. Click "Analyze page load"
5. Get your score!

**Target Scores:**
- Performance: 90+
- Accessibility: 95+
- Best Practices: 95+
- SEO: 100

### Improve Performance

If scores are below target:

1. **Reduce Image Size**
   - Compress images to WebP format
   - Lazy load images with `loading="lazy"`

2. **Optimize CSS/JS**
   - Minify CSS and JavaScript
   - Remove unused code

3. **Add Caching Headers**
   - Already configured in `vercel.json`
   - Static assets cached for 1 year
   - HTML cached for 1 hour

## Environment Variables (if needed)

### Add Secrets to Vercel
1. Go to project Settings
2. Navigate to "Environment Variables"
3. Add your variables:
   - Name: `VARIABLE_NAME`
   - Value: `your_value`
4. Choose which environments (Production/Preview)
5. Click "Add"
6. Redeploy project

## Monitoring & Analytics

### Enable Analytics
1. Vercel Dashboard
2. Project → Settings → Analytics
3. Click "Enable"
4. View real-time analytics

### Add Google Analytics (Optional)
Add to your `index.html` before `</head>`:
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

Replace `GA_MEASUREMENT_ID` with your Google Analytics ID.

## Troubleshooting

### Issue: Deployment Shows 404

**Solution:**
- Ensure `vercel.json` exists in root directory
- Check that `index.html` is in root directory
- Verify file paths are correct (use `/` not `\`)

### Issue: Styles Not Loading

**Solution:**
- Check `css/styles.css` path in HTML
- Ensure CSS file is in `css/` folder
- Use relative paths, not absolute

### Issue: JavaScript Not Working

**Solution:**
- Verify `js/script.js` path in HTML
- Check browser console for errors (F12)
- Ensure script tag is before `</body>`

### Issue: Images Not Showing

**Solution:**
- Use relative paths for images
- Place images in `assets/` folder
- Check file extensions match exactly

### Issue: Build Fails

**Solution:**
1. Check Vercel build logs
2. Look for error messages
3. Common issues:
   - Missing files referenced in HTML
   - Incorrect file paths
   - Special characters in filenames

## Automatic Deployments

Once connected to GitHub:

- **Every push to `main` branch** → Automatic deployment
- **Pull requests** → Preview deployment created
- **Rollback** → Easy revert to previous version

```bash
# Make changes locally
git add .
git commit -m "Update portfolio"
git push origin main

# Vercel automatically deploys within seconds!
```

## Updating Your Site

### Make Changes & Deploy

```bash
# Edit your files locally
# (e.g., update content in index.html)

# Commit and push
git add .
git commit -m "Update project descriptions"
git push origin main

# Vercel deploys automatically in ~1 minute
```

## SSL Certificate

✅ **Automatic!** Vercel provides free SSL certificates for all projects.
- Your site is secure by default (HTTPS)
- Certificate auto-renews
- No extra configuration needed

## DNS Propagation

After adding custom domain, DNS changes take 24-48 hours to propagate globally. You can:
- Check status at [whatsmydns.net](https://whatsmydns.net)
- Use Vercel's built-in domain checker
- Check multiple locations for propagation progress

## Support & Resources

- **Vercel Docs**: [vercel.com/docs](https://vercel.com/docs)
- **Vercel Support**: support@vercel.com
- **Community**: [github.com/vercel/vercel](https://github.com/vercel/vercel)

## Next Steps

1. ✅ Deploy your portfolio
2. 🎯 Share your live URL
3. 📊 Monitor with Lighthouse
4. 🔗 Add to your resume
5. 🚀 Keep updating content

---

**Your portfolio is production-ready! Deploy with confidence.** 🎉

For questions, refer to the main [README.md](../README.md)
