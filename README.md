# FixMate — UI/UX Design Prompts

**Course**: Human Computer Interaction  
**University**: Adama Science and Technology University  
**Department**: Software Engineering  
**Section**: 2  
**Submitted to**: Mr. Daniel Ts  

---

## Project Overview

FixMate is a mobile and web-based platform designed to connect urban households in Adama City, Ethiopia with verified home-service professionals (electricians, plumbers, painters, dish/satellite installers, etc.). This repository contains detailed UI/UX design prompts for each page of the platform, intended to be used with AI-powered design tools.

## How to Use These Prompts

1. **Start with the Master Context** (`prompts/00_MASTER_CONTEXT.md`) — read this first to give the AI designer full context about the platform, design principles, color palette, typography, and user personas.
2. **Then use individual page prompts** — each file in the `prompts/` folder contains a self-contained, descriptive prompt for one page or flow of the platform.
3. **Feed prompts to your AI design tool** — copy the master context + the individual page prompt into your UI/UX AI tool (e.g., Figma AI, Galileo AI, Uizard, etc.).

---

## Page Distribution by Team Member

### Eliyas Siyum (UGR/25385/14)
**Pages: 8 pages** — Customer onboarding + Admin verification & management

| # | Page | Portal | File |
|---|---|---|---|
| 01 | Splash / Onboarding Screen | Customer App | `prompts/01_splash_onboarding.md` |
| 02 | Login / Registration (Phone + OTP) | Customer App | `prompts/02_login_registration.md` |
| 03 | Customer Home / Dashboard | Customer App | `prompts/03_customer_home_dashboard.md` |
| 04 | Service Category Listing | Customer App | `prompts/04_service_category_listing.md` |
| 28 | Worker Verification Queue | Admin Dashboard | `prompts/28_worker_verification_queue.md` |
| 29 | User Management | Admin Dashboard | `prompts/29_user_management.md` |
| 30 | Booking Management / Dispute Resolution | Admin Dashboard | `prompts/30_booking_management_disputes.md` |

---

### Chera Mihiretu (UGR/25474/14)
**Pages: 7 pages** — Core customer flow (discovery → booking) + Admin analytics

| # | Page | Portal | File |
|---|---|---|---|
| 05 | Worker Listing (filtered by category) | Customer App | `prompts/05_worker_listing.md` |
| 06 | Worker Profile Detail | Customer App | `prompts/06_worker_profile_detail.md` |
| 07 | Booking Flow (multi-step) | Customer App | `prompts/07_booking_flow.md` |
| 08 | Booking Confirmation & Receipt | Customer App | `prompts/08_booking_confirmation_receipt.md` |
| 31 | Platform Analytics & Reports | Admin Dashboard | `prompts/31_platform_analytics_reports.md` |
| 32 | Content Management (Categories, Pricing) | Admin Dashboard | `prompts/32_content_management.md` |
| 33 | System Settings & Configuration | Admin Dashboard | `prompts/33_system_settings.md` |

---

### Nahom Sisay (UGR/25322/14)
**Pages: 6 pages** — Customer post-booking experience (tracking, reviews, profile)

| # | Page | Portal | File |
|---|---|---|---|
| 09 | Active Bookings / Order Tracking | Customer App | `prompts/09_active_bookings_tracking.md` |
| 10 | Rating & Review Submission | Customer App | `prompts/10_rating_review.md` |
| 11 | Customer Profile / Settings | Customer App | `prompts/11_customer_profile_settings.md` |
| 12 | Booking History | Customer App | `prompts/12_booking_history.md` |
| 13 | Notifications Center | Customer App | `prompts/13_notifications_center.md` |
| 14 | Help & Support / FAQ | Customer App | `prompts/14_help_support_faq.md` |

---

### Biruh Alemayehu
**Pages: 7 pages** — Service Professional app (core professional flow)

| # | Page | Portal | File |
|---|---|---|---|
| 15 | Professional Onboarding / Registration | Professional App | `prompts/15_professional_onboarding.md` |
| 16 | Professional Dashboard (Home) | Professional App | `prompts/16_professional_dashboard.md` |
| 17 | Job Requests / Incoming Orders | Professional App | `prompts/17_job_requests.md` |
| 18 | Job Detail & Accept/Decline | Professional App | `prompts/18_job_detail_accept_decline.md` |
| 19 | Active Job View (in-progress) | Professional App | `prompts/19_active_job_view.md` |
| 20 | Earnings & Payment History | Professional App | `prompts/20_earnings_payment_history.md` |
| 21 | Professional Profile Management | Professional App | `prompts/21_professional_profile_management.md` |

---

### Siham Kasim
**Pages: 6 pages** — Professional secondary pages + Admin dashboard & login

| # | Page | Portal | File |
|---|---|---|---|
| 22 | Schedule / Availability Management | Professional App | `prompts/22_schedule_availability.md` |
| 23 | Reviews & Ratings Received | Professional App | `prompts/23_reviews_ratings_received.md` |
| 24 | Professional Notifications | Professional App | `prompts/24_professional_notifications.md` |
| 25 | Professional Help & Support | Professional App | `prompts/25_professional_help_support.md` |
| 26 | Admin Login | Admin Dashboard | `prompts/26_admin_login.md` |
| 27 | Admin Dashboard / Analytics Overview | Admin Dashboard | `prompts/27_admin_dashboard_analytics.md` |

---

## Distribution Summary

| Team Member | Customer App | Professional App | Admin Dashboard | Total |
|---|---|---|---|---|
| **Eliyas Siyum** | 4 pages | — | 3 pages | **7 pages** |
| **Chera Mihiretu** | 4 pages | — | 3 pages | **7 pages** |
| **Nahom Sisay** | 6 pages | — | — | **6 pages** |
| **Biruh Alemayehu** | — | 7 pages | — | **7 pages** |
| **Siham Kasim** | — | 4 pages | 2 pages | **6 pages** |
| **TOTAL** | **14 pages** | **11 pages** | **8 pages** | **33 pages** |

---

## File Structure

```
hci/
├── README.md                              ← This file (distribution & overview)
└── prompts/
    ├── 00_MASTER_CONTEXT.md               ← Read this first! Global design context
    ├── 01_splash_onboarding.md            ← Eliyas
    ├── 02_login_registration.md           ← Eliyas
    ├── 03_customer_home_dashboard.md      ← Eliyas
    ├── 04_service_category_listing.md     ← Eliyas
    ├── 05_worker_listing.md               ← Chera
    ├── 06_worker_profile_detail.md        ← Chera
    ├── 07_booking_flow.md                 ← Chera
    ├── 08_booking_confirmation_receipt.md  ← Chera
    ├── 09_active_bookings_tracking.md     ← Nahom
    ├── 10_rating_review.md                ← Nahom
    ├── 11_customer_profile_settings.md    ← Nahom
    ├── 12_booking_history.md              ← Nahom
    ├── 13_notifications_center.md         ← Nahom
    ├── 14_help_support_faq.md             ← Nahom
    ├── 15_professional_onboarding.md      ← Biruh
    ├── 16_professional_dashboard.md       ← Biruh
    ├── 17_job_requests.md                 ← Biruh
    ├── 18_job_detail_accept_decline.md    ← Biruh
    ├── 19_active_job_view.md              ← Biruh
    ├── 20_earnings_payment_history.md     ← Biruh
    ├── 21_professional_profile_management.md ← Biruh
    ├── 22_schedule_availability.md        ← Siham
    ├── 23_reviews_ratings_received.md     ← Siham
    ├── 24_professional_notifications.md   ← Siham
    ├── 25_professional_help_support.md    ← Siham
    ├── 26_admin_login.md                  ← Siham
    ├── 27_admin_dashboard_analytics.md    ← Siham
    ├── 28_worker_verification_queue.md    ← Eliyas
    ├── 29_user_management.md              ← Eliyas
    ├── 30_booking_management_disputes.md  ← Eliyas
    ├── 31_platform_analytics_reports.md   ← Chera
    ├── 32_content_management.md           ← Chera
    └── 33_system_settings.md              ← Chera
```

---

## Design Tools Recommended

- **Figma** (with AI plugins like Galileo AI, Magician, or Musho)
- **Uizard** (AI-powered rapid prototyping)
- **Framer** (for interactive prototypes)
- **V0 by Vercel** (for web component generation)

## Color Palette Quick Reference

| Color | Hex | Usage |
|---|---|---|
| Deep Teal | `#0D7377` | Primary — trust, professionalism |
| Warm Amber | `#F5A623` | Secondary — CTAs, energy |
| Soft Green | `#4CAF50` | Accent — verification, success |
| Off-white | `#FAFAFA` | Light mode background |
| Dark Charcoal | `#1E1E1E` | Dark mode background |
| Error Red | `#E53935` | Errors, cancellations |
