# StudySync - GitHub Pages Deployment Guide

## Prerequisites
- Git installed on your computer
- GitHub account
- Your StudySync website files ready

## Step-by-Step Deployment

### Step 1: Initialize Git Repository

Open Command Prompt in your project folder and run:

```bash
cd "d:\angga\projek web\studysync"
git init
```

### Step 2: Add All Files

```bash
git add .
```

### Step 3: Create Initial Commit

```bash
git commit -m "Initial commit: StudySync SaaS website"
```

### Step 4: Create GitHub Repository

1. Go to https://github.com
2. Click the "+" icon in the top right
3. Select "New repository"
4. Name it: `studysync`
5. Description: "AI-Powered Study Group Platform - Technopreneur Project"
6. Keep it **Public**
7. **DO NOT** initialize with README (we already have one)
8. Click "Create repository"

### Step 5: Connect Local Repository to GitHub

Replace `YOUR-USERNAME` with your actual GitHub username:

```bash
git remote add origin https://github.com/YOUR-USERNAME/studysync.git
git branch -M main
git push -u origin main
```

### Step 6: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click "Settings" tab
3. Scroll down to "Pages" in the left sidebar
4. Under "Source", select:
   - Branch: `main`
   - Folder: `/ (root)`
5. Click "Save"
6. Wait 1-2 minutes for deployment

### Step 7: Access Your Live Website

Your website will be available at:
```
https://YOUR-USERNAME.github.io/studysync/
```

## Verification Checklist

After deployment, verify:
- [ ] Landing page loads correctly
- [ ] Navigation links work (Home, Features, Support)
- [ ] All images and styles load
- [ ] FAQ accordion works
- [ ] Contact form displays
- [ ] Responsive design works on mobile
- [ ] No console errors

## Updating Your Website

When you make changes:

```bash
git add .
git commit -m "Description of changes"
git push
```

GitHub Pages will automatically redeploy within 1-2 minutes.

## Troubleshooting

### Issue: 404 Page Not Found
**Solution**: Make sure you're accessing the correct URL and GitHub Pages is enabled.

### Issue: Styles Not Loading
**Solution**: Check that `styles.css` is in the same directory as `index.html`.

### Issue: Changes Not Showing
**Solution**: 
1. Clear browser cache (Ctrl + F5)
2. Wait 2-3 minutes for GitHub Pages to rebuild
3. Check commit was pushed: `git log`

### Issue: Repository Not Found
**Solution**: Verify remote URL: `git remote -v`

## Custom Domain (Optional)

If you want a custom domain:
1. Buy a domain from a registrar
2. In GitHub repository Settings → Pages
3. Enter your custom domain
4. Configure DNS records with your registrar

## Submission Checklist

For your exam submission, make sure to include:
- [ ] GitHub repository URL
- [ ] Live website URL (GitHub Pages)
- [ ] Presentation PDF
- [ ] Screenshots of all pages
- [ ] This README documentation

## Example URLs

Replace with your actual information:
- **Repository**: `https://github.com/YOUR-USERNAME/studysync`
- **Live Site**: `https://YOUR-USERNAME.github.io/studysync/`
- **Presentation**: Upload PDF to e-learning

## Support

If you encounter issues:
1. Check GitHub Pages status: https://www.githubstatus.com/
2. Review GitHub Pages documentation
3. Verify all files are committed and pushed
4. Check browser console for errors

---

**Good luck with your presentation!** 🚀
