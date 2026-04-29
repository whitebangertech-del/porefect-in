# 🆘 TROUBLESHOOTING GUIDE
## Common Problems & Solutions for Vercel Deployment

---

## 📋 TABLE OF CONTENTS

1. [Command Prompt Issues](#command-prompt-issues)
2. [GitHub Upload Issues](#github-upload-issues)
3. [Vercel Deployment Issues](#vercel-deployment-issues)
4. [Website Not Working](#website-not-working)
5. [API & Environment Variable Issues](#api-issues)
6. [Build Errors](#build-errors)
7. [Network Issues](#network-issues)
8. [Quick Fix Checklist](#quick-fix-checklist)

---

# COMMAND PROMPT ISSUES
<a id="command-prompt-issues"></a>

## ❌ Problem 1: "git is not recognized"

**What you see:**
```
'git' is not recognized as an internal or external command
```

**Why it happens:** Git is not installed or not in PATH

**How to fix:**

1. **Install Git:**
   - Go to: https://git-scm.com/download/win
   - Download and run the installer
   - Accept all default options
   - Restart your computer

2. **Verify installation:**
   - Open new Command Prompt
   - Type: `git --version`
   - You should see a version number

---

## ❌ Problem 2: "cd command doesn't work"

**What you see:**
```
cd: command not found
The system cannot find the path specified
```

**Why it happens:** Wrong path or folder doesn't exist

**How to fix:**

1. **Check if folder exists:**
   - Press `Win + E` to open File Explorer
   - Navigate to: `C:\Users\priii\Downloads\porefect-skincare`
   - If folder doesn't exist, extract it from zip file first

2. **Get correct path:**
   - Open File Explorer
   - Right-click the porefect-skincare folder
   - Select "Copy as path"
   - Paste it in Command Prompt after `cd `

3. **Try this command:**
   ```
   cd C:\Users\priii\Downloads\porefect-skincare
   ```
   (Copy this exactly, don't type it)

---

## ❌ Problem 3: "Permission denied"

**What you see:**
```
Permission denied
You do not have permission to perform this operation
```

**Why it happens:** Windows security or folder permissions

**How to fix:**

1. **Run Command Prompt as Admin:**
   - Press `Win + X`
   - Select "Command Prompt (Admin)"
   - Click "Yes" on the popup

2. **Try commands again:**
   ```
   cd C:\Users\priii\Downloads\porefect-skincare
   git init
   ```

---

## ❌ Problem 4: "CRLF will be replaced"

**What you see:**
```
CRLF will be replaced by LF
```

**Why it happens:** Line ending format difference

**How to fix:** This is NOT an error! It's just a warning.
- Continue with the next commands
- It will resolve automatically

---

# GITHUB UPLOAD ISSUES
<a id="github-upload-issues"></a>

## ❌ Problem 1: "fatal: not a git repository"

**What you see:**
```
fatal: not a git repository
```

**Why it happens:** You didn't run `git init` first

**How to fix:**

1. Make sure you're in the right folder:
   ```
   cd C:\Users\priii\Downloads\porefect-skincare
   ```

2. Run git init:
   ```
   git init
   ```

3. Then try other commands again

---

## ❌ Problem 2: Git asks for username/password

**What you see:**
```
Username for 'https://github.com':
Password for 'https://...':
```

**Why it happens:** Git needs to verify it's you

**How to fix:**

1. **Enter your GitHub username** (not email!)
   ```
   john-doe
   ```
   Press Enter

2. **For password, use Personal Access Token (NOT your password):**
   
   a. Go to GitHub Settings:
      - https://github.com/settings/tokens
      - Click "Generate new token"
      - Name it: "Vercel Deploy"
      - Check: `repo` and `read:user`
      - Click "Generate token"
      - Copy the token (save it safely!)

   b. In Command Prompt, paste the token:
      ```
      ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
      ```
      Press Enter

3. You should see:
   ```
   Counting objects: 100%
   ...
   To https://github.com/your-username/porefect-skincare.git
   ✓ Branch 'main' set up to track remote branch 'main'
   ```

---

## ❌ Problem 3: "fatal: remote origin already exists"

**What you see:**
```
fatal: remote origin already exists
```

**Why it happens:** You ran `git remote add origin` twice

**How to fix:**

1. Remove the old connection:
   ```
   git remote remove origin
   ```

2. Add it again:
   ```
   git remote add origin https://github.com/YOUR-USERNAME/porefect-skincare.git
   ```
   (Replace YOUR-USERNAME with your actual GitHub username)

3. Try push again:
   ```
   git push -u origin main
   ```

---

## ❌ Problem 4: Code doesn't appear on GitHub

**What you see:**
- You ran `git push`
- No errors appeared
- But code doesn't show on GitHub website

**How to fix:**

1. **Refresh GitHub webpage:**
   - Press `Ctrl + F5` (hard refresh)
   - Or clear browser cache

2. **Check branch:**
   - On GitHub, look for branch selector (top-left)
   - Make sure it shows "main" branch
   - If it says "master", switch to "main"

3. **Verify push succeeded:**
   ```
   git log
   ```
   You should see your commits listed

4. **If still not showing:**
   - Try push again:
     ```
     git push origin main
     ```

---

# VERCEL DEPLOYMENT ISSUES
<a id="vercel-deployment-issues"></a>

## ❌ Problem 1: Vercel shows "Build Failed"

**What you see:**
```
❌ Build failed
Error building project
```

**How to fix:**

1. **Check Build Logs:**
   - Click on the failed deployment
   - Click "Build Logs" button
   - Look for RED error messages

2. **Common build errors:**

   **Error: "Cannot find module"**
   - Missing dependency
   - Fix: Run `npm install` locally, then git push again

   **Error: "TypeScript error"**
   - Code has a type error
   - Contact your developer with the error message

   **Error: "out of memory"**
   - Your build is too large
   - Contact Vercel support

3. **After fixing:**
   - Fix the error in your code
   - `git add .`
   - `git commit -m "Fix build error"`
   - `git push`
   - Vercel will automatically re-build ✅

---

## ❌ Problem 2: Deployment takes too long

**What you see:**
- Deployment has been running for 10+ minutes
- Still building...

**How to fix:**

1. **It might still be building:**
   - Vercel sometimes takes 5-10 minutes
   - Wait a bit longer (up to 15 minutes)

2. **Check deployment status:**
   - Click on the deployment
   - Look for "Building..." message
   - If it says "Error", something went wrong

3. **Force redeploy:**
   - Click "..." menu on the deployment
   - Select "Redeploy"
   - Wait for new deployment

---

## ❌ Problem 3: "Deployment cancelled"

**What you see:**
```
Deployment cancelled
```

**Why it happens:** Usually due to timeout or memory limit

**How to fix:**

1. **Check what caused it:**
   - Click on deployment
   - Look at build logs

2. **Try redeploying:**
   - Click "..." menu
   - Select "Redeploy"

3. **If it keeps cancelling:**
   - Contact Vercel support
   - Or contact your developer

---

## ❌ Problem 4: Environment variables not working

**What you see:**
- Website works
- But API calls fail
- Console shows: "Cannot read properties of undefined"

**How to fix:**

1. **Check if variables are added:**
   - Vercel Dashboard
   - Click your project
   - Click "Settings"
   - Click "Environment Variables"
   - You should see:
     - WC_URL ✓
     - WC_KEY ✓
     - WC_SECRET ✓

2. **If variables are missing:**
   - Add them (see Step 6 of main guide)
   - Click "Redeploy" on Deployments tab
   - Wait for new deployment

3. **If variables exist but still failing:**
   - Check values are correct
   - WC_KEY and WC_SECRET might be wrong
   - Ask your WooCommerce admin for correct values

---

# WEBSITE NOT WORKING
<a id="website-not-working"></a>

## ❌ Problem 1: Website shows blank page

**What you see:**
- Website loads
- But page is completely blank
- No content visible

**How to fix:**

1. **Check browser console:**
   - Press `F12` key
   - Click "Console" tab
   - Look for red error messages

2. **Common console errors:**

   **Error: "Failed to fetch"**
   - API connection failed
   - Check environment variables
   - Check if WooCommerce is running

   **Error: "Cannot read property"**
   - Code error
   - Share screenshot with developer

3. **Try these fixes:**
   - Refresh page: `Ctrl + F5`
   - Clear browser cache: `Ctrl + Shift + Delete`
   - Try in different browser

---

## ❌ Problem 2: "Cannot GET /" error

**What you see:**
```
Cannot GET /
```

**Why it happens:** Vercel routing issue

**How to fix:**

1. **Check vercel.json file:**
   - Your vercel.json should have rewrite rules
   - It's already configured correctly ✅

2. **If it's still broken:**
   - Go to Vercel Settings
   - Click "Deployments"
   - Find the broken deployment
   - Click "..." → "Redeploy"

---

## ❌ Problem 3: Website works, but pages are blank

**What you see:**
- Homepage loads
- But when you click "Shop" or other pages, they're blank

**How to fix:**

1. **Check browser console for errors:**
   - Press `F12`
   - Click "Console"
   - Look for red messages

2. **Common causes:**
   - JavaScript error
   - API not responding
   - React Router issue

3. **Try:**
   - Refresh page
   - Check network tab in F12 (look for failed requests)
   - Share screenshot of console error with developer

---

## ❌ Problem 4: CSS styling is missing

**What you see:**
- Website loads
- But it looks ugly/plain
- Colors and layout are wrong

**How to fix:**

1. **Check browser console:**
   - Press `F12`
   - No errors needed for this issue

2. **Try these:**
   - Hard refresh: `Ctrl + Shift + R`
   - Clear cache: `Ctrl + Shift + Delete`
   - Close and reopen browser

3. **If still broken:**
   - Tailwind CSS build issue
   - Contact developer
   - Go to Vercel → Redeploy

---

# API & ENVIRONMENT VARIABLE ISSUES
<a id="api-issues"></a>

## ❌ Problem 1: Products not loading

**What you see:**
- Shop page loads
- But no products show
- Just blank space or loading spinner

**How to fix:**

1. **Check if API variables are set:**
   - Vercel → Settings → Environment Variables
   - Must have:
     - WC_URL = https://porefect.in ✓
     - WC_KEY = xxxxx ✓
     - WC_SECRET = xxxxx ✓

2. **If variables are missing:**
   - Add them
   - Go to Deployments
   - Redeploy latest
   - Wait 2-3 minutes

3. **Verify values are correct:**
   - WC_URL should be your actual store URL
   - WC_KEY and WC_SECRET should match WooCommerce
   - If wrong, ask your admin for correct values

4. **Test API directly:**
   - Open browser console (F12)
   - Go to Network tab
   - Reload page
   - Look for `/api/products` request
   - Click it, check Response tab
   - Should show product data

---

## ❌ Problem 2: "Unauthorized" or "401" error

**What you see:**
```
{error: "Unauthorized"}
or
Error 401
```

**Why it happens:** WC_KEY or WC_SECRET is wrong

**How to fix:**

1. **Get correct credentials from WooCommerce:**
   - Log into your store admin
   - Go to Settings → Advanced → REST API
   - Check your API keys
   - Make sure they're "Active"

2. **Update Vercel variables:**
   - Vercel Dashboard
   - Settings → Environment Variables
   - Edit WC_KEY and WC_SECRET
   - Paste correct values
   - Save

3. **Redeploy:**
   - Go to Deployments
   - Click "..." on latest
   - "Redeploy"
   - Wait 2-3 minutes

---

## ❌ Problem 3: "Connection refused" error

**What you see:**
```
Connection refused
ECONNREFUSED
```

**Why it happens:** Can't reach WooCommerce server

**How to fix:**

1. **Check if WooCommerce is running:**
   - Visit your WC_URL directly in browser
   - Example: https://porefect.in
   - If it doesn't load, WooCommerce might be down

2. **Check WC_URL is correct:**
   - Vercel → Settings → Environment Variables
   - WC_URL should be: `https://porefect.in` (no trailing slash!)

3. **If WooCommerce is running:**
   - Redeploy: Vercel → Deployments → Redeploy
   - Wait 2-3 minutes
   - Try again

---

# BUILD ERRORS
<a id="build-errors"></a>

## ❌ Problem 1: "npm run build failed"

**What you see:**
- Red error in Vercel build log
- Something about "npm run build"

**How to fix:**

1. **Test build locally first:**
   - Open Command Prompt
   - `cd C:\Users\priii\Downloads\porefect-skincare`
   - `npm run build`
   - If it fails, you'll see the error

2. **If build works locally:**
   - But fails on Vercel, it might be:
   - Environment variables issue
   - Node version mismatch

3. **Fix on Vercel:**
   - Go to Settings → General
   - Check "Node.js Version" is 20 or higher
   - If not, update it
   - Redeploy

---

## ❌ Problem 2: "Out of memory"

**What you see:**
```
JavaScript heap out of memory
```

**Why it happens:** Project is too large

**How to fix:**

1. **Contact Vercel support:**
   - This is a Vercel-side issue
   - You can't fix it yourself

2. **Or contact your developer:**
   - They might optimize the build

---

# NETWORK ISSUES
<a id="network-issues"></a>

## ❌ Problem 1: "ERR_INTERNET_DISCONNECTED"

**What you see:**
- Can't access any website
- Error about no internet

**How to fix:**

1. **Check internet connection:**
   - Look at WiFi icon
   - Restart router if needed
   - Or use mobile hotspot

2. **Try again:**
   - Once internet is back, refresh the page

---

## ❌ Problem 2: "Connection timeout"

**What you see:**
- Page loads very slowly
- Eventually shows timeout error

**How to fix:**

1. **Check your internet speed:**
   - Try speedtest.net
   - Should be at least 5 Mbps

2. **Try different network:**
   - Try mobile hotspot
   - Try different WiFi network
   - Try wired connection

3. **Try different time:**
   - Your network might be congested
   - Try again later

---

# QUICK FIX CHECKLIST
<a id="quick-fix-checklist"></a>

## 🎯 WHEN SOMETHING BREAKS

### STEP 1: Check Internet
```
☐ Internet working?
☐ Can visit Google.com?
☐ No firewall blocking?
```

### STEP 2: Check Vercel Dashboard
```
☐ Log in to Vercel
☐ Click your project
☐ Check deployment status (green or red?)
☐ If red: Check Build Logs for error message
```

### STEP 3: Check Browser Console
```
☐ Press F12
☐ Click Console tab
☐ Any red errors?
☐ Screenshot the error
```

### STEP 4: Check Environment Variables
```
☐ Vercel Settings → Environment Variables
☐ WC_URL present? ✓
☐ WC_KEY present? ✓
☐ WC_SECRET present? ✓
☐ All set to all environments? ✓
```

### STEP 5: Try Simple Fixes
```
☐ Hard refresh: Ctrl + Shift + R
☐ Clear cache: Ctrl + Shift + Delete
☐ Restart browser
☐ Try different browser
```

### STEP 6: Try Redeploy
```
☐ Vercel Dashboard
☐ Deployments tab
☐ Find latest deployment
☐ Click "..." menu
☐ Click "Redeploy"
☐ Wait 2-3 minutes
```

### STEP 7: Contact Developer
```
☐ Take screenshot of error
☐ Note the error message
☐ Tell them what step you're on
☐ Send them the screenshot
```

---

## 📊 ERROR RESPONSE CODES

If you see API error codes:

| Code | Meaning | What to Do |
|------|---------|-----------|
| **200** | ✅ Success | Working fine! |
| **401** | Unauthorized | Check API keys (WC_KEY, WC_SECRET) |
| **403** | Forbidden | Check API permissions in WooCommerce |
| **404** | Not found | Check WC_URL is correct |
| **500** | Server error | Check WooCommerce is running |
| **503** | Service unavailable | WooCommerce might be down, wait and retry |

---

## 📝 WHAT TO INCLUDE WHEN ASKING FOR HELP

1. **Screenshot of the error**
   - Press Print Screen
   - Paste in Paint or Word

2. **Error message (exact text)**
   - What does it say?

3. **Current step**
   - Which step of the guide are you on?

4. **What you were doing**
   - What button did you click?
   - What page were you on?

5. **Deployment status**
   - Is Vercel deployment red or green?
   - What does the build log say?

---

## 🚀 WHEN YOU'RE STUCK

**Don't panic!** These things happen.

1. **Take a break** (5-10 minutes)
2. **Read the error message carefully** (what does it say?)
3. **Check this troubleshooting guide** (most issues are here)
4. **Try a simple fix** (refresh, redeploy, clear cache)
5. **Contact developer with screenshot** (provide context)

**Remember:** Your code is safe on GitHub. Even if something breaks on Vercel, it's not permanent!

---

**You've got this! 💪 Most issues are easy to fix!**
