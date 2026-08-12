# Resume-Ready Project Summary

## Short version (for a resume bullet list)

**EduFlow CRM — Student Enrollment & Lead Management System** | *React, Node.js, Express, MongoDB, JWT, Chart.js*
- Designed and built a full-stack, role-based CRM (Admin, Sales Manager, Counselor, Student) for EdTech lead-to-enrollment management, covering 7 core modules: lead capture/assignment/qualification, student profiles, counselor dashboards, demo scheduling, admissions & fee tracking, communication logging, and analytics.
- Implemented JWT authentication with role-based access control (RBAC) middleware securing 30+ REST endpoints across 7 Express route groups.
- Modeled a 7-collection MongoDB schema (Users, Leads, Students, Demos, Admissions, Communications, Follow-ups) with Mongoose, including embedded audit trails and indexed queries for dashboard performance.
- Built MongoDB aggregation pipelines to power live analytics: lead source ROI analysis, counselor performance leaderboards, monthly admissions/revenue trends, and sales funnel visualization.
- Developed a responsive React + Tailwind CSS frontend with Chart.js dashboards, role-aware navigation, and a reusable component library (KPI cards, status badges, protected routes).
- Wrote a seed script generating realistic demo data (60+ leads across the full pipeline) plus complete documentation: API reference, ER schema, and cloud deployment guide (MongoDB Atlas + Render + Vercel).

## One-line version
Full-stack EdTech CRM (React/Node/Express/MongoDB) managing the complete student lifecycle — lead capture through enrollment — with JWT-secured role-based dashboards and live conversion/revenue analytics.

## Talking points for interviews

**Problem it solves:** EdTech sales teams lose leads between ad platforms, WhatsApp, spreadsheets, and counselors' memory. EduFlow centralizes the entire funnel — capture → assignment → qualification → demo → admission → enrollment — into one auditable system with real-time KPIs.

**Technical decisions worth discussing:**
- *Why aggregation pipelines over client-side calculation:* conversion rates, funnel counts, and revenue-by-month are computed in MongoDB (`$group`, `$lookup`, `$project`) rather than fetched-and-reduced in the browser, so the dashboard stays fast regardless of dataset size.
- *Role-scoped queries at the controller level:* rather than filtering in the frontend, `getLeads`/`getKPIs`/etc. inject a `{ assignedTo: req.user._id }` filter server-side when the caller is a counselor — so a counselor's API responses can never leak another counselor's pipeline, even if the frontend were compromised.
- *Lead → Student conversion as an explicit, auditable action* (`POST /leads/:id/convert`) rather than an implicit status change, preserving the original lead record and its full contact/communication history while spinning up a first-class Student + Admission record.
- *Fee tracking as a running ledger* (`totalFee - discount - amountPaid = dueAmount`, auto-flips `isFullyPaid` and advances `progress`) instead of a single "paid/unpaid" boolean, to support partial payments and installment plans realistically.

**What I'd add with more time:** automated test suite (Jest/Supertest + RTL), real WhatsApp/Email provider integration (Twilio/SendGrid) instead of logged-only communication records, file upload for admission documents, and a dedicated student self-service portal.
