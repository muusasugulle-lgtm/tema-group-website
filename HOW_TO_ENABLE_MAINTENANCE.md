# 🔧 How to Enable Maintenance Mode

## Quick Steps to Show "Under Construction" Page

---

## OPTION 1: Rename Files (Easiest)

### To Enable Maintenance Mode:

1. **In Vercel Dashboard:**
   - Go to your project
   - Go to "Settings" → "Git"
   - Or upload files directly

2. **Rename files:**
   - Rename `index.html` to `index-backup.html`
   - Rename `maintenance.html` to `index.html`

3. **Push to GitHub:**
   ```bash
   git add .
   git commit -m "Enable maintenance mode"
   git push
   ```

4. **Vercel will auto-deploy** - visitors will see maintenance page!

### To Disable Maintenance Mode:

1. **Rename files back:**
   - Rename `index.html` to `maintenance.html`
   - Rename `index-backup.html` to `index.html`

2. **Push to GitHub:**
   ```bash
   git add .
   git commit -m "Disable maintenance mode"
   git push
   ```

---

## OPTION 2: Use Vercel Redirects (Better)

### Create `vercel.json` file:

```json
{
  "routes": [
    {
      "src": "/",
      "dest": "/maintenance.html"
    }
  ]
}
```

### To Enable:
- Add `vercel.json` file
- Push to GitHub
- Vercel will redirect visitors to maintenance page

### To Disable:
- Delete or rename `vercel.json`
- Push to GitHub
- Website returns to normal

---

## OPTION 3: Create Separate Branch

1. **Create maintenance branch:**
   ```bash
   git checkout -b maintenance
   git add maintenance.html
   git commit -m "Add maintenance page"
   git push origin maintenance
   ```

2. **In Vercel:**
   - Go to Settings → Git
   - Change production branch to `maintenance`
   - Visitors see maintenance page

3. **To switch back:**
   - Change production branch back to `main`
   - Website returns to normal

---

## ✅ Recommended: Option 1 (Rename Files)

**Easiest and fastest way!**

1. Rename `index.html` → `index-backup.html`
2. Rename `maintenance.html` → `index.html`
3. Push to GitHub
4. Done! Visitors see maintenance page

---

## 🎨 Customize Maintenance Page

Edit `maintenance.html` to:
- Change the message
- Update contact info
- Add your logo
- Change colors
- Add countdown timer

---

**Which method do you want to use? I recommend Option 1 - it's the simplest!**

