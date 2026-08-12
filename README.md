# EduFlow CRM — Student Enrollment & Lead Management System

A production-style CRM for educational institutions and EdTech companies to manage student inquiries, counselor activity, admissions, follow-ups, and lead-to-enrollment conversion.

**Stack:** React.js (Vite) + Tailwind CSS + Chart.js · Node.js + Express.js · MongoDB (Mongoose) · JWT Authentication

---

## 1. Overview

| | |
|---|---|
| **Product** | EduFlow CRM |
| **Users** | Admin, Admission Counselor, Sales Manager, Student |
| **Core value** | Turn scattered inquiries into a trackable, measurable admissions pipeline |

### Roles & permissions

| Role | Can do |
|---|---|
| **Admin** | Full access — users, leads, students, demos, admissions, reports, deletion rights |
| **Sales Manager** | Assign leads to counselors, view all reports, confirm enrollments, manage demos/admissions |
| **Admission Counselor** | Work only their assigned leads, log calls/notes, schedule demos, manage their students' admission workflow, see personal dashboard (today's follow-ups, targets) |
| **Student** | View their own profile/dashboard (extend `studentController` for self-service profile & document upload as needed) |

---

## 2. Core Modules

1. **Lead Management** — capture (manual or via public API), assignment, qualification (Unqualified/Qualified/Hot/Warm/Cold), status pipeline, source tracking, notes/call history, conversion to Student.
2. **Student Management** — profile, academic details, preferred course, contact info, admission history log.
3. **Counselor Dashboard** — assigned leads count, today's follow-ups, today's demo sessions, pending callbacks, conversions today (targets stored on the User model as `dailyTarget`).
4. **Demo Management** — scheduling, trainer assignment, mode (Online/Offline), attendance marking, structured feedback (rating, interest level, comments).
5. **Admission Workflow** — per-document verification status, fee ledger (total/discount/paid/due + installments), stepped `progress` field (Document Verification → Fee Payment → Enrollment Confirmed → Completed).
6. **Communication Hub** — call logs, email history, WhatsApp/SMS reminders (all modeled as `Communication` records with type/outcome), and a follow-up scheduler (`FollowUp` model) independent of communication history.
7. **Reports & Analytics** — daily leads trend, monthly admissions trend, lead conversion rate, counselor performance leaderboard, revenue by month, lead source analysis, sales funnel visualization — all served via MongoDB aggregation pipelines.

### Dashboard KPIs
Total Leads · Qualified Leads · Demo Bookings · Admissions · Conversion Rate · Revenue · Pending Follow-ups — all computed live from `GET /api/dashboard/kpis` (role-scoped: counselors see only their own numbers).

---

## 3. Project Structure

```
eduflow-crm/
├── backend/
│   ├── config/db.js                 # Mongo connection
│   ├── models/                      # User, Lead, Student, Demo, Admission, Communication, FollowUp
│   ├── middleware/                  # auth (JWT verify), authorize (RBAC), errorHandler
│   ├── controllers/                 # business logic per module
│   ├── routes/                      # REST endpoints
│   ├── seed/seedData.js             # demo data generator (60 leads, students, demos, admissions)
│   ├── server.js                    # app entrypoint
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── pages/                   # Login, Dashboard, Leads, Students, Demos, Admissions, Communication, Reports
│   │   ├── components/              # KPICard, StatusBadge, ProtectedRoute
│   │   ├── layouts/DashboardLayout.jsx  # role-aware sidebar
│   │   ├── context/AuthContext.jsx  # JWT session state
│   │   └── services/api.js          # axios instance w/ interceptors
│   └── vite.config.js               # dev proxy → backend :5000
├── database-schema.md
├── DEPLOYMENT.md
└── RESUME_SUMMARY.md
```

---

## 4. Database Schema (summary — see `database-schema.md` for full ER description)

- **User** `{ name, email, password(hashed), role[admin|counselor|sales_manager|student], dailyTarget, isActive }`
- **Lead** `{ name, phone, email, source, interestedCourse, status, qualification, assignedTo→User, notes[], expectedRevenue, isConverted, convertedStudent→Student }`
- **Student** `{ lead→Lead, name, contact, academicDetails{}, preferredCourse, counselor→User, admissionStatus, admissionHistory[] }`
- **Demo** `{ lead→Lead, course, trainer→User, scheduledAt, mode, status, attendance, feedback{} }`
- **Admission** `{ student→Student, documents[], fee{total,discount,paid,due,installments[]}, progress, isFullyPaid }`
- **Communication** `{ lead→Lead, type[Call|Email|WhatsApp|SMS|Meeting], performedBy→User, summary, outcome }`
- **FollowUp** `{ lead→Lead, assignedTo→User, type, scheduledAt, status }`

---

## 5. REST API Reference

All routes are prefixed `/api` and (except auth) require `Authorization: Bearer <token>`.

### Auth
| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Create a user |
| POST | `/auth/login` | Login, returns JWT |
| GET | `/auth/me` | Current user profile |

### Leads
| Method | Endpoint | Description |
|---|---|---|
| GET | `/leads?status=&source=&search=&page=` | List/filter leads (role-scoped) |
| POST | `/leads` | Capture a new lead |
| GET | `/leads/:id` | Lead detail |
| PUT | `/leads/:id` | Update status/qualification/details |
| PUT | `/leads/:id/assign` | Assign to counselor (manager/admin) |
| POST | `/leads/:id/notes` | Add a note/call summary |
| POST | `/leads/:id/convert` | Convert lead → Student record |
| DELETE | `/leads/:id` | Delete (manager/admin) |

### Students
`GET/POST /students`, `GET/PUT/DELETE /students/:id`

### Demos
`GET/POST /demos`, `PUT /demos/:id`, `POST /demos/:id/feedback`, `DELETE /demos/:id`

### Admissions
`GET/POST /admissions`, `GET /admissions/:id`, `PUT /admissions/:id/document`, `PUT /admissions/:id/fee`, `PUT /admissions/:id/confirm`

### Communication
`GET/POST /communications`, `GET/POST /communications/follow-ups`, `PUT /communications/follow-ups/:id`

### Dashboard & Reports
`GET /dashboard/kpis`, `/dashboard/counselor`, `/dashboard/funnel`, `/dashboard/reports/lead-source`, `/dashboard/reports/counselor-performance`, `/dashboard/reports/monthly-admissions`, `/dashboard/reports/daily-leads`, `/dashboard/reports/revenue`

---

## 6. Running Locally

### Prerequisites
- Node.js 18+
- MongoDB running locally or an Atlas connection string

### Backend
```bash
cd backend
npm install
cp .env.example .env      # fill in MONGO_URI and JWT_SECRET
npm run seed               # populates demo data + prints login credentials
npm run dev                 # starts on http://localhost:5000
```

### Frontend
```bash
cd frontend
npm install
npm run dev                 # starts on http://localhost:5173, proxies /api to :5000
```

### Demo logins (after `npm run seed`)
| Role | Email | Password |
|---|---|---|
| Admin | admin@eduflow.com | Password@123 |
| Sales Manager | manager@eduflow.com | Password@123 |
| Counselor | priya@eduflow.com | Password@123 |
| Counselor | karan@eduflow.com | Password@123 |
| Student | student@eduflow.com | Password@123 |

---

## 7. Security Notes

- Passwords hashed with bcrypt (10 salt rounds).
- JWT-based stateless auth, `helmet` for HTTP headers, CORS restricted to `CLIENT_URL`.
- Role-based route guards (`authorize(...)` middleware) on every mutating endpoint.
- **Before production:** move staff-account creation behind an admin-only protected route (currently `/auth/register` is open for demo convenience), add rate limiting, input sanitization/validation on all POST/PUT bodies, and refresh-token rotation.

## 8. Known Limitations / Next Steps

This is a complete, working MVP-grade implementation of every module in the spec — not a fully hardened enterprise product. Documented gaps for future iterations:
- No file upload yet for admission documents (currently status-only records — wire up S3/Cloudinary).
- No real WhatsApp/Email/SMS provider integration (Communication records are logged, not sent — plug in Twilio/WhatsApp Business API/SendGrid).
- No automated tests included — add Jest/Supertest for API and React Testing Library for UI.
- Pagination is implemented on Leads/Students list APIs but not yet wired into the frontend UI (loads first page only).
- Student self-service portal is scaffolded at the role level but needs its own set of profile/document pages.
