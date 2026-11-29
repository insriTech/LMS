# 📚 Library Management System

A full-stack web application for managing an institutional library's catalog, physical inventory, circulation, reservations, fines, and members. Built with **React 19 + Vite + Tailwind CSS v4** on the frontend and **Django 4.2 + Django REST Framework** on the backend, with **SQLite** for local development and **PostgreSQL (Supabase)** support for production.

---

## ✨ Key Features

### 🔐 Authentication & Access Control
- **ID-Based Login**: Authenticate using institutional Roll Number (students) or Employee ID (staff/librarians) via a custom user model (`CustomUser`).
- **JWT + HttpOnly Refresh Cookies**: Short-lived access tokens (`30 min`) paired with `HttpOnly` refresh token cookies (`1 day`) and automatic silent token refresh on `401` responses.
- **Role-Based Access Control (RBAC)**: Supports `student`, `staff`, `librarian`, and `superadmin` roles with route-level and API-level permission guards.
- **Self-Service Account Recovery**: Forgot-password and token-verified reset-password flows supporting SMTP or Brevo REST API email delivery.

### 🎓 Student / Member Portal
- **Personal Dashboard**: At-a-glance cards for active loans, books due soon (7-day window), pending fines (in ₹), saved books, notifications, and personalized recommendations.
- **Catalog Discovery**: Search by title/author/ISBN, filter by availability, recommendations, saved books, category, author, publication year, and language, with sorting by newest, author, or popularity.
- **Saved Books & Reviews**: Bookmark books to a saved list (wishlist), reserve directly from saved books, and submit 1–5 star ratings and written reviews.
- **My Loans & Renewals**: Track active and historical loans with timelines, renew eligible loans (+14 days, up to 2 renewals), and view accrued or billed overdue fines.
- **Reservations**: Place holds on books, monitor queue/pickup status (`Pending`, `Ready for Pickup`, `Fulfilled`, `Cancelled`), request a one-time 24-hour pickup extension, or cancel holds.
- **Profile & Settings**: View membership validity, academic details, borrowing history, and manage account security/preferences.

### 🛠️ Staff / Librarian / Admin Portal
- **Analytics Dashboard**: Library-wide KPIs (total inventory with weekly/monthly deltas, borrowed count, available books, overdue count, and fine totals), overdue alerts, recent reservation requests, and activity timeline.
- **Global Lend / Return Desk**: Accessible from any admin view via the sidebar `LEND / RETURN` modal — supports single and multi-book cart issuing, barcode/accession lookup, borrowing quota enforcement (5 books for students, 10 for staff/librarians), and single or batch returning with optional immediate fine collection.
- **Catalog & Physical Inventory**: Full book CRUD, expandable per-copy (`BookCopy`) management with accession numbers/conditions/shelf locations, CSV bulk book upload with automatic taxonomy creation, bulk delete protection for loaned titles, automated book description fetching (Open Library + Google Books fallback), and Category/Publisher/Language management.
- **Circulation Management**: Monitor active, overdue, and returned loans; calculate live overdue fines (`₹10/day`); renew loans; and manually adjust due dates with an audit trail recorded in loan notes and student notifications.
- **Reservation Queue**: Approve pending requests by atomically allocating an available physical copy, fulfill ready reservations directly into 14-day loans, or cancel holds and release locked copies.
- **Fines & Payments**: Unified view of persisted fines and dynamically accrued live overdue fines; collect payments (cash, UPI, bank transfer, credit card) or waive fines with documented reasons.
- **Member Lifecycle Management**: Manage students and faculty with department, batch, status, and fine filters; add/edit members; suspend/reactivate accounts; archive members with clearance checks (blocking unreturned loans or pending fines); batch-archive graduating cohorts; run bulk actions with execution summaries; and safely hard-delete members without circulation history.

---

## 🚀 Technology Stack

### Frontend (`frontend/`)
- **React 19** & **Vite 8** (JavaScript / JSX, ES Modules)
- **React Router v7** — Client-side routing & role-based route guards
- **Tailwind CSS v4** (`@tailwindcss/vite`) — Utility-first styling
- **Axios** — HTTP client with JWT & cookie-refresh interceptors
- **React Hook Form** + **Zod** (`@hookform/resolvers`) — Form state and schema validation
- **React Select** — Searchable and creatable dropdowns
- **Lucide React** & **React Hot Toast** — Icons and toast notifications
- **State & Caching** — React Context API (`AuthContext`, `EntityModalContext`, `WishlistContext`) + custom SWR-style in-memory cache hook (`useApi`)

### Backend (`backend/`)
- **Django 4.2** & **Django REST Framework 3.14**
- **SimpleJWT 5.2** — JWT authentication
- **Django CORS Headers** — Cross-origin credentialed requests
- **SQLite** (development) / **PostgreSQL** via `psycopg2-binary` & `dj-database-url` (production / Supabase pooler)
- **Gunicorn** & **WhiteNoise** — Production WSGI server and static file serving
- **Requests** — Open Library API, Google Books API, and Brevo email API integration
- **Faker** & **python-dotenv** — Deterministic data seeding and environment configuration

---

## 🏗️ Architecture & Directory Structure

```text
library-management-system/
├── backend/
│   ├── config/
│   │   ├── settings/
│   │   │   ├── base.py               # Shared settings, DRF, JWT, CORS
│   │   │   ├── development.py        # Local SQLite, console email, DEBUG=True
│   │   │   ├── production.py         # PostgreSQL/Supabase, WhiteNoise, SMTP, Vercel CORS
│   │   │   └── testing.py            # Fast password hasher, locmem email backend
│   │   ├── urls.py                   # Root URL routing + /api/health/
│   │   ├── wsgi.py / asgi.py         # Server entry points
│   │   └── celery.py                 # Optional Celery stub
│   ├── apps/
│   │   ├── accounts/                 # CustomUser, Membership, Department, Auth, Password Reset, Members
│   │   ├── catalog/                  # Book, Category, Publisher, Language, Wishlist, Review, Search, CSV Upload
│   │   ├── inventory/                # Physical BookCopy tracking
│   │   ├── circulation/              # Loan (single/bulk/renew/adjust) & Reservation workflows
│   │   ├── billing/                  # Fine management + live accrued overdue calculation
│   │   ├── notifications/            # In-app user notifications
│   │   ├── analytics/                # Admin dashboard KPIs and activity aggregations
│   │   └── audit/                    # Audit app scaffold
│   ├── common/                       # Shared permissions (IsStaffOrReadOnly) & helpers
│   ├── ops/                          # Management command: `seed_data`
│   ├── seeding/                      # Modular deterministic seeding engine & validators
│   ├── tests/                        # API & workflow test suite
│   ├── manage.py                     # Django CLI
│   ├── populate_db.py                # Quick sample dataset loader
│   ├── requirements.txt              # Full Python dependencies
│   └── SEEDING.md                    # Detailed guide for `seed_data`
│
├── frontend/
│   ├── src/
│   │   ├── routes/AppRouter.jsx      # Route definitions & role-based redirects
│   │   ├── pages/
│   │   │   ├── auth/                 # Login, SignUp, ForgotPassword, ResetPassword
│   │   │   ├── user/                 # Dashboard, books, MyLoans, MyReservations, MyFines, profile
│   │   │   ├── admin/                # AdminDashboard, ManageBooks, Circulation, Members, Reservations, FinesAndPayments
│   │   │   └── shared/               # Settings (Security/Notifications/Appearance), Help
│   │   ├── components/
│   │   │   ├── layout/               # DashboardLayout, ProtectedRoute, Sidebar, Topbar, dropdowns
│   │   │   ├── common/               # BookDetailsModal, LoanTimeline, ActionConfirmDialog, Skeleton, etc.
│   │   │   ├── user/                 # Catalog, dashboard, and profile UI components
│   │   │   └── admin/                # LendReturnModal, PhysicalCopiesTable, member/fine/reservation drawers & modals
│   │   ├── context/                  # AuthContext, EntityModalContext, WishlistContext
│   │   ├── hook/                     # useApi (5-min TTL cache), useDebounce, useRole
│   │   ├── schemas/formSchemas.js    # Zod validation schemas
│   │   ├── services/                 # httpClient.js (interceptors), api.js (domain endpoints)
│   │   ├── config/                   # constants.js, navigation.js
│   │   └── utils/                    # avatarUtils.js, formatDate.js
│   ├── vite.config.js                # Vite + React + Tailwind v4 config
│   ├── vercel.json                   # SPA rewrite rules for Vercel
│   └── package.json                  # Frontend dependencies & scripts
│
└── README.md
```

---

## 🎯 Quick Start

### Prerequisites
- **Python 3.11+**
- **Node.js 18+** (Node 20+ recommended for Vite 8)
- **Git**

### 1. Backend Setup

```bash
# Clone the repository and enter project root
cd library-management-system

# Create and activate a virtual environment
python -m venv .venv
.venv\Scripts\Activate.ps1       # Windows PowerShell
# source .venv/bin/activate      # macOS / Linux

# Install Python dependencies
python -m pip install --upgrade pip
python -m pip install -r backend/requirements.txt

# Apply database migrations
python backend/manage.py migrate

# (Optional) Create an admin/superuser account
python backend/manage.py createsuperuser

# (Optional) Load sample development data
python backend/populate_db.py
# Or use the deterministic seeder:
# python backend/manage.py seed_data --profile small

# Start the Django development server
python backend/manage.py runserver
```

The backend API will run at `http://127.0.0.1:8000`.

### 2. Frontend Setup

```bash
# In a new terminal, navigate to the frontend directory
cd frontend

# Install dependencies
npm install

# Start the Vite development server
npm run dev
```

The frontend will run at `http://localhost:5173`.

### 3. Access the Application
- **Frontend App**: http://localhost:5173
- **Backend API Base**: http://localhost:8000/api
- **Health Check**: http://localhost:8000/api/health/
- **Django Admin**: http://localhost:8000/admin

---

## ⚙️ Environment Variables

### Backend (`backend/.env` or system environment)

| Variable | Description | Default / Notes |
| --- | --- | --- |
| `DJANGO_SETTINGS_MODULE` | Active settings module | `config.settings` (`development`); use `config.settings.production` in prod |
| `DJANGO_SECRET_KEY` | Django secret key | Insecure dev fallback (required in production) |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated allowed hosts (production) | `localhost` |
| `DATABASE_URL` | PostgreSQL / Supabase connection URI (production) | Uses SQLite in development |
| `FRONTEND_URL` | Frontend origin for CORS and password-reset links | `http://localhost:5173` |
| `STAFF_INVITE_CODE` | Invite code configuration | `"some-secret-code"` |
| `DEFAULT_FROM_EMAIL` | Default sender email address | `"Library Support <noreply@library.local>"` |
| `EMAIL_BACKEND` | Email backend (production) | `django.core.mail.backends.smtp.EmailBackend` |
| `EMAIL_HOST` / `EMAIL_PORT` / `EMAIL_USE_TLS` | SMTP server settings (production) | `smtp.gmail.com` / `587` / `True` |
| `EMAIL_HOST_USER` / `EMAIL_HOST_PASSWORD` | SMTP credentials | `""` |
| `BREVO_API_KEY` | Optional Brevo REST API key for password reset emails | If set, overrides SMTP for reset emails |
| `BREVO_SENDER_EMAIL` / `BREVO_SENDER_NAME` | Brevo sender metadata | Falls back to `EMAIL_HOST_USER` / `"Library Support"` |
| `GOOGLE_BOOKS_API_KEY` | Optional API key for Google Books description fallback | Optional |

### Frontend (`frontend/.env`)

| Variable | Description | Default |
| --- | --- | --- |
| `VITE_API_BASE_URL` | Backend API base URL | `http://localhost:8000/api` |

---

## 🔐 Authentication, Roles & Quotas

1. **Login**: Users submit `user_id` (Roll No. or Employee ID) and `password` to `POST /api/token/`.
2. **Token Handling**:
   - The short-lived `access` JWT (`30 min`) is returned in JSON and stored by the frontend to send as `Authorization: Bearer <token>`.
   - The `refresh_token` (`1 day`) is set as an `HttpOnly`, `SameSite=Lax` cookie (`Secure=True` in production).
   - On `401 Unauthorized`, `httpClient.js` automatically calls `POST /api/token/refresh/` with `withCredentials: true` and retries the request.
3. **Roles & Permissions**:
   - **`student`**: Browse catalog, manage saved books & reviews, view/renew own loans, create/extend/cancel own reservations, view own fines & notifications, edit own profile. Max **5** active loans.
   - **`staff` / `librarian`**: All read features plus catalog/inventory CRUD, CSV bulk upload, issuing/returning/adjusting loans, managing reservations, collecting/waiving fines, managing members, and viewing analytics. Max **10** active loans.
   - **`superadmin`**: Full staff/librarian access plus Django superuser privileges.
   - **Suspended accounts (`is_active = False`)**: Blocked from borrowing, renewing, reserving, wishlisting, and posting reviews.

---

## 🧭 Frontend Routes

| Area | Path | Access |
| --- | --- | --- |
| **Auth** | `/login`, `/register`, `/forgot-password`, `/reset-password` | Public |
| **Member** | `/dashboard`, `/books`, `/my-loans`, `/my-reservations`, `/my-fines` | Authenticated |
| **Shared** | `/profile`, `/settings`, `/help` | Authenticated |
| **Admin / Staff** | `/admin/dashboard`, `/admin/books`, `/admin/circulation`, `/admin/members`, `/admin/reservations`, `/admin/fines` | `staff`, `librarian`, `superadmin` |

---

## 📡 API Reference

All API routes are prefixed with `/api/`.

### System
| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/api/health/` | Public | Service health check (`{"status": "ok"}`) |

### Authentication & Password Recovery
| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/token/` | Public | Login with `user_id` & `password`; returns access JWT + sets refresh cookie |
| `POST` | `/api/token/refresh/` | Public | Refresh access token using `refresh_token` cookie |
| `POST` | `/api/logout/` | Public | Clear `refresh_token` cookie |
| `POST` | `/api/register/` | Public | Student self-registration |
| `POST` | `/api/staff/create/` | Staff/Superuser | Create a staff account |
| `POST` | `/api/forgot-password/` | Public | Request a password reset email link |
| `GET` | `/api/reset-password/verify/` | Public | Verify `?uid=&token=` reset link validity |
| `POST` | `/api/reset-password/` | Public | Complete password reset |

### User Context, Profile, Departments & Members
| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/api/me/` | Authenticated | Current user info & membership validity |
| `PUT` | `/api/me/password/` | Authenticated | Change current user's password |
| `GET` | `/api/me/dashboard/` | Authenticated | Personal student/member dashboard stats |
| `GET, PUT, PATCH` | `/api/profile/` | Authenticated | View or update current user's profile |
| `GET, POST` | `/api/departments/` | Public | List or create institutional departments |
| `GET` | `/api/members/` | Authenticated | List members with annotated borrowing/fine/reservation stats |
| `GET, PUT, PATCH` | `/api/members/{id}/` | Staff+ | Retrieve or update a member |
| `POST` | `/api/members/{id}/toggle-status/` | Staff+ | Suspend or reactivate a member |
| `POST` | `/api/members/{id}/archive/` | Staff+ | Archive (with clearance checks) or restore a member |
| `DELETE` | `/api/members/{id}/delete/` | Staff+ | Permanently delete a member with zero circulation history |
| `POST` | `/api/members/batch-archive/` | Staff+ | Batch-archive a graduating student cohort with defaulter reporting |
| `POST` | `/api/members/bulk-action/` | Staff+ | Bulk `suspend`, `activate`, `archive`, `restore`, or `delete` |

### Catalog, Taxonomy & Search
| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET, POST` | `/api/books/` | Read: All / Write: Staff+ | List/filter/sort books (`search`, `filter`, `category`, `author`, `year`, `language`, `sort`) or create a book |
| `GET, PUT, PATCH, DELETE` | `/api/books/{id}/` | Read: All / Write: Staff+ | Retrieve, update, or delete a book |
| `GET` | `/api/books/recommendations/` | Authenticated | Personalized book recommendations |
| `POST` | `/api/books/bulk-upload/` | Staff+ | Multipart CSV upload for books & physical copies |
| `POST` | `/api/books/bulk-delete/` | Staff+ | Bulk delete books (protects titles with active loans) |
| `GET, POST, PUT, PATCH, DELETE` | `/api/categories/`, `/api/publishers/`, `/api/languages/` | Read: All / Write: Staff+ | Taxonomy CRUD |
| `GET, POST, PUT, PATCH, DELETE` | `/api/wishlist/` | Authenticated | Manage current user's saved books |
| `GET, POST, PUT, PATCH, DELETE` | `/api/reviews/` | Read: All / Write: Auth (Owner edit) | Book ratings (1–5) & reviews (`?book=`, `?user=`) |
| `GET` | `/api/search/?q=` | Authenticated | Global search across books (and members for Staff+) |

### Inventory
| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET, POST` | `/api/copies/` | Read: All (avail only for students) / Write: Staff+ | List/filter physical copies (`?book=`, `?accession_number=`) or add copy |
| `GET, PUT, PATCH, DELETE` | `/api/copies/{id}/` | Read: All / Write: Staff+ | Manage individual physical copies |

### Circulation (Loans & Reservations)
| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET, POST` | `/api/loans/` | Read: Own or Staff+ / Write: Staff+ | List loans (`?user_id=`) or issue a single loan |
| `GET, PUT, PATCH, DELETE` | `/api/loans/{id}/` | Read: Own or Staff+ / Write: Staff+ | Retrieve or modify a loan |
| `GET` | `/api/loans/{id}/calculate_fine/` | Authenticated | Preview overdue days & accrued fine (`₹10/day`) |
| `POST` | `/api/loans/{id}/return_loan/` | Staff+ | Return a copy, generate overdue fine, optionally mark paid immediately |
| `POST` | `/api/loans/{id}/renew/` | Owner or Staff+ | Renew active loan (+14 days; max 2 renewals; checks fines/holds) |
| `POST` | `/api/loans/{id}/adjust_due_date/` | Staff+ | Override loan due date with audit note and notification |
| `POST` | `/api/loans/bulk_issue/` | Staff+ | Atomically issue multiple copies with role quota enforcement |
| `POST` | `/api/loans/bulk_return/` | Staff+ | Atomically return multiple loans with combined fine handling |
| `GET, POST, PUT, PATCH, DELETE` | `/api/reservations/` | Authenticated (Own or Staff+) | Create/view/approve/cancel reservations |
| `POST` | `/api/reservations/{id}/fulfill/` | Authenticated | Convert a `ready` reservation into an active 14-day loan |
| `POST` | `/api/reservations/{id}/extend_pickup/` | Authenticated | Extend pickup window by 24 hours (once per reservation) |

### Billing, Notifications & Analytics
| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET, POST, PUT, PATCH, DELETE` | `/api/fines/` | Read: Own or Staff+ / Write: Staff+ | List persisted + live accrued overdue fines; pay or waive fines |
| `GET, POST, PUT, PATCH, DELETE` | `/api/notifications/` | Authenticated | List current user's unread notifications |
| `POST` | `/api/notifications/{id}/mark_read/` | Authenticated | Mark a notification as read |
| `GET` | `/api/analytics/dashboard-stats/` | Authenticated | Library-wide inventory, loan, overdue, fine, and activity KPIs |

---

## 💾 Database Models Overview

| App | Models | Key Highlights |
| --- | --- | --- |
| `accounts` | `CustomUser`, `Membership`, `Department` | `user_id` as `USERNAME_FIELD`, roles, academic metadata, archival fields, 1:1 membership validity |
| `catalog` | `Book`, `Category`, `Publisher`, `Language`, `Wishlist`, `Review` | Unique ISBN, auto-fetched descriptions, unique `(user, book)` wishlists & reviews |
| `inventory` | `BookCopy` | Unique `accession_number`, status (`available`, `loaned`, `reserved`, `maintenance`, `damaged`, `lost`), condition, shelf location |
| `circulation` | `Loan`, `Reservation` | Copy-level borrowing with renewal count & notes; reservations with `allocated_copy` locking & pickup extension |
| `billing` | `Fine` | 1:1 with `Loan`, `pending`/`paid`/`waived` statuses, payment method, waive reason |
| `notifications` | `Notification` | Typed in-app notifications (`book_issued`, `book_returned`, `book_overdue`, `fine_created`, `fine_paid`, `reservation_ready`, `reservation_cancelled`) |

---

## 🌱 Data Seeding & Management Commands

- **Quick Sample Dataset** (22 books, 10 users including students/librarians/staff with password `password123`, loans, reservations, fines, and notifications):
  ```bash
  python backend/populate_db.py
  ```
- **Deterministic Seeding Engine** (supports `--profile small|medium|large`, `--seed`, `--reset`, `--dry-run`; see [backend/SEEDING.md](backend/SEEDING.md) for full documentation):
  ```bash
  python backend/manage.py seed_data --profile small
  ```
- **Backfill Missing Book Descriptions** (fetches from Open Library with Google Books fallback):
  ```bash
  python backend/manage.py fetch_descriptions
  ```

---

## 🧪 Testing & Linting

### Backend Tests
Run the Django/DRF test suite using the dedicated testing settings module:

```bash
cd backend
python manage.py test --settings=config.settings.testing
```

Or run targeted test modules:

```bash
python manage.py test tests.test_dashboard_stats tests.test_password_reset apps.catalog.tests --settings=config.settings.testing
```

### Frontend Scripts
```bash
cd frontend
npm run lint       # Run ESLint across src/
npm run build      # Create production bundle in dist/
npm run preview    # Preview production build locally
```

---

## 🚢 Deployment

- **Backend**: Configured in `backend/config/settings/production.py` for WSGI deployment with **Gunicorn**, **WhiteNoise** static file serving, and **PostgreSQL / Supabase** (`DATABASE_URL` with connection pooling via `dj-database-url`). Set `DJANGO_SETTINGS_MODULE=config.settings.production` and provide `DJANGO_SECRET_KEY`, `DATABASE_URL`, `DJANGO_ALLOWED_HOSTS`, `FRONTEND_URL`, and email/Brevo variables.
- **Frontend**: Includes `frontend/vercel.json` for SPA client-side routing on **Vercel**. Set `VITE_API_BASE_URL` to your deployed backend `/api` URL.

---

## 🚨 Troubleshooting

- **Port 8000 already in use**:
  ```powershell
  netstat -ano | findstr :8000
  taskkill /PID <PID> /F
  ```
- **Reset local SQLite database**:
  ```bash
  rm backend/db.sqlite3
  python backend/manage.py migrate
  python backend/manage.py createsuperuser
  ```
- **CORS / Auth cookie issues locally**:
  - Ensure the frontend runs on an allowed origin (e.g., `http://localhost:5173`) and `VITE_API_BASE_URL` matches your backend URL.
  - Clear `localStorage` and browser cookies if switching between local and deployed backends.

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes with clear messages
4. Push to your branch and open a Pull Request

---

## 📝 License

This project is open source and available under the **MIT License**.

## 👤 Author

**Afzal Hussain** — GitHub: [@afzalhussain031](https://github.com/afzalhussain031)
