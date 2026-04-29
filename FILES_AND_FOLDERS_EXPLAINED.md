# 📁 PROJECT FILES EXPLAINED
## Understanding Your Porefect Skincare Project

---

## 🎯 WHAT IS THIS PROJECT?

This is a **professional e-commerce website** for skincare products. It connects to your WooCommerce store and shows:
- Products with images and descriptions
- Shopping cart functionality
- Checkout page
- Product details page
- Customer account page
- And more!

---

## 📂 FOLDER & FILE STRUCTURE

### 🗂️ MAIN FOLDERS

#### 📁 `src/` (Source Code - **Most Important**)
**What:** The main code that makes your website work  
**Contains:**
- `App.tsx` - Main website structure
- `main.tsx` - Website startup file
- `index.css` - Website styling

**Sub-folders:**
```
src/components/     - Individual website parts (buttons, headers, etc.)
src/pages/          - Full pages (home, shop, cart, checkout, etc.)
src/hooks/          - Custom functions (cart handling, product loading)
src/services/       - Connection to WooCommerce API
src/constants.ts    - Product information
```

#### 📁 `api/` (Server Code)
**What:** Code that runs on Vercel's servers  
**Contains:**
- `products.ts` - Gets products from WooCommerce
- `orders.ts` - Saves orders to WooCommerce

#### 📁 `public/` (Website Images)
**What:** All product images and graphics  
**Contains:** Folders with product photos (pigmentation-serum, vitamin-c-serum, etc.)

#### 📁 `node_modules/` (Dependencies - **Do NOT touch!**)
**What:** All the code libraries your website uses  
**Size:** ~500MB (will be rebuilt by Vercel automatically)  
**Note:** This folder is automatically created when you install dependencies. You don't need to upload it, Vercel will do it.

#### 📁 `dist/` (Built Website - **Do NOT touch!**)
**What:** The compiled version ready to publish  
**Created by:** `npm run build` command  
**Note:** Vercel creates this automatically during deployment

---

## 📄 CONFIGURATION FILES

### ⚙️ Files You Should Know About

#### `package.json`
**What:** Lists all the libraries and commands your website uses  
**Contains:**
- List of dependencies (React, Tailwind, etc.)
- Build commands (npm run build)
- Project info (name, version)

#### `tsconfig.json`
**What:** TypeScript configuration (TypeScript is a programming language)  
**Purpose:** Tells TypeScript how to check your code for errors

#### `vite.config.ts`
**What:** Build tool configuration  
**Purpose:** Tells Vite how to build your website for production

#### `tailwind.config.js` *(if present)*
**What:** Styling framework configuration  
**Purpose:** Tells Tailwind CSS how to create styles

#### `vercel.json`
**What:** Vercel configuration  
**Contains:** How Vercel should handle your website
**Includes:** Rules for routing and how to build your site

---

## 🔐 SECURITY & ENVIRONMENT FILES

#### `.env` ⚠️ IMPORTANT
**What:** Local environment variables (secrets)  
**Purpose:** Stores sensitive information  
**Current Status:** ✅ Cleaned and safe (no credentials)  
**Note:** Never commit credentials here - use Vercel dashboard instead

#### `.env.example`
**What:** Template for environment variables  
**Purpose:** Shows other developers what variables they need  
**Contains:** Instructions for WooCommerce setup

#### `.gitignore`
**What:** Tells Git which files to NOT upload  
**Currently ignores:**
- `.env` files (keeps secrets safe)
- `node_modules/` (too large, Vercel installs it)
- `dist/` (automatically generated)
- Log files

#### `.vercelignore`
**What:** Tells Vercel which files NOT to deploy  
**Purpose:** Speed up deployments by excluding unnecessary files

---

## 📚 DOCUMENTATION FILES

#### `README.md`
**What:** Project overview and quick start guide  
**Who should read it:** Anyone new to the project  
**Contains:** Setup instructions, tech stack info, scripts

#### `DEPLOYMENT_GUIDE.md`
**What:** Comprehensive deployment instructions  
**Who should read it:** Someone deploying to Vercel  
**Contains:** Step-by-step Vercel setup, environment variables, troubleshooting

#### `STEP_BY_STEP_VERCEL_DEPLOYMENT.md` ⭐ **READ THIS!**
**What:** Beginner-friendly deployment guide  
**Who should read it:** YOU! (If you don't know much about coding)  
**Contains:** Super detailed instructions with explanations

#### `QUICK_REFERENCE_CARD.md`
**What:** Quick reference while deploying  
**Who should use it:** Everyone! (Keep it open while deploying)  
**Contains:** Commands, settings, quick troubleshooting

#### `FIX_SUMMARY.md`
**What:** List of all bugs that were fixed  
**Purpose:** Understand what was wrong and how it was fixed

---

## 🔧 IMPORTANT FILES EXPLAINED

### `src/App.tsx` - Main Website File
```
This is like the "skeleton" of your website.
It shows:
- Header (top navigation)
- Navigation routes (which page to show)
- Main content area
- Footer
- WhatsApp chat button
```

### `src/constants.ts` - Product Information
```
This file contains:
- All product details (name, price, images)
- Product descriptions
- Ingredients list
- Benefits list
```

### `src/pages/` - Different Website Pages
```
HomePage.tsx       → Home page (what people see first)
ShopPage.tsx       → All products page
ProductPage.tsx    → Single product detail page
CartPage.tsx       → Shopping cart
CheckoutPage.tsx   → Order checkout & payment
AccountPage.tsx    → Customer account
AboutPage.tsx      → About the brand
ContactPage.tsx    → Contact form
WishlistPage.tsx   → Wishlist/favorites
```

### `api/products.ts` - Get Products from WooCommerce
```
This code:
1. Receives request from website
2. Connects to WooCommerce API (securely)
3. Gets product list
4. Sends products to website
5. Returns products as JSON
```

### `api/orders.ts` - Save Orders to WooCommerce
```
This code:
1. Receives order info from checkout page
2. Creates new order in WooCommerce
3. Saves customer details
4. Saves order items
5. Returns confirmation to website
```

---

## 🎨 STYLING & UI FILES

### `src/index.css`
**What:** Global styling rules  
**Contains:** Base styles, animations, custom classes  
**Uses:** Tailwind CSS framework

### `public/images/`
**What:** All product and banner images  
**Files:** Product photos (.jpg, .png)

---

## 📦 KEY DEPENDENCIES (Libraries)

| Library | What It Does |
|---------|------------|
| **React** | Main framework for building websites |
| **TypeScript** | Programming language that checks for errors |
| **Vite** | Tool that builds/compiles your code |
| **React Router** | Navigation between pages |
| **Tailwind CSS** | Framework for styling (colors, layout) |
| **Motion** | Smooth animations |
| **Lucide React** | Icon library |

---

## 🔄 DATA FLOW

### How Your Website Works:

```
1. User visits: https://porefect-skincare.vercel.app
                        ↓
2. Vercel loads your website code
                        ↓
3. React renders the pages in browser
                        ↓
4. User clicks "Shop"
                        ↓
5. Website calls: /api/products
                        ↓
6. Vercel function connects to WooCommerce
                        ↓
7. WooCommerce sends product data
                        ↓
8. Website displays products
                        ↓
9. User adds to cart
                        ↓
10. Cart saved in browser (localStorage)
                        ↓
11. User clicks "Checkout"
                        ↓
12. Website calls: /api/orders
                        ↓
13. Vercel function creates order in WooCommerce
                        ↓
14. Order confirmed ✅
```

---

## ✅ WHAT'S BEEN FIXED

All these files have been checked and fixed:

```
✅ .env                  → Credentials removed
✅ .env.example          → Updated for WooCommerce
✅ .vercelignore         → Created (new file)
✅ FloatingPromos.tsx    → React hook fixed
✅ vite.config.ts        → Unused code removed
✅ README.md             → Updated
```

---

## 🎯 FILES YOU CAN IGNORE

You don't need to understand these:

- `node_modules/` - Automatically installed
- `dist/` - Automatically generated
- `package-lock.json` - Auto-generated by npm
- `.git/` - Git version control (auto-created)
- `.gitignore` - Just configuration
- `metadata.json` - Project metadata

---

## 💡 WHEN YOU NEED TO EDIT FILES

### To Change Product Information:
Edit: `src/constants.ts`

### To Change Website Text:
Edit: `src/pages/HomePage.tsx` or other page files

### To Change Colors/Styling:
Edit: `src/index.css` or component files

### To Add New Pages:
Create new file in: `src/pages/`

### To Upload Code:
Use Git commands (see STEP_BY_STEP guide)

---

## 🚀 DEPLOYMENT PROCESS

When you deploy to Vercel:

```
1. You push code to GitHub
                ↓
2. Vercel detects the push
                ↓
3. Vercel runs: npm install
   (Installs all libraries from package.json)
                ↓
4. Vercel runs: npm run build
   (Compiles code into dist/ folder)
                ↓
5. Vercel uploads dist/ to servers
                ↓
6. Your website is live! 🎉
```

---

## 🔒 IMPORTANT SECURITY INFO

### Files That Contain Secrets:
- `.env` ⚠️ **Keep private, never commit**

### How to Keep Secrets Safe:
1. ✅ Store in Vercel Environment Variables (not in code)
2. ✅ Use `.gitignore` to prevent uploading
3. ✅ Never share your password or API keys
4. ✅ Rotate keys periodically

### Safe vs Unsafe:
```
❌ UNSAFE (NEVER DO THIS):
git commit -m "Adding API keys"
WC_KEY = "ck_f210757d8bafd96f99b65f43bdda850a4a35f694"

✅ SAFE (DO THIS INSTEAD):
Add WC_KEY to Vercel Environment Variables
Vercel automatically injects it at runtime
Code never sees it!
```

---

## 📞 QUICK QUESTIONS

**Q: Can I delete `node_modules/` folder?**  
A: Yes, Vercel will rebuild it. It's auto-generated.

**Q: Should I upload `dist/` folder?**  
A: No, Vercel builds it automatically.

**Q: What if I break something?**  
A: Don't worry! You can:
- Revert the change using Git
- Or redeploy from GitHub
- Your live website won't break

**Q: How do I update my website?**  
A: Edit files → git push → Vercel auto-deploys

**Q: How do I add new products?**  
A: Edit WooCommerce admin, NOT this code

---

## 🎓 LEARNING RESOURCES

Want to understand the code better?

- **React Documentation:** https://react.dev
- **Vite Documentation:** https://vitejs.dev
- **TypeScript Basics:** https://www.typescriptlang.org
- **Tailwind CSS:** https://tailwindcss.com
- **React Router:** https://reactrouter.com
- **WooCommerce API:** https://woocommerce.com/document/woocommerce-rest-api/

---

**That's it! You now understand what every file does! 🎉**
