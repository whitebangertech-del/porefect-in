# 🚀 VERCEL DEPLOYMENT - QUICK START CARD
## Keep This Open While You Deploy!

---

## 📍 WHERE YOUR CODE IS LOCATED
```
C:\Users\priii\Downloads\porefect-skincare
```
👉 This is the folder containing all your website code.

---

## 3️⃣ ACCOUNTS YOU NEED TO CREATE

| Service | Website | What It Does |
|---------|---------|------------|
| **GitHub** | https://github.com | Store your code online |
| **Vercel** | https://vercel.com | Deploy & host your website |
| **WooCommerce** | Your existing store | Provide products & orders API |

---

## 📋 COMMANDS TO RUN IN COMMAND PROMPT

### STEP 1: Open Command Prompt
- Press `Win + R`
- Type: `cmd`
- Press Enter

### STEP 2: Go to Your Project Folder
```
cd C:\Users\priii\Downloads\porefect-skincare
```
Press Enter

### STEP 3: Run These Commands (One by One)

```bash
# Command 1
git init

# Command 2
git add .

# Command 3
git commit -m "Initial commit: Porefect skincare app"

# Command 4
git branch -M main

# Command 5 ⚠️ CHANGE YOUR-USERNAME TO YOUR GITHUB USERNAME!
git remote add origin https://github.com/YOUR-USERNAME/porefect-skincare.git

# Command 6
git push -u origin main
```

---

## 🔑 ENVIRONMENT VARIABLES TO ADD ON VERCEL

**These are secret settings your website needs.**

```
Variable 1:
Name:  WC_URL
Value: https://porefect.in

Variable 2:
Name:  WC_KEY
Value: (Ask your store admin)

Variable 3:
Name:  WC_SECRET
Value: (Ask your store admin)
```

**Add to:** Settings → Environment Variables → All environments ✅

---

## 🎯 BUILD SETTINGS ON VERCEL

Make sure Vercel has these settings:

```
Build Command:     npm run build
Output Directory:  dist
Install Command:   npm install
Framework:         Vite
```

---

## ✅ VERIFICATION STEPS

After everything is deployed, check these:

| Feature | How to Test | Expected Result |
|---------|------------|-----------------|
| **Website Loads** | Visit your Vercel URL | You see the Porefect website |
| **Products Show** | Go to /shop | Products load from WooCommerce |
| **Add to Cart** | Click "Add to Cart" | Cart number increases (top-right) |
| **No Errors** | Press F12, go to Console | No red error messages |

---

## 📱 YOUR WEBSITE URL

After deployment:
```
https://porefect-skincare.vercel.app
```

Share this URL with anyone to show them your website!

---

## 🆘 QUICK TROUBLESHOOTING

| Problem | Quick Fix |
|---------|-----------|
| **Build Failed** | Check Vercel Build Logs for errors |
| **Products Not Loading** | Verify WC_KEY and WC_SECRET are correct in Vercel |
| **Page is Blank** | Press F12 to check console for error messages |
| **Still Broken?** | Redeploy from Vercel Deployments tab |

---

## 📞 WHEN TO ASK FOR HELP

You'll need to ask someone for:
- **WC_KEY** - From your WooCommerce store admin
- **WC_SECRET** - From your WooCommerce store admin
- **GitHub password** - Only you should know this
- **Vercel password** - Only you should know this

---

## ⏱️ TIME ESTIMATE

| Step | Time |
|------|------|
| Create GitHub Account | 5 minutes |
| Upload Code to GitHub | 10 minutes |
| Create Vercel Account | 5 minutes |
| Deploy on Vercel | 5-10 minutes |
| Add Environment Variables | 5 minutes |
| Test Website | 5 minutes |
| **TOTAL** | **35-45 minutes** |

---

## 🎉 YOU'LL KNOW IT'S SUCCESSFUL WHEN:

✅ You can visit your website at the Vercel URL  
✅ Products are showing on the Shop page  
✅ You can add items to cart  
✅ No red errors in browser console  
✅ Your friends can visit the URL and see the website  

---

## 📝 NOTES FOR YOUR DEVELOPER

If you have questions, provide:
1. Screenshot of the error
2. Which step you're stuck on
3. Exact error message you see
4. What you were trying to do when it failed

---

**GOOD LUCK! YOU'VE GOT THIS! 🚀**
