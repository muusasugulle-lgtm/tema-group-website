# 🚀 Deploy to Vercel & Connect Your Domain

## Step-by-Step Guide

---

## PART 1: Deploy to Vercel

### STEP 1: Sign Up / Sign In to Vercel

1. **Go to:** https://vercel.com
2. **Click:** "Sign Up" (or "Log In" if you have an account)
3. **Choose:** "Continue with GitHub" (easiest since your code is on GitHub)
4. **Authorize** Vercel to access your GitHub account

### STEP 2: Import Your GitHub Repository

1. **After signing in**, you'll see "Add New Project"
2. **Click:** "Import" or "Add New" → "Project"
3. **Find your repository:**
   - Search for: `tema-group-website`
   - Or look for: `muusasugulle-lgtm/tema-group-website`
4. **Click:** "Import" next to your repository

### STEP 3: Configure Project

1. **Project Settings:**
   - **Project Name:** `tema-group-website` (or keep default)
   - **Framework Preset:** Leave as "Other" (or "HTML" if available)
   - **Root Directory:** `./` (default - leave as is)
   - **Build Command:** Leave empty (no build needed for static site)
   - **Output Directory:** Leave empty (or `./`)

2. **Environment Variables:** (Skip - not needed for your site)

3. **Click:** "Deploy"

### STEP 4: Wait for Deployment

- Vercel will deploy your site (takes 1-2 minutes)
- You'll see a success message
- You'll get a URL like: `https://tema-group-website.vercel.app`

**✅ Your site is now live on Vercel!**

---

## PART 2: Connect Your GoDaddy Domain

### STEP 1: Add Domain in Vercel

1. **In your Vercel project dashboard:**
   - Go to "Settings" tab
   - Click "Domains" in the left sidebar

2. **Add Your Domain:**
   - Enter your domain: `yourdomain.com`
   - Click "Add"
   - Also add: `www.yourdomain.com` (for www version)

3. **Vercel will show you DNS records:**
   - You'll see something like:
     ```
     Type: A
     Name: @
     Value: 76.76.21.21
     
     Type: CNAME
     Name: www
     Value: cname.vercel-dns.com
     ```

### STEP 2: Update DNS in GoDaddy

1. **Login to GoDaddy:**
   - Go to: https://sso.godaddy.com
   - Sign in

2. **Access DNS Settings:**
   - Go to "My Products"
   - Click on your domain
   - Click "DNS" or "Manage DNS"

3. **Update DNS Records:**

   **A Record (for root domain):**
   - Find existing "A" record with Name: `@`
   - Edit it or create new:
     - **Type:** A
     - **Name:** @ (or leave blank)
     - **Value:** `76.76.21.21` (use the IP Vercel provided)
     - **TTL:** 600 (or default)
   - **Save**

   **CNAME Record (for www):**
   - Find existing "CNAME" record with Name: `www`
   - Edit it or create new:
     - **Type:** CNAME
     - **Name:** www
     - **Value:** `cname.vercel-dns.com` (use what Vercel provided)
     - **TTL:** 600 (or default)
   - **Save**

### STEP 3: Wait for DNS Propagation

1. **Wait 5-60 minutes** for DNS to update
2. **Vercel will automatically detect** when DNS is configured
3. **You'll see a green checkmark** in Vercel when domain is connected
4. **SSL Certificate** will be automatically issued (free!)

---

## PART 3: Verify Everything Works

1. **Visit your domain:**
   - `http://yourdomain.com`
   - `http://www.yourdomain.com`
   - Both should work!

2. **Check HTTPS:**
   - Vercel automatically provides SSL
   - `https://yourdomain.com` should work

3. **Test your website:**
   - ✅ Website loads
   - ✅ Images show
   - ✅ WhatsApp buttons work
   - ✅ All links work

---

## 🎯 Quick Checklist

- [ ] Signed up/Logged into Vercel
- [ ] Imported GitHub repository
- [ ] Deployed to Vercel (got .vercel.app URL)
- [ ] Added domain in Vercel settings
- [ ] Updated DNS records in GoDaddy
- [ ] Waited for DNS propagation
- [ ] Verified domain works with HTTPS

---

## 🔄 Future Updates

**When you update your website:**

1. **Make changes** to your local files
2. **Commit and push to GitHub:**
   ```bash
   git add .
   git commit -m "Updated website"
   git push
   ```
3. **Vercel automatically deploys** (within 1-2 minutes)
4. **Your live site updates automatically!** ✨

---

## 🆘 Troubleshooting

### Domain Not Connecting?
- ✅ Wait 24-48 hours for DNS propagation
- ✅ Verify DNS records match exactly what Vercel shows
- ✅ Check domain is added in Vercel settings
- ✅ Make sure A record points to Vercel's IP

### SSL Certificate Not Working?
- ✅ Wait 5-10 minutes after DNS connects
- ✅ Vercel automatically issues SSL (free)
- ✅ Make sure domain is verified in Vercel

### Website Not Updating?
- ✅ Check GitHub repository has latest code
- ✅ Vercel should auto-deploy on push
- ✅ Check Vercel deployment logs for errors

---

## 💡 Benefits of Vercel

- ✅ **Free hosting** (great for static sites)
- ✅ **Automatic HTTPS** (SSL certificate)
- ✅ **Auto-deploy** from GitHub
- ✅ **Fast CDN** (global content delivery)
- ✅ **Easy domain connection**
- ✅ **Free custom domain** support

---

**Your website will be live at your domain with automatic deployments!** 🎉

