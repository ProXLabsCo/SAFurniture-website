# SA Furniture Website

Complete building decoration and construction services website for SA Furniture, Delhi.

## 🚀 Quick Start

### 1. Install Dependencies
```bash
npm install
```

### 2. Run Locally
```bash
npm start
```
Opens at `http://localhost:3000`

### 3. Build for Production
```bash
npm run build
```

---

## 📤 Deploy to Vercel (Recommended)

### Method 1: Using Vercel CLI (Fastest)

```bash
# Install Vercel CLI
npm install -g vercel

# Login to Vercel
vercel login

# Deploy
vercel

# Deploy to production
vercel --prod
```

### Method 2: Using Vercel Dashboard

1. Go to https://vercel.com
2. Sign up/Login with GitHub
3. Click "Add New Project"
4. Import your GitHub repository
5. Click "Deploy"

---

## 🔧 Setup Form Backend (EmailJS)

1. Go to https://www.emailjs.com and create account
2. Add Gmail service (connect shahjadahmed33376@gmail.com)
3. Create email template
4. Get your credentials:
   - Service ID
   - Template ID
   - Public Key
5. Update in `src/App.js` (lines 30-32):
```javascript
service_id: 'YOUR_SERVICE_ID',
template_id: 'YOUR_TEMPLATE_ID',
user_id: 'YOUR_PUBLIC_KEY',
```

---

## 🌐 Connect Custom Domain

1. In Vercel dashboard → Settings → Domains
2. Add `safurniture.in`
3. Update DNS at your domain registrar:
   - A Record: `76.76.21.21`
   - CNAME: `cname.vercel-dns.com`

---

## 📁 Project Structure

```
safurniture-website/
├── public/
│   └── index.html          # HTML template
├── src/
│   ├── App.js             # Main website component
│   └── index.js           # React entry point
├── package.json           # Dependencies
├── .gitignore            # Git ignore rules
└── README.md             # This file
```

---

## 🎯 Features

- ✅ Responsive design (mobile, tablet, desktop)
- ✅ Contact form with email integration
- ✅ All services showcase
- ✅ SEO optimized
- ✅ Fast loading
- ✅ Modern UI/UX

---

## 📞 Contact Information

- **Name:** Shahjad Ahmad
- **Phone:** 9811108289
- **Email:** shahjadahmed33376@gmail.com
- **Address:** D-56/2 Vijay Vihar Ph-2, Street No 9, Rohini Sector-4, Delhi, 110085

---

## 🛠️ Tech Stack

- React 18
- Tailwind CSS (via CDN)
- Lucide React (icons)
- EmailJS (form backend)

---

## 📝 License

© 2025 SA Furniture. All rights reserved.
