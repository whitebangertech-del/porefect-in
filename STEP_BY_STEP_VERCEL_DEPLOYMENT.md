# 🚀 COMPLETE STEP-BY-STEP VERCEL DEPLOYMENT GUIDE
## For Beginners - No Coding Knowledge Required

---

## 📋 TABLE OF CONTENTS
1. [Prerequisites & Setup](#prerequisites)
2. [Step 1: Prepare Your Code](#step-1-prepare-your-code)
3. [Step 2: Create GitHub Account](#step-2-create-github-account)
4. [Step 3: Upload Code to GitHub](#step-3-upload-code-to-github)
5. [Step 4: Create Vercel Account](#step-4-create-vercel-account)
6. [Step 5: Deploy on Vercel](#step-5-deploy-on-vercel)
7. [Step 6: Set Environment Variables](#step-6-set-environment-variables)
8. [Step 7: Test Your Website](#step-7-test-your-website)
9. [Troubleshooting](#troubleshooting)

---

# ✅ PREREQUISITES
<a id="prerequisites"></a>

Before you start, make sure you have:

### 1. **Download & Install Git** (Required for uploading code)
- Visit: https://git-scm.com/download/win
- Click the **Download** button
- Run the installer (accept all default settings)
- Restart your computer after installation

### 2. **Have Git Configured on Your Computer**
- Open **Command Prompt** (press `Win + R`, type `cmd`, press Enter)
- Copy & paste these commands (one at a time, press Enter after each):
  ```
  git config --global user.name "Your Name"
  git config --global user.email "your.email@gmail.com"
  ```
  (Use your actual name and email)

### 3. **Have Your Code Files Ready**
- Your code is already in: `C:\Users\priii\Downloads\porefect-skincare`
- We've already fixed all the issues ✅

### 4. **Internet Connection**
- Fast, stable connection recommended

---

# STEP 1: Prepare Your Code
<a id="step-1-prepare-your-code"></a>

## ✨ What you need to do:

Your code has already been cleaned and fixed. Now we need to make sure everything is in the right place.

### 1.1 Open Your Project Folder

1. Press `Win + E` to open **File Explorer**
2. Navigate to: `C:\Users\priii\Downloads\porefect-skincare`
3. You should see these folders and files:
   ```
   📁 api/
   📁 node_modules/
   📁 public/
   📁 src/
   📄 .env
   📄 .env.example
   📄 .gitignore
   📄 .vercelignore
   📄 package.json
   📄 README.md
   📄 tsconfig.json
   📄 vite.config.ts
   📄 vercel.json
   (and other files)
   ```

### 1.2 Check if `.env` file is cleared

1. Right-click on the `.env` file
2. Select "Open with" → "Notepad"
3. You should see something like:
   ```
   # Local development environment variables only
   # DO NOT commit this file - it's in .gitignore for security
   # Set these values in your Vercel project dashboard for production
   ```
4. **Do NOT add any credentials here** ⚠️
5. Close the file

✅ **Your code is ready!**

---

# STEP 2: Create GitHub Account
<a id="step-2-create-github-account"></a>

## What is GitHub?
GitHub is a website where you upload and store your code. Vercel reads your code from GitHub to deploy it.

## Instructions:

### 2.1 Go to GitHub Website
1. Open your browser and go to: https://github.com
2. Click the **"Sign up"** button (top-right corner)

### 2.2 Create Your Account

1. **Email Address**: Enter your email (example: your.email@gmail.com)
2. **Password**: Create a strong password (write it down safely!)
3. **Username**: Choose a name (example: porefect-skincare)
4. Click **"Create account"**

### 2.3 Verify Your Email
1. Check your email inbox
2. Find the email from GitHub
3. Click the **"Verify email address"** link
4. You're now signed up! ✅

---

# STEP 3: Upload Code to GitHub
<a id="step-3-upload-code-to-github"></a>

## What we're doing:
Taking your code from your computer and uploading it to GitHub so Vercel can access it.

## Step-by-step:

### 3.1 Create a New Repository on GitHub

1. Log in to GitHub at https://github.com
2. Look at the top-right corner, click the **"+"** icon
3. Select **"New repository"**

### 3.2 Fill in Repository Details

Fill in the form as follows:

| Field | What to Enter |
|-------|---------------|
| **Repository name** | `porefect-skincare` |
| **Description** | `Clinical skincare e-commerce platform` (optional) |
| **Public or Private?** | Select **Public** |
| **Initialize with README?** | Leave **unchecked** |
| **Add .gitignore?** | Leave **unchecked** |
| **.gitignore template** | Leave **unchecked** |
| **License** | Leave **None** |

3. Click the **"Create repository"** button

### 3.3 Upload Your Code Using Command Prompt

1. Press `Win + R`, type `cmd`, press Enter (opens Command Prompt)
2. Navigate to your project folder by typing:
   ```
   cd C:\Users\priii\Downloads\porefect-skincare
   ```
   Press Enter

3. Now copy & paste these commands **one by one**, pressing Enter after each:

   **Command 1 - Initialize Git:**
   ```
   git init
   ```

   **Command 2 - Add all files:**
   ```
   git add .
   ```

   **Command 3 - Create a commit (save point):**
   ```
   git commit -m "Initial commit: Porefect skincare app"
   ```

   **Command 4 - Rename branch to main:**
   ```
   git branch -M main
   ```

   **Command 5 - Connect to GitHub (⚠️ Replace the URL):**
   ```
   git remote add origin https://github.com/YOUR-USERNAME/porefect-skincare.git
   ```
   **⚠️ IMPORTANT:** Replace `YOUR-USERNAME` with the username you created on GitHub!
   
   Example:
   ```
   git remote add origin https://github.com/john-doe/porefect-skincare.git
   ```

   **Command 6 - Upload to GitHub:**
   ```
   git push -u origin main
   ```

4. A login window might pop up - use your GitHub username and password (or personal access token)

### 3.4 Verify Upload

1. Go to GitHub.com
2. Log in if needed
3. You should see your `porefect-skincare` repository
4. Click on it to see your uploaded code ✅

---

# STEP 4: Create Vercel Account
<a id="step-4-create-vercel-account"></a>

## What is Vercel?
Vercel is a service that takes your code from GitHub and makes it into a live website that anyone can visit on the internet.

## Instructions:

### 4.1 Sign Up on Vercel

1. Open your browser and go to: https://vercel.com
2. Click **"Sign Up"** button
3. Select **"Continue with GitHub"**
4. Click **"Authorize Vercel"** to connect your GitHub account
5. You're now registered! ✅

---

# STEP 5: Deploy on Vercel
<a id="step-5-deploy-on-vercel"></a>

## What we're doing:
Telling Vercel to take your code from GitHub and deploy it as a live website.

## Step-by-step:

### 5.1 Create New Project

1. Log in to Vercel at https://vercel.com/dashboard
2. Click the **"Add New..."** button (top-right area)
3. Select **"Project"**

### 5.2 Import Your GitHub Repository

1. You should see a list of your GitHub repositories
2. Find **`porefect-skincare`** in the list
3. Click **"Import"** button next to it

### 5.3 Configure Project Settings

You'll see a form with these settings:

| Setting | What to Select/Enter |
|---------|---------------------|
| **Project Name** | `porefect-skincare` (default is fine) |
| **Framework Preset** | Select **"Vite"** |
| **Root Directory** | Leave blank (default) |

### 5.4 Build Settings

Look for these fields and make sure they are set correctly:

| Field | Value |
|-------|-------|
| **Build Command** | `npm run build` |
| **Output Directory** | `dist` |
| **Install Command** | `npm install` |

✅ Make sure these are exactly as shown above!

### 5.5 Environment Variables (Important!)

1. Scroll down to **"Environment Variables"** section
2. Click **"Add Environment Variable"**

You need to add **3 variables**. For each one, follow this process:

#### Variable 1: WC_URL

1. In the **Name** field, type: `WC_URL`
2. In the **Value** field, type: `https://porefect.in`
3. Make sure all checkboxes are checked (Production, Preview, Development)
4. Click **"Add"**

#### Variable 2: WC_KEY

1. Click **"Add Environment Variable"** again
2. In the **Name** field, type: `WC_KEY`
3. In the **Value** field, type: (Ask your store admin for this value)
4. Make sure all checkboxes are checked
5. Click **"Add"**

#### Variable 3: WC_SECRET

1. Click **"Add Environment Variable"** again
2. In the **Name** field, type: `WC_SECRET`
3. In the **Value** field, type: (Ask your store admin for this value)
4. Make sure all checkboxes are checked
5. Click **"Add"**

⚠️ **NOTE:** If you don't have WC_KEY and WC_SECRET:
- Contact your WooCommerce store administrator
- Or skip for now and add them later (see Step 6)

### 5.6 Deploy!

1. Scroll to the bottom
2. Click the **"Deploy"** button
3. Wait 2-5 minutes while Vercel builds your website...

You should see a page that says:
```
🎉 Congratulations!
Your site is now live at: https://porefect-skincare.vercel.app
```

✅ **Your website is live!**

---

# STEP 6: Set Environment Variables
<a id="step-6-set-environment-variables"></a>

## What are Environment Variables?
They are secret settings that your website needs to work (like API keys). We don't put them in code for security.

## If you skipped them during deployment:

### 6.1 Go to Project Settings

1. Log in to Vercel at https://vercel.com/dashboard
2. Click on your **`porefect-skincare`** project
3. Click on the **"Settings"** tab (at the top)

### 6.2 Add Variables

1. Click **"Environment Variables"** in the left sidebar
2. Add the three variables:

**Variable 1: WC_URL**
- Name: `WC_URL`
- Value: `https://porefect.in`
- Environments: Check all three (Production, Preview, Development)
- Click "Save"

**Variable 2: WC_KEY**
- Name: `WC_KEY`
- Value: Your WooCommerce consumer key
- Environments: Check all three
- Click "Save"

**Variable 3: WC_SECRET**
- Name: `WC_SECRET`
- Value: Your WooCommerce consumer secret
- Environments: Check all three
- Click "Save"

### 6.3 Redeploy After Adding Variables

1. Go back to the **"Deployments"** tab
2. Find your latest deployment
3. Click the **"..."** (three dots) menu on the right
4. Click **"Redeploy"**
5. Wait for the new deployment to finish ✅

---

# STEP 7: Test Your Website
<a id="step-7-test-your-website"></a>

## How to visit your live website:

### 7.1 Find Your Website URL

1. Log in to Vercel
2. Click on your **`porefect-skincare`** project
3. Look for the blue **"Visit"** button (top-right area)
4. Or copy this URL: `https://porefect-skincare.vercel.app`
5. Paste it in your browser and press Enter

### 7.2 Test Main Features

Once your website loads, test these things:

✅ **Homepage loads**
- Can you see the Porefect logo?
- Can you see products?

✅ **Navigation works**
- Click "Shop" - does it show products?
- Click "About" - does it load?
- Click "Contact" - does it load?

✅ **Add to Cart**
- Click a product
- Click "Add to Cart" button
- Check if the cart count increases (top-right)

✅ **Cart Page**
- Click the shopping bag icon (top-right)
- Can you see your added products?

✅ **Product Page**
- Click on a product
- Do you see the product image and details?

### 7.3 Check Browser Console for Errors

1. Right-click anywhere on the page
2. Select **"Inspect"** or press `F12`
3. Look at the **"Console"** tab
4. You should NOT see any red error messages

If everything works, you're done! 🎉

---

# TROUBLESHOOTING
<a id="troubleshooting"></a>

## ❌ Problem 1: Build Failed on Vercel

**What you'll see:**
- Red "FAILED" status on the deployment
- Error message about "build error"

**How to fix:**

1. Log in to Vercel
2. Click your project
3. Click on the failed deployment
4. Click **"Build Logs"** to see what went wrong
5. Take a screenshot and share with your developer

## ❌ Problem 2: Website Shows Blank Page

**How to fix:**

1. Press `F12` to open Developer Console
2. Look for red error messages
3. If you see "API error" or "fetch failed":
   - Check if environment variables are set correctly
   - Make sure WC_URL, WC_KEY, WC_SECRET are correct

## ❌ Problem 3: Products Not Loading

**How to fix:**

1. Click your project on Vercel
2. Go to **Settings** → **Environment Variables**
3. Make sure all 3 variables are set:
   - WC_URL ✓
   - WC_KEY ✓
   - WC_SECRET ✓
4. Click **Redeploy** on the Deployments tab

## ❌ Problem 4: "Cannot find module" Error

**This is usually fixed automatically.** If you still see it:

1. Log in to Vercel
2. Click your project
3. Click **Settings** → **General**
4. Scroll down to **"Build Command"**
5. Make sure it says: `npm run build`
6. Click **Redeploy**

## ❌ Problem 5: "Git not found" Error in Command Prompt

**How to fix:**

1. Install Git from: https://git-scm.com/download/win
2. Restart Command Prompt
3. Try the commands again

---

# 🎯 QUICK REFERENCE CHECKLIST

Print this out and check each item as you complete it:

```
BEFORE DEPLOYMENT:
☐ Downloaded and installed Git
☐ Configured Git with your name and email
☐ Code folder is at C:\Users\priii\Downloads\porefect-skincare
☐ Checked that .env file doesn't have credentials

GITHUB:
☐ Created GitHub account (https://github.com)
☐ Created new repository named "porefect-skincare"
☐ Opened Command Prompt at your project folder
☐ Ran: git init
☐ Ran: git add .
☐ Ran: git commit -m "Initial commit: Porefect skincare app"
☐ Ran: git branch -M main
☐ Ran: git remote add origin https://github.com/YOUR-USERNAME/porefect-skincare.git
☐ Ran: git push -u origin main
☐ Verified code is on GitHub

VERCEL:
☐ Created Vercel account (https://vercel.com)
☐ Imported porefect-skincare repository
☐ Set build command to: npm run build
☐ Set output directory to: dist
☐ Added environment variables (WC_URL, WC_KEY, WC_SECRET)
☐ Clicked Deploy button
☐ Waited for deployment to complete

TESTING:
☐ Visited your live website
☐ Tested homepage loads
☐ Tested navigation works
☐ Tested add to cart
☐ Checked console for errors
☐ Website is live! 🎉
```

---

# 📞 GETTING HELP

If you get stuck:

1. **Screenshot the error** (press Print Screen)
2. **Take note of:**
   - What step you're on
   - What error message you see
   - What you were trying to do
3. **Share with your developer**

---

# 🎉 CONGRATULATIONS!

Once you complete all steps, you'll have:
✅ Your code on GitHub
✅ Your website live on Vercel
✅ A professional e-commerce store online
✅ A custom domain (optional, can be added later)

Your website URL will be something like:
```
https://porefect-skincare.vercel.app
```

Anyone in the world can visit it now!

---

# 📚 NEXT STEPS (Optional)

After deployment is successful:

1. **Get a Custom Domain** (change from vercel.app to your own domain)
   - Go to Vercel Settings → Domains
   - Add your domain
   - Update DNS settings (ask your domain provider)

2. **Enable Automatic Deployments**
   - Already enabled by default
   - Every time you push code to GitHub, Vercel auto-deploys

3. **Monitor Your Website**
   - Vercel shows analytics and error logs
   - Check regularly to make sure everything works

4. **Update Your Products**
   - Log in to WooCommerce admin
   - Add/edit products
   - Changes appear on your website automatically

---

# ⚠️ IMPORTANT REMINDERS

🔒 **NEVER share your:**
- GitHub password
- Vercel password
- WC_KEY or WC_SECRET
- Environment variables

💾 **Always backup your:**
- Code on GitHub ✅
- Credentials in a safe place
- Database backups

🔄 **Keep updating:**
- Git regularly with changes: `git add .`, `git commit`, `git push`
- Vercel will auto-deploy your updates

---

**You've got this! Good luck! 🚀**
