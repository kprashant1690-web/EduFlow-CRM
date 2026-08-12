# EduFlow CRM — Database Schema (MongoDB / Mongoose)

## Entity Relationship Overview

```
User (1) ───assignedTo──── (M) Lead
User (1) ───counselor────── (M) Student
User (1) ───trainer──────── (M) Demo
User (1) ───performedBy──── (M) Communication
User (1) ───assignedTo──── (M) FollowUp

Lead (1) ──────────────────── (1) Student   [conversion]
Lead (1) ───lead───────────── (M) Demo
Lead (1) ───lead───────────── (M) Communication
Lead (1) ───lead───────────── (M) FollowUp

Student (1) ───student─────── (1) Admission
```

## Collections

### `users`
| Field | Type | Notes |
|---|---|---|
| name | String | required |
| email | String | required, unique |
| password | String | bcrypt-hashed, `select:false` |
| phone | String | |
| role | Enum | admin \| counselor \| sales_manager \| student |
| dailyTarget | Number | counselor daily conversion target |
| isActive | Boolean | soft-disable accounts |

### `leads`
| Field | Type | Notes |
|---|---|---|
| name, email, phone | String | |
| source | Enum | Website, Facebook Ads, Google Ads, Referral, Walk-in, Instagram, Event, Cold Call, Other |
| interestedCourse | String | |
| status | Enum | New → Contacted → Qualified → Demo Scheduled → Demo Completed → Admission in Progress → Enrolled (or Lost / Not Interested) |
| qualification | Enum | Unqualified, Qualified, Hot, Warm, Cold |
| assignedTo / assignedBy | ObjectId → User | |
| notes | [{ text, addedBy, createdAt }] | embedded activity notes |
| expectedRevenue | Number | |
| isConverted / convertedStudent | Boolean / ObjectId → Student | |
| lastContactedAt / nextFollowUpAt | Date | |

Indexes: `status`, `assignedTo`, `source`, `createdAt`.

### `students`
| Field | Type | Notes |
|---|---|---|
| lead | ObjectId → Lead | origin lead |
| name, email, phone, dob, address{} | | |
| academicDetails | { highestQualification, institution, yearOfPassing, percentage } | |
| preferredCourse | String | |
| counselor | ObjectId → User | |
| admissionStatus | Enum | Inquiry, Document Pending, Document Verified, Fee Pending, Enrolled, Dropped |
| admissionHistory | [{ action, remarks, performedBy, date }] | audit trail |

### `demos`
| Field | Type | Notes |
|---|---|---|
| lead | ObjectId → Lead | required |
| course, trainer, scheduledBy | | |
| scheduledAt | Date | required |
| mode | Enum | Online, Offline |
| status | Enum | Scheduled, Completed, No Show, Cancelled, Rescheduled |
| attendance | Enum | Pending, Present, Absent |
| feedback | { rating(1-5), comments, interestLevel, submittedAt } | |

### `admissions`
| Field | Type | Notes |
|---|---|---|
| student | ObjectId → Student | required |
| course, counselor | | |
| documents | [{ name, status, remarks, verifiedBy, verifiedAt }] | status: Pending/Submitted/Verified/Rejected |
| fee | { totalFee, discount, amountPaid, dueAmount, installments[] } | |
| progress | Enum | Document Verification → Fee Payment → Enrollment Confirmed → Completed |
| isFullyPaid | Boolean | auto-set when dueAmount hits 0 |
| enrollmentConfirmedAt | Date | |

### `communications`
| Field | Type | Notes |
|---|---|---|
| lead, performedBy | ObjectId | |
| type | Enum | Call, Email, WhatsApp, SMS, Meeting |
| direction | Enum | Outbound, Inbound |
| subject, summary | String | |
| callDuration | Number | seconds |
| outcome | Enum | Connected, Not Answered, Busy, Switched Off, Interested, Not Interested, Callback Requested, Sent |

### `followups`
| Field | Type | Notes |
|---|---|---|
| lead, assignedTo | ObjectId | required |
| type | Enum | Call, Email, WhatsApp, Meeting, Demo Reminder |
| scheduledAt | Date | required |
| status | Enum | Pending, Completed, Missed, Rescheduled |
| remarks, completedAt | | |

Index: `{ assignedTo: 1, status: 1, scheduledAt: 1 }` — powers the counselor dashboard's "today's follow-ups" query efficiently.
