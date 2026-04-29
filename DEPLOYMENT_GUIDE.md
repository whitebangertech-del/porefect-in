# Porefect Skincare - GitHub & Vercel Deployment Guide

## ✅ Issues Fixed

1. **🔴 SECURITY: Removed committed .env credentials**
   - Cleared WooCommerce API keys from `.env`
   - Updated `.gitignore` compliance check
   - Created `.vercelignore` for safe deployment

2. **🔴 REACT BUG: Fixed FloatingPromos.tsx hook error**
   - Changed `useState(() => {...})` to `useEffect(() => {...})`
   - Added proper `useEffect` import

3. **🟡 CONFIG: Updated environment variable setup**
   - Replaced `.env.example` with WooCommerce credentials documentation
   - Removed unused `GEMINI_API_KEY` from vite.config.ts
   - Cleaned up configuration for Vercel

---

## 🚀 Deployment Steps

### Step 1: Create GitHub Repository
```bash
# Initialize git (if not done)
git init
git add .
git commit -m "Initial commit: Clean codebase ready for production"
git branch -M main
git remote add origin https://github.com/yourusername/porefect-skincare.git
git push -u origin main
```

### Step 2: Configure Vercel

1. Go to [vercel.com](https://vercel.com) and sign in
2. Click "New Project"
3. Import your GitHub repository
4. Fill in these settings:

   **Build Command:**
   ```
   npm run build
   ```
   
   **Output Directory:**
   ```
   dist
   ```
   
   **Install Command:**
   ```
   npm install
   ```

5. Add **Environment Variables** in Vercel Project Settings:

   | Variable | Value | Environment |
   |----------|-------|-------------|
   | `WC_URL` | Your WooCommerce store URL (e.g., `https://porefect.in`) | Production, Preview, Development |
   | `WC_KEY` | Your WooCommerce Consumer Key | Production, Preview, Development |
   | `WC_SECRET` | Your WooCommerce Consumer Secret | Production, Preview, Development |

### Step 3: Get WooCommerce Credentials

1. Log in to your WooCommerce admin dashboard
2. Go to **Settings** → **Advanced** → **REST API**
3. Click **Create an API token**
4. Set permissions to **Read/Write**
5. Copy the **Consumer Key** and **Consumer Secret**
6. Paste these into Vercel environment variables

### Step 4: Deploy

1. Click "Deploy" in Vercel
2. Wait for build to complete
3. Your site is live at `https://porefect.vercel.app` (or your custom domain)

---

## 📋 Pre-Deployment Checklist

- ✅ No `.env` file committed (sensitive credentials removed)
- ✅ All React hooks properly imported
- ✅ TypeScript compilation passes (`npm run lint`)
- ✅ No browser console errors in development (`npm run dev`)
- ✅ `.vercelignore` configured
- ✅ `vercel.json` configured correctly
- ✅ All dependencies in `package.json`
- ✅ Environment variables documented in `.env.example`

---

## 🔧 Local Development

```bash
# Install dependencies
npm install

# Create .env.local (copy from .env.example and fill in values)
cp .env.example .env.local

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

---

## 🛡️ Security Best Practices

1. **Never commit `.env` files** - they're already in `.gitignore`
2. **Set credentials in Vercel Dashboard**, not in code
3. **Use environment-specific variables** for different deployments
4. **Rotate WooCommerce API keys** periodically
5. **Use `.vercelignore`** to exclude unnecessary files from deployment

---

## 📞 Troubleshooting

### Build fails with "API not found"
- Ensure `WC_URL`, `WC_KEY`, and `WC_SECRET` are set in Vercel

### Products show as static data
- In dev mode (`import.meta.env.DEV`), static products are used
- In production, API calls are made to WooCommerce
- Check browser Network tab to see API requests

### Styles missing after deployment
- Ensure Tailwind is installed: `npm install @tailwindcss/vite tailwindcss`
- Run `npm run build` locally to test

### Environment variables not loading
- Vercel caches env vars - redeploy after adding/changing them
- Click "Redeploy" in Vercel dashboard

---

## 📱 API Routes

The following serverless functions are available:

- **GET `/api/products`** - Fetch all published products
- **GET `/api/products?slug=product-slug`** - Fetch single product
- **POST `/api/orders`** - Create a WooCommerce order

---

## 🎯 Performance Optimizations

- Build optimized: Vite bundles efficiently
- Images: Use CDN or Vercel's Image Optimization
- Code splitting: React Router enables automatic route splitting
- Tailwind: Purges unused CSS in production

---

## 📚 Resources

- [Vite Documentation](https://vitejs.dev)
- [React Router Guide](https://reactrouter.com)
- [Vercel Deployment Guide](https://vercel.com/docs)
- [WooCommerce REST API](https://woocommerce.com/document/woocommerce-rest-api/)
- [Tailwind CSS](https://tailwindcss.com)
