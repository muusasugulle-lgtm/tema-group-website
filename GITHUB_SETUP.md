# 🔗 Connect Your Project to GitHub

## Step-by-Step Guide

---

## STEP 1: Create GitHub Repository

1. **Go to GitHub**
   - Visit: https://github.com
   - Sign in (or create account if you don't have one)

2. **Create New Repository**
   - Click the "+" icon in top right
   - Click "New repository"

3. **Repository Settings**
   - **Name:** `tema-group-website` (or any name you like)
   - **Description:** "TEMA Group SARL - Mining & Logistics Supply Website"
   - **Visibility:** Choose:
     - ✅ **Public** (free, anyone can see)
     - 🔒 **Private** (only you can see)
   - **DO NOT** check "Initialize with README" (we already have files)
   - Click **"Create repository"**

4. **Copy the Repository URL**
   - After creating, GitHub shows you commands
   - Copy the URL that looks like:
     - `https://github.com/YOUR_USERNAME/tema-group-website.git`
   - **SAVE THIS URL** - you'll need it!

---

## STEP 2: Prepare Your Local Files

**I'll help you commit all your files first, then connect to GitHub.**

---

## STEP 3: Connect to GitHub (Commands)

After creating the repository, run these commands in your project folder:

```bash
# Add all files
git add .

# Commit changes
git commit -m "Initial commit - TEMA Group website"

# Connect to GitHub (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/tema-group-website.git

# Push to GitHub
git branch -M main
git push -u origin main
```

---

## STEP 4: Verify Connection

1. **Go back to GitHub**
   - Visit your repository page
   - You should see all your files there!

2. **Your files should include:**
   - ✅ index.html
   - ✅ .htaccess
   - ✅ images/ folder
   - ✅ All documentation files

---

## 🎯 Quick Commands Reference

**After you create the GitHub repository, I'll run these for you:**

1. `git add .` - Add all files
2. `git commit -m "message"` - Save changes
3. `git remote add origin YOUR_REPO_URL` - Connect to GitHub
4. `git push -u origin main` - Upload to GitHub

---

## 📝 What You Need

- ✅ GitHub account (free)
- ✅ Repository created on GitHub
- ✅ Repository URL copied

---

## 🆘 Troubleshooting

### "Repository not found" error?
- Check your GitHub username is correct
- Verify repository name matches
- Make sure repository exists on GitHub

### "Authentication failed"?
- GitHub now requires Personal Access Token instead of password
- Go to: GitHub → Settings → Developer settings → Personal access tokens
- Create new token with "repo" permissions
- Use token as password when pushing

### Need to update files later?
```bash
git add .
git commit -m "Updated website"
git push
```

---

**Ready? Create your GitHub repository first, then tell me your repository URL and I'll help you connect!**

