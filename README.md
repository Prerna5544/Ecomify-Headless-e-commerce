# 🛍️ Ecomify — Headless E-commerce

A modern headless e-commerce solution built with **Next.js** and **WordPress (WooCommerce REST API)**.  
Migrated from a legacy WooCommerce site to a lightning-fast, API-driven architecture.

![Ecomify Banner](https://via.placeholder.com/1200x400?text=Ecomify+Headless+E-commerce)

---

## ✨ Features
- ⚡ **Blazing fast** Next.js frontend with SSR for SEO optimization  
- 🔗 Real-time product & order data via **WooCommerce REST API**  
- 📱 Fully responsive & mobile-first UI  
- 🖼️ Optimized images with lazy loading  
- 🚀 Improved **Core Web Vitals** & reduced TTFB  

---

## 🛠️ Tech Stack
- **Frontend**: Next.js, React, TailwindCSS  
- **Backend**: WordPress (WooCommerce API)  
- **Deployment**: Vercel / Netlify  
- **Data Fetching**: `getServerSideProps`, `getStaticProps`  

---

## 📦 Installation & Setup

```bash
# 1. Clone the repo
git clone https://github.com/yourusername/ecomify-headless-ecommerce.git

# 2. Go into the project folder
cd ecomify-headless-ecommerce

# 3. Install dependencies
npm install

# 4. Add environment variables
# Create a `.env.local` file and add:
NEXT_PUBLIC_WP_API_URL=https://yourwordpresssite.com/wp-json/wc/v3
NEXT_PUBLIC_WP_CONSUMER_KEY=your_key
NEXT_PUBLIC_WP_CONSUMER_SECRET=your_secret

# 5. Run the project locally
npm run dev
