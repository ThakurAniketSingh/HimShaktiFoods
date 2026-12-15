# 🏔️ HimShakti Foods — Storefront, Admin Panel & AI Chat Assistant

**HimShakti Foods** is a full-stack e-commerce storefront and management platform built for **HimShakti Food Processing Unit**, using **React**, **Tailwind CSS**, **Vercel Serverless Functions**, and **MongoDB Atlas**.

Customers can browse products, filter categories, place orders directly via **WhatsApp** (no checkout friction or login required), submit reviews, and ask questions to a **smart AI Chat Assistant**. Meanwhile, store owners get a **password-protected Admin Panel** to manage products, moderate customer reviews, and update contact/WhatsApp details in real time.

---

## 📌 Quick Overview: How the Platform Works

```mermaid
flowchart LR
    DB[(MongoDB Atlas\nProducts, Reviews, Contact, Security)]
    S["🛍️ Public Storefront\n(src/pages/)\nBrowse Catalog, WhatsApp Order,\nReviews & AI Chat"]
    A["🔧 Admin Panel\n(/admin)\nManage Products, Moderate\nReviews & Contact Info"]
    AI["🤖 AI Chat Assistant\n(api/chat.js)\nGroq LLM + Fast-Path RegEx\n& Fuzzy Matching"]

    S <--> DB
    A <--> DB
    AI <--> DB
    S <--> AI
```

| Part | Route / Folder | Who Uses It? | Main Purpose |
| :--- | :--- | :--- | :--- |
| **1. Public Storefront** | `/` (`src/pages/`) | Customers / Visitors | Browse Himalayan food products (Juices, Pickles, Snacks, SuperFoods, Sweets), order via WhatsApp, read/submit reviews, and chat with the AI assistant. |
| **2. Admin Panel** | `/admin` (`src/admin/`) | Store Owner / Admin | Add/edit/delete products, import/export JSON backups, approve/reject visitor reviews, and update store contact & WhatsApp details live. |
| **3. Serverless API + AI** | `api/` & `lib/` | Frontend & Chat Widget | Handles REST endpoints (within Vercel Hobby's 12-function limit), HMAC session auth, MongoDB rate limiting, and Groq AI chat responses. |

---

## ✨ Features

### 1. 🛍️ Customer Storefront (`src/pages/`)
- **Home Page (`/`)**: Hero banner, store highlights, origin story, featured products, and approved customer testimonials.
- **Full Product Catalog (`/products`)**: Filter by category or "On Sale" status, search products, and sort results dynamically.
- **WhatsApp Direct Ordering (`/how-to-order`)**: 4-step ordering guide and instant WhatsApp order buttons across product cards, Navbar, Footer, and Contact page—automatically synced with the Admin panel's WhatsApp number.
- **Customer Reviews (`/contact`)**: Visitors can leave product/store reviews via `ReviewSubmitForm`, which go into moderation before appearing publicly.
- **Dark & Light Mode**: Built-in theme toggle (`ThemeToggle`) that respects system preference across both public pages and the Admin panel.
- **Lazy-Loaded Admin Code**: Admin routes are code-split via `React.lazy`, so regular shoppers never download admin JavaScript.

### 2. 🤖 Smart AI Chat Assistant (`api/chat.js`)
- **Catalog-Aware Answers**: Uses live product catalog and store contact info from MongoDB (cached for 30 seconds) as its source of truth via **Groq API** (`openai/gpt-oss-20b`).
- **Fast-Path Intent Interception**: Common questions (greetings, menu/categories, contact details) are answered instantly using RegEx without calling the AI API, saving quota and latency.
- **Fuzzy Matching (Typo Tolerance)**: Understands misspelled queries (e.g., `"nibu achar"` -> Lemon Pickle) using similarity/Levenshtein matching.
- **Hinglish Support & Rate Limiting**: Handles Hindi/Hinglish queries naturally, auto-retries on Groq `429` rate limits, and protects against abuse with MongoDB-backed IP rate limiting (`ChatAttempt`).

### 3. 🔧 Admin Panel (`/admin/login`)
- **Product Management (`/admin`)**: Create, edit, and delete products, toggle sale badges, bulk **Import / Export JSON** (`productIO.js`), and manage stock/categories.
- **Review Moderation (`/admin/reviews`)**: View Pending, Approved, or Rejected visitor reviews—approve to publish on the Home page, or add/edit reviews directly.
- **Live Contact Settings (`/admin/contact`)**: Edit address, phone, business hours, email, delivery note, WhatsApp number/message, and Google Maps embed—changes apply site-wide immediately.

---

## 🛠️ Tech Stack

- **Frontend**: React 18, React Router 6, Tailwind CSS 3, Vite, `react-markdown`
- **Backend**: Vercel Serverless Functions (`api/`, 12 Node.js functions)
- **Database**: MongoDB Atlas + Mongoose (`^9.7.1`)
- **AI Engine**: Groq API (`openai/gpt-oss-20b`)
- **Hosting**: Vercel (`vercel.json` with SPA rewrites, immutable asset caching, and security headers)

---

## 📁 Project Structure

```text
HimShaktiFoods/
├── api/                         # Vercel Serverless Functions (12 total routes)
│   ├── admin/                   # Admin login, logout, session check, products & reviews CRUD
│   ├── contact/                 # Get/update store contact details
│   ├── products/                # Public product list & single product endpoints
│   ├── testimonials/            # Public reviews list, submit & moderation endpoints
│   └── chat.js                  # Groq AI chat assistant with fast-path & rate limiting
├── lib/                         # Mongoose models, DB connection & auth helpers
│   ├── db.js                    # Cached MongoDB connection helper
│   ├── session.js               # HMAC-SHA256 signed HttpOnly session tokens
│   ├── auth.js                  # Admin route auth middleware
│   ├── Product.js               # Product schema
│   ├── Testimonial.js           # Review/testimonial schema
│   ├── ContactInfo.js           # Contact & WhatsApp settings schema
│   ├── LoginAttempt.js          # Brute-force login rate-limit tracker
│   ├── ChatAttempt.js           # AI chat IP rate-limit tracker
│   └── Counter.js               # Auto-increment ID counter
├── public/images/               # Optimized WebP category & product images, sitemap.xml, robots.txt
├── src/
│   ├── admin/                   # Lazy-loaded Admin Dashboard, Reviews, Contact, Modals & Auth
│   ├── components/              # Navbar, Footer, ProductCard, ChatWidget, ThemeToggle, Skeletons
│   ├── context/                 # ProductsContext, TestimonialsContext, ContactContext, ThemeContext
│   ├── hooks/                   # Custom React hooks (useMediaQuery, useVisibleInterval)
│   ├── pages/                   # Home, Products, About, HowToOrder, Contact, NotFound
│   └── App.jsx                  # Routing & lazy-loading setup
├── .env.example                 # Environment variable template
├── vercel.json                  # Vercel routing, caching & HTTP security headers
└── package.json                 # Dependencies & Vite scripts
```

---

## 🗄️ MongoDB Collections (`lib/`)

- `Product` — Product catalog items (name, category, price, sale status, descriptions, images)
- `Testimonial` — Customer reviews with moderation status (`pending`, `approved`, `rejected`)
- `ContactInfo` — Store address, timings, map embed, email, phone, and global WhatsApp number
- `LoginAttempt` & `ChatAttempt` — IP-based brute-force and spam rate limiting
- `Counter` — Sequential ID generator

---

## 🔒 Security Features Built-In

- **Signed Session Cookies (`lib/session.js`)**: Admin login issues an HMAC-SHA256 signed, `HttpOnly`, 24-hour session token—never storing the raw password in the browser.
- **Brute-Force Protection**: MongoDB-backed `LoginAttempt` rate-limiter blocks repeated failed admin logins.
- **Vercel Security Headers (`vercel.json`)**: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `X-XSS-Protection`, `Referrer-Policy`, and `Permissions-Policy`.
- **Input Sanitization**: Strips control characters and clamps message length in `api/chat.js`.

---

## 🚀 How to Run Locally

> **Important:** Use `vercel dev` instead of `npm run dev` so both the React frontend and `/api` serverless functions run together.

### Step 1: Clone & Install Dependencies
```bash
git clone https://github.com/ThakurAniketSingh/HimShaktiFoods.git
cd HimShaktiFoods
npm install
npm install -g vercel
```

### Step 2: Configure Environment Variables
Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```
Fill in the values inside `.env`:
- `MONGODB_URI` — Your MongoDB Atlas connection string (`mongodb+srv://...`)
- `ADMIN_PASSWORD` — Strong password for `/admin/login` (also signs session cookies)
- `GROQ_API_KEY` *(optional)* — Free API key from [console.groq.com](https://console.groq.com) for the AI chat assistant

### Step 3: Run Development Server
```bash
vercel dev
```
Open **http://localhost:3000** in your browser (Admin login is at `http://localhost:3000/admin/login`).

---

## 🌐 Deploying to Vercel

1. Push/import this repository in [vercel.com/new](https://vercel.com/new).
2. Add `MONGODB_URI`, `ADMIN_PASSWORD`, and `GROQ_API_KEY` under **Project Settings → Environment Variables**.
3. Before going live, update your production domain in `index.html` (meta tags), `public/sitemap.xml`, and `public/robots.txt`.
4. Deploy! (`vercel.json` handles SPA rewrites and serverless function config automatically—keep total `/api` functions at or below 12 if on Vercel's free Hobby plan.)

---

## 📄 License

This project was created by **Aniket Singh** ([@ThakurAniketSingh](https://github.com/ThakurAniketSingh)). Feel free to explore, learn from, and adapt it!
