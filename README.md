# 🏥 CareConnect – Healthcare Marketplace UI

A professional, fancy healthcare marketplace frontend built with React.

## 🎨 Design System
- **Fonts**: Syne (headings) + DM Sans (body)
- **Colors**: Teal primary, warm accent, clean slate neutrals
- **Style**: Modern SaaS — glass morphism, gradient accents, smooth hover effects

## 📦 Pages Included

| Page | Route | Description |
|------|-------|-------------|
| Homepage | `/` | Hero, Services, Stats, How It Works, Caregivers, Testimonials, FAQ, Blog, CTA |
| Services | `/services` | All 6 service categories with filters |
| Caregivers | `/caregivers` | Caregiver grid with search & sort |
| Booking | `/booking` | 4-step booking flow |
| Login | `/login` | Auth page with split layout |
| Signup | `/signup` | Registration page |
| Admin | `/admin` | Dashboard with KPIs, bookings table, caregiver management |

## 🚀 Setup & Run

```bash
# 1. Install dependencies
npm install

# 2. Start dev server
npm start

# 3. Open http://localhost:3000
```

## 🗂 Folder Structure
```
src/
├── components/
│   ├── layout/        # Navbar, Footer
│   └── sections/      # Hero, Services, Caregivers, Stats, Testimonials, FAQ, Blog, CTA, HowItWorks
├── pages/
│   ├── home/          # HomePage
│   ├── services/      # ServicesPage
│   ├── caregivers/    # CaregiversPage
│   ├── booking/       # BookingPage (multi-step)
│   ├── auth/          # Login + Signup
│   └── admin/         # AdminDashboard
├── constants/
│   └── data.js        # All mock data
├── App.js             # Routing
└── index.css          # Global styles + design tokens
```

## 🔌 Connect to Your Backend

In each page, replace mock data with real API calls using `axios`:

```js
import axios from 'axios';

const API = axios.create({ baseURL: 'http://localhost:8000/api' });

// Example:
const services = await API.get('/services');
```

## 📱 Features
- ✅ Fully responsive (mobile-first)
- ✅ Sticky transparent navbar with scroll effect
- ✅ Multi-step booking form with state
- ✅ Admin dashboard with sidebar navigation
- ✅ Animated testimonial carousel
- ✅ FAQ accordion
- ✅ CSS-only animations (no heavy libraries needed)
- ✅ Google Fonts preloaded
- ✅ Clean component architecture
