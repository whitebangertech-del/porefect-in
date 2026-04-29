<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Porefect — Clinical Skincare for Indian Skin

A premium React + TypeScript e-commerce platform built with Vite, featuring scientific skincare products formulated for melanin-rich skin.

## 🚀 Quick Start

### Prerequisites
- Node.js 20+
- npm or yarn

### Local Development

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure environment variables:**
   ```bash
   cp .env.example .env.local
   # Edit .env.local and add your WooCommerce credentials
   ```

3. **Run development server:**
   ```bash
   npm run dev
   ```
   The app will be available at `http://localhost:3000`

4. **Build for production:**
   ```bash
   npm run build
   ```

5. **Preview production build:**
   ```bash
   npm run preview
   ```

## 📦 Deployment

### Deploy to Vercel (Recommended)

See [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) for complete instructions.

Quick steps:
1. Push code to GitHub
2. Connect repository to Vercel
3. Set environment variables in Vercel dashboard:
   - `WC_URL` - Your WooCommerce store URL
   - `WC_KEY` - WooCommerce API consumer key
   - `WC_SECRET` - WooCommerce API consumer secret
4. Deploy!

## 🏗️ Project Structure

```
src/
├── components/          # React components
├── pages/              # Page components
├── hooks/              # Custom React hooks
├── services/           # API service layer
├── constants.ts        # Product data & types
└── App.tsx            # Main app component

api/
├── products.ts         # Serverless function for products API
└── orders.ts          # Serverless function for orders API
```

## 🛠️ Tech Stack

- **Frontend:** React 19, TypeScript, Vite
- **Routing:** React Router v7
- **Styling:** Tailwind CSS 4
- **Animations:** Motion (Framer Motion)
- **UI Icons:** Lucide React
- **Backend API:** WooCommerce REST API
- **Deployment:** Vercel Serverless Functions
- **Hosting:** Vercel

## 🎨 Features

- ✅ Product catalog with advanced filtering
- ✅ Shopping cart with localStorage persistence
- ✅ Secure checkout with WooCommerce integration
- ✅ Responsive design for mobile & desktop
- ✅ Smooth animations and transitions
- ✅ Product detail pages with image gallery
- ✅ Floating promotion modal
- ✅ WhatsApp chat integration
- ✅ Server-side API with secure credentials

## 📝 Environment Variables

Required for production:

```env
WC_URL=https://your-woocommerce-store.com
WC_KEY=your_woocommerce_api_key
WC_SECRET=your_woocommerce_api_secret
```

**Note:** Never commit `.env` files. Use Vercel's Environment Variables dashboard for production.

## 🔐 Security

- WooCommerce credentials are server-side only
- Environment variables are never exposed to the browser
- Sensitive data is hidden from `.env` files in git
- API calls go through Vercel serverless proxies

## 📱 Available Scripts

| Script | Purpose |
|--------|---------|
| `npm run dev` | Start dev server on port 3000 |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run TypeScript type check |
| `npm run clean` | Remove dist folder |

## 🚨 Troubleshooting

**Products not loading?**
- Check WooCommerce API credentials in Vercel
- Verify WC_URL is accessible from the browser console

**Checkout errors?**
- Ensure order API endpoint is working: `POST /api/orders`
- Check WooCommerce API permissions are set to Read/Write

**Build fails?**
- Run `npm install` to ensure all dependencies are installed
- Check Node.js version: `node --version` (must be 20+)

## 📄 License

This is a premium product. All rights reserved.

## 📞 Support

For deployment issues, see [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md)
