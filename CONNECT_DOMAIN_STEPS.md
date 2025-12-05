# 🔗 Connect GoDaddy Domain to Vercel - Step by Step

## What You Need:
- ✅ Your GoDaddy domain name (e.g., temagroup.co, yourdomain.com)
- ✅ Access to GoDaddy account (sso.godaddy.com)
- ✅ Vercel project open (you're already there!)

---

## STEP 1: Add Domain in Vercel

### In Vercel (You're Already Here!):

1. **Click the "Add Domain" button** (white button, top right)

2. **Enter your domain:**
   - Type your domain name (e.g., `temagroup.co`)
   - **DO NOT** include `http://` or `www.` - just the domain
   - Click "Add"

3. **Vercel will show you DNS records:**
   - You'll see something like:
     ```
     Configure the following DNS records:
     
     Type: A
     Name: @
     Value: 76.76.21.21
     
     Type: CNAME
     Name: www
     Value: cname.vercel-dns.com
     ```
   - **COPY THESE VALUES** - you'll need them!

4. **Click "Continue"** or "Done"

---

## STEP 2: Update DNS in GoDaddy

### In GoDaddy:

1. **Login:**
   - Go to: https://sso.godaddy.com
   - Sign in to your account

2. **Find Your Domain:**
   - Click "My Products" (top menu)
   - Find your domain in the list
   - Click on it

3. **Open DNS Settings:**
   - Click "DNS" tab
   - Or click "Manage DNS" button
   - You'll see a list of DNS records

4. **Update A Record:**
   - Find the "A" record with Name: `@` (or blank)
   - Click the **pencil/edit icon** next to it
   - Update the "Points to" or "Value" field:
     - **Delete the old IP address**
     - **Enter the IP from Vercel** (e.g., `76.76.21.21`)
   - Click "Save"

5. **Update CNAME Record (for www):**
   - Find the "CNAME" record with Name: `www`
   - Click the **pencil/edit icon** next to it
   - Update the "Points to" or "Value" field:
     - **Delete the old value**
     - **Enter the CNAME from Vercel** (e.g., `cname.vercel-dns.com`)
   - Click "Save"

6. **If records don't exist, create them:**
   - Click "Add" button
   - Select Type: A (for @) or CNAME (for www)
   - Enter Name and Value from Vercel
   - Click "Save"

---

## STEP 3: Wait for DNS Propagation

1. **Go back to Vercel**
   - Refresh the Domains page
   - You'll see your domain listed
   - It will show "Pending" or "Invalid Configuration" at first

2. **Wait 5-60 minutes:**
   - DNS changes take time to propagate
   - Vercel checks automatically every few minutes

3. **When it's ready:**
   - Status changes to "Valid Configuration" ✅
   - Green checkmark appears
   - SSL certificate is automatically issued (free HTTPS!)

---

## STEP 4: Test Your Domain

1. **Visit your domain:**
   - `http://yourdomain.com`
   - `http://www.yourdomain.com`
   - Both should work!

2. **Check HTTPS:**
   - `https://yourdomain.com` should work automatically
   - SSL is free with Vercel!

---

## 🆘 Troubleshooting

### Domain shows "Invalid Configuration"?
- ✅ Wait longer (can take up to 24 hours)
- ✅ Double-check DNS values match exactly
- ✅ Make sure you saved changes in GoDaddy
- ✅ Verify A record points to Vercel's IP
- ✅ Verify CNAME points to Vercel's domain

### Can't find DNS settings in GoDaddy?
- ✅ Look for "DNS" tab in domain management
- ✅ Or "Manage DNS" button
- ✅ Or "DNS Management" link

### DNS values not working?
- ✅ Make sure no extra spaces
- ✅ Copy exactly from Vercel
- ✅ A record should be IP address (numbers only)
- ✅ CNAME should be domain name (text)

---

## ✅ Quick Checklist

- [ ] Added domain in Vercel
- [ ] Copied DNS records from Vercel
- [ ] Updated A record in GoDaddy
- [ ] Updated CNAME record in GoDaddy
- [ ] Waited for DNS propagation
- [ ] Domain shows "Valid Configuration" in Vercel
- [ ] Website loads at your domain
- [ ] HTTPS works automatically

---

**Ready? Start with Step 1 - Click "Add Domain" in Vercel!**

