# 🚀 Deploy TEMA Group Website to GoDaddy

## Prerequisites
- ✅ GoDaddy hosting account (sso.godaddy.com)
- ✅ Domain name purchased
- ✅ All website files ready

---

## Step 1: Access GoDaddy Hosting

1. **Login to GoDaddy**
   - Go to: https://sso.godaddy.com
   - Login with your GoDaddy account credentials

2. **Access cPanel or File Manager**
   - After logging in, go to "My Products"
   - Click on your hosting plan
   - Look for "cPanel" or "File Manager" option
   - Click to open it

---

## Step 2: Upload Your Website Files

### Option A: Using File Manager (Easiest)

1. **Navigate to public_html folder**
   - In File Manager, go to `public_html` folder (this is your website root)
   - If you have a subdomain, use the appropriate folder

2. **Delete default files** (if any)
   - Delete `index.html` or `index.php` if they exist
   - Keep the folder structure clean

3. **Upload your files**
   - Click "Upload" button
   - Select ALL files from your TEMA GROUP folder:
     - `index.html`
     - `images/` folder (with all 3 images inside)
   - Wait for upload to complete

4. **Verify file structure**
   Your `public_html` should look like:
   ```
   public_html/
   ├── index.html
   └── images/
       ├── lubplus-barrel.jpg
       ├── total-barrel.jpg
       └── motor-oil-products.jpg
   ```

### Option B: Using FTP (Advanced)

1. **Get FTP credentials**
   - In cPanel, go to "FTP Accounts"
   - Note down:
     - FTP Host: (usually ftp.yourdomain.com)
     - FTP Username
     - FTP Password
     - Port: 21

2. **Use FTP Client**
   - Download FileZilla (free): https://filezilla-project.org/
   - Connect using your FTP credentials
   - Navigate to `public_html` folder
   - Upload all files

---

## Step 3: Connect Your Domain

### If Domain is Already with GoDaddy:

1. **Domain Settings**
   - Go to "My Products" → Your Domain
   - Click "DNS" or "Manage DNS"

2. **Update DNS Records**
   - Find "A Record" pointing to your hosting IP
   - Should point to your hosting server IP (provided by GoDaddy)
   - If not set, add:
     - Type: A
     - Name: @ (or leave blank)
     - Value: Your hosting IP address
     - TTL: 600

3. **Add CNAME (if needed)**
   - Type: CNAME
   - Name: www
   - Value: yourdomain.com
   - TTL: 600

### If Domain is with Another Provider:

1. **Get Nameservers from GoDaddy**
   - In cPanel, find "Nameservers"
   - Copy the nameservers (usually ns1.godaddy.com, ns2.godaddy.com)

2. **Update Nameservers at Domain Provider**
   - Login to your domain registrar
   - Go to DNS/Nameserver settings
   - Replace with GoDaddy nameservers
   - Wait 24-48 hours for propagation

---

## Step 4: Test Your Website

1. **Wait 5-10 minutes** after uploading files

2. **Visit your domain**
   - Type: `http://yourdomain.com`
   - Or: `http://www.yourdomain.com`

3. **Check if everything loads**
   - ✅ Website displays correctly
   - ✅ Images show properly
   - ✅ WhatsApp buttons work
   - ✅ All links work

---

## Step 5: Enable HTTPS (SSL Certificate)

1. **In cPanel**
   - Look for "SSL/TLS" or "Let's Encrypt SSL"
   - Click "Install SSL Certificate"
   - Select your domain
   - Click "Install"
   - Wait 5-10 minutes

2. **Force HTTPS** (Optional)
   - Add this to your `.htaccess` file in `public_html`:
   ```apache
   RewriteEngine On
   RewriteCond %{HTTPS} off
   RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
   ```

---

## Troubleshooting

### Website Not Loading?
- ✅ Check file permissions (should be 644 for files, 755 for folders)
- ✅ Verify `index.html` is in `public_html` root
- ✅ Clear browser cache (Ctrl+F5)
- ✅ Check DNS propagation: https://www.whatsmydns.net/

### Images Not Showing?
- ✅ Verify `images/` folder is uploaded
- ✅ Check image file names match exactly (case-sensitive)
- ✅ Verify file paths in HTML are correct

### Domain Not Connecting?
- ✅ Wait 24-48 hours for DNS propagation
- ✅ Verify nameservers are correct
- ✅ Check A record points to correct IP

---

## Quick Checklist

- [ ] Logged into GoDaddy (sso.godaddy.com)
- [ ] Accessed cPanel/File Manager
- [ ] Uploaded `index.html` to `public_html`
- [ ] Uploaded `images/` folder with all 3 images
- [ ] Domain DNS configured correctly
- [ ] Website accessible at your domain
- [ ] SSL certificate installed (for HTTPS)

---

## Need Help?

If you encounter issues:
1. Check GoDaddy support documentation
2. Contact GoDaddy support (24/7 available)
3. Verify all file paths are correct

---

**Your website should now be live at: http://yourdomain.com** 🎉

