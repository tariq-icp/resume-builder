# ResumeBuilder — Full Stack Next.js Application

A production-grade resume builder cloned from resume.com, built with Next.js 14, Prisma, NextAuth, Stripe, and Tailwind CSS.

---

## 🚀 Features

### Frontend (User-Facing)
- **Landing Page** — Hero, stats, features, how-it-works, templates preview, testimonials, pricing, FAQ, CTA
- **Resume Builder** — Real-time drag-and-drop editor with live preview
  - 7 section editors: Personal Info, Work Experience, Education, Skills, Languages, Certifications, Projects
  - Design panel: colors, fonts, font size, line spacing, margins
  - Zoom in/out preview
  - Auto-save every 3 seconds
  - Manual save
  - PDF / DOCX download
  - ATS score checker
- **Templates Gallery** — 50+ templates with category filters, search, sorting, preview hover
- **User Dashboard** — Resume management, stats, quick actions
- **Settings** — Profile, password, billing, notification preferences
- **Pricing Page** — Monthly/annual toggle with Stripe integration

### Authentication
- Email/password with bcrypt
- Google OAuth
- GitHub OAuth
- Password strength validation
- Protected routes via middleware

### Admin Panel
- Dashboard with KPI stats cards
- User management — search, filter, paginate, upgrade/ban/delete
- Template management — full CRUD with modal
- Analytics — 30-day charts (bar, line, pie) using Recharts

### Backend / API
- Full REST API with proper authentication guards
- ATS scoring algorithm
- PDF/HTML export
- Resume duplication
- Stripe subscription management (checkout, webhooks, portal)
- Admin APIs with role-based access control

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Database | PostgreSQL + Prisma ORM |
| Auth | NextAuth.js v4 |
| Styling | Tailwind CSS |
| Payments | Stripe |
| Charts | Recharts |
| Forms | React Hook Form + Zod |
| State | Zustand + TanStack Query |
| Icons | Lucide React |

---

## ⚙️ Setup

### 1. Clone & Install

```bash
git clone https://github.com/your-org/resume-builder.git
cd resume-builder
npm install
```

### 2. Configure Environment

```bash
cp .env.example .env.local
# Fill in all values in .env.local
```

**Required variables:**
- `DATABASE_URL` — PostgreSQL connection string
- `NEXTAUTH_SECRET` — Random 32-char string
- `NEXTAUTH_URL` — Your app URL (http://localhost:3000 for dev)

**Optional (for full functionality):**
- Google/GitHub OAuth credentials
- Stripe keys and price IDs
- Cloudinary for image uploads
- SMTP for emails

### 3. Setup Database

```bash
npx prisma db push       # Create tables
npx prisma db seed       # Seed 22 templates + admin + demo users
```

### 4. Run Development Server

```bash
npm run dev
# Open http://localhost:3000
```

### 5. Test Login Credentials

| Role | Email | Password |
|------|-------|----------|
| Super Admin | admin@resumebuilder.com | Admin123! |
| Demo User (Pro) | demo@resumebuilder.com | Demo123! |

---

## 📁 Project Structure

```
src/
├── app/
│   ├── page.tsx                          # Homepage
│   ├── auth/
│   │   ├── login/page.tsx               # Login
│   │   └── register/page.tsx            # Registration
│   ├── dashboard/
│   │   ├── page.tsx                     # User dashboard
│   │   └── settings/page.tsx            # Settings
│   ├── builder/[id]/page.tsx            # Resume editor
│   ├── templates/page.tsx               # Template gallery
│   ├── admin/
│   │   ├── dashboard/page.tsx           # Admin home
│   │   ├── users/page.tsx               # User management
│   │   ├── templates/page.tsx           # Template CRUD
│   │   └── analytics/page.tsx           # Analytics charts
│   └── api/
│       ├── auth/                        # NextAuth + register
│       ├── resumes/                     # Resume CRUD + export + ATS
│       ├── stripe/                      # Checkout + webhook + portal
│       ├── admin/                       # Admin user/template APIs
│       └── user/                        # Profile + password
├── components/
│   ├── layout/                          # Navbar, Footer, DashboardShell, AdminShell
│   ├── sections/                        # Homepage sections (8 sections)
│   ├── builder/                         # Builder UI + all section editors
│   ├── dashboard/                       # Dashboard components
│   ├── templates/                       # Template gallery
│   ├── admin/                           # Admin components
│   └── ui/                              # Shared UI (Toaster, etc.)
├── lib/
│   ├── auth.ts                          # NextAuth config
│   ├── prisma.ts                        # DB client
│   └── stripe.ts                        # Stripe helpers
└── types/
    ├── index.ts                         # All TypeScript types
    └── next-auth.d.ts                   # Session type extensions
```

---

## 🔑 Key Routes

| Route | Description | Auth Required |
|-------|-------------|---------------|
| `/` | Landing page | No |
| `/auth/login` | Sign in | No |
| `/auth/register` | Create account | No |
| `/templates` | Template gallery | No |
| `/dashboard` | User dashboard | Yes |
| `/builder/[id]` | Resume editor | Yes |
| `/dashboard/settings` | User settings | Yes |
| `/admin/dashboard` | Admin overview | ADMIN+ |
| `/admin/users` | Manage users | ADMIN+ |
| `/admin/templates` | Manage templates | ADMIN+ |
| `/admin/analytics` | Analytics charts | ADMIN+ |

---

## 💳 Stripe Setup

1. Create a Stripe account at stripe.com
2. Create two products: **Pro Monthly** ($9.95) and **Pro Annual** ($7.95/mo billed annually)
3. Copy the Price IDs into your `.env.local`
4. For webhooks, run `stripe listen --forward-to localhost:3000/api/stripe/webhook`
5. Copy the webhook signing secret to `STRIPE_WEBHOOK_SECRET`

---

## 🚀 Deployment

### Vercel (Recommended)

```bash
npx vercel deploy
# Set environment variables in Vercel dashboard
```

### Docker

```bash
docker build -t resume-builder .
docker run -p 3000:3000 --env-file .env resume-builder
```

---

## 📊 Database Schema

The Prisma schema includes these models:
- **User** — accounts, roles (USER/ADMIN/SUPERADMIN), plans (FREE/PRO/ENTERPRISE)
- **Resume** — content (JSON), template, ATS score, public sharing
- **Template** — name, category, premium flag, downloads, rating
- **CoverLetter** — associated with user and template
- **Download** — tracks all resume exports
- **Subscription** — Stripe subscription data
- **BlogPost** — career advice articles
- **JobPosting** — job board listings

---

## 🤝 Contributing

1. Fork the repo
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit changes: `git commit -m 'Add my feature'`
4. Push: `git push origin feature/my-feature`
5. Open a Pull Request

---

## 📄 License

MIT License — free to use, modify, and distribute.
