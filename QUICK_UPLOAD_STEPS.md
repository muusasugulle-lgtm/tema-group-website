# 🚀 Quick Upload Steps - GoDaddy

## You're Already Signed In! Now Follow These Steps:

---

## STEP 1: Find Your Hosting Control Panel

1. **After signing in to GoDaddy (sso.godaddy.com)**
   - Look for "My Products" or "Web Hosting" in the dashboard
   - Click on it

2. **Find Your Hosting Plan**
   - You'll see your hosting plan listed
   - Click "Manage" or the hosting plan name

3. **Access File Manager**
   - Look for "cPanel" button - Click it
   - OR look for "File Manager" - Click it
   - This opens your website's file system

---

## STEP 2: Navigate to Your Website Folder

1. **In File Manager, you'll see folders like:**
   - `public_html` ← **THIS IS YOUR WEBSITE FOLDER**
   - `www` (sometimes)
   - `htdocs` (sometimes)

2. **Click on `public_html`** (or `www` if that's what you see)
   - This is where your website files go
   - This folder is what visitors see when they visit your domain

3. **Delete Default Files (if any)**
   - If you see `index.html` or `index.php` already there
   - Delete them (we'll upload your new one)

---

## STEP 3: Upload Your Files

### Method A: Using File Manager Upload

1. **Click "Upload" button** (usually at the top)
   - A new window/tab opens

2. **Select Files to Upload:**
   - Click "Select Files" or drag and drop
   - Upload these files ONE BY ONE:
     - ✅ `index.html` (from your TEMA GROUP folder)
     - ✅ `.htaccess` (from your TEMA GROUP folder)

3. **Create Images Folder:**
   - In File Manager, click "New Folder" button
   - Name it: `images`
   - Click into the `images` folder
   - Upload all 3 images:
     - ✅ `lubplus-barrel.jpg`
     - ✅ `total-barrel.jpg`
     - ✅ `motor-oil-products.jpg`

### Method B: Using ZIP Upload (Easier!)

1. **On Your Computer:**
   - Create a ZIP file of your TEMA GROUP folder
   - Include: index.html, .htaccess, and images folder

2. **In GoDaddy File Manager:**
   - Go to `public_html` folder
   - Click "Upload"
   - Upload the ZIP file
   - After upload, right-click the ZIP file
   - Click "Extract" or "Unzip"
   - Delete the ZIP file after extraction

---

## STEP 4: Verify Your Files

**Your `public_html` folder should look like this:**

```
public_html/
├── index.html
├── .htaccess
└── images/
    ├── lubplus-barrel.jpg
    ├── total-barrel.jpg
    └── motor-oil-products.jpg
```

---

## STEP 5: Test Your Website

1. **Wait 2-3 minutes** after uploading

2. **Visit Your Domain:**
   - Type your domain in browser: `http://yourdomain.com`
   - Or: `http://www.yourdomain.com`

3. **Check Everything:**
   - ✅ Website loads
   - ✅ Images show
   - ✅ WhatsApp buttons work
   - ✅ All links work

---

## 🆘 TROUBLESHOOTING

### Can't Find cPanel/File Manager?
- Look for "Hosting" → "Manage"
- Or search for "Files" in the dashboard
- Contact GoDaddy support if still stuck

### Files Not Uploading?
- Check file size (should be small)
- Try uploading one file at a time
- Use ZIP method if single files fail

### Website Not Showing?
- Make sure files are in `public_html` (not a subfolder)
- Verify `index.html` is there
- Clear browser cache (Ctrl+F5)
- Wait 5-10 minutes for changes to propagate

### Images Not Showing?
- Verify `images/` folder is inside `public_html`
- Check image file names match exactly
- Make sure all 3 images are uploaded

---

## ✅ QUICK CHECKLIST

- [ ] Found and opened File Manager/cPanel
- [ ] Navigated to `public_html` folder
- [ ] Uploaded `index.html`
- [ ] Uploaded `.htaccess`
- [ ] Created `images/` folder
- [ ] Uploaded all 3 images to `images/` folder
- [ ] Visited your domain to test
- [ ] Everything works! 🎉

---

**Need more help? Let me know what step you're on!**

