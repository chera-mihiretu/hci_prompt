# FixMate — Master Context Prompt for UI/UX Designer AI

## Overview

You are designing the complete UI/UX for **FixMate**, a mobile and web-based platform that connects urban households in **Adama City, Ethiopia** with verified, informal service workers — electricians, plumbers, painters, satellite/dish installers, and other home-maintenance professionals.

## Problem Statement

In Adama City (and many Ethiopian urban centers), households rely on **roadside advertisements, word-of-mouth, and handwritten phone numbers on walls** to find service workers. This system is:

- **Unreliable**: No way to verify a worker's skills, identity, or past performance.
- **Opaque pricing**: Customers have no baseline to judge fair rates.
- **Unstructured**: No scheduling, no receipts, no accountability after the job.
- **Exclusionary**: Less tech-savvy users (older adults, non-smartphone users) are left out.

FixMate replaces this with a **verified, transparent, trust-centered digital ecosystem**.

## Core Value Propositions

1. **Worker Verification** — Every professional on the platform is identity-verified and skill-assessed by FixMate admins before being listed.
2. **Transparent Pricing** — Upfront price estimates tied to specific service categories, eliminating negotiation anxiety.
3. **Structured Booking** — Calendar-based scheduling with confirmation, reminders, and status tracking.
4. **Reputation System** — Post-service ratings and reviews build a public track record for professionals.
5. **Inclusive Access** — A call-center fallback ensures non-digital users can still access the platform.

## Three User Personas (Actors)

### 1. Customer (Primary User)
- Urban householder or small business owner in Adama City.
- Age range: 20–60 years old; varied digital literacy.
- Goals: Find a trustworthy worker quickly, get a fair price, schedule at a convenient time, and feel safe inviting someone into their home.
- Pain points: Fear of scams, no way to compare workers, language barriers (Amharic primary, some Oromiffa and English).

### 2. Service Professional
- Skilled tradespeople: electricians, plumbers, painters, dish/satellite installers, general handyworkers.
- Age range: 18–50; moderate-to-low digital literacy.
- Goals: Get consistent job leads, build a professional reputation, manage their schedule, and receive fair payment.
- Pain points: Irregular work, no professional identity, undercut by unverified competitors.

### 3. Administrator
- FixMate staff responsible for platform integrity.
- Goals: Verify worker credentials, manage user accounts, monitor platform analytics (bookings, disputes, ratings), and ensure trust and safety.

## Functional Requirements (for page design reference)

1. **User Authentication** — Secure login/registration for customers and professionals (phone-number-first, OTP-based for Ethiopian market).
2. **Service Discovery** — Searchable, categorized interface for home repair types (Electrical, Plumbing, Painting, Dish Installation, General Maintenance).
3. **Worker Profiles** — Verified identity badge, skill sets, portfolio photos, ratings, reviews, and availability calendar.
4. **Smart Booking System** — Service selection → worker selection → date/time picker → price estimate → confirmation flow.
5. **Rating & Feedback Loop** — Post-service rating (1–5 stars), written review, and optional photo upload of completed work.

## Design Principles

- **Trust First**: Every element should reinforce credibility — verification badges, real photos, transparent pricing, visible ratings.
- **Low Cognitive Load**: Minimal text, large touch targets, icon-heavy navigation. Assume some users have limited digital experience.
- **Bilingual Ready**: Design layouts that accommodate both **Amharic (primary)** and **English** text without breaking. Amharic script (Ge'ez) is wider than Latin — plan for 30–40% more horizontal space.
- **Mobile First**: 80%+ of Ethiopian internet users are mobile-only. Design for small screens (360×800 baseline) first, then adapt for web.
- **Accessibility**: High contrast ratios, large font sizes (minimum 14sp body), clear iconography, haptic/visual feedback on actions.
- **Ethiopian Context**: Use familiar color palettes (greens, golds, warm tones). Avoid culturally insensitive imagery. Consider telecom context (Ethio Telecom, Telebirr payment integration).

## Visual Identity Guidelines

- **Primary Color**: Deep Teal (#0D7377) — trust, professionalism.
- **Secondary Color**: Warm Amber (#F5A623) — energy, approachability.
- **Accent Color**: Soft Green (#4CAF50) — verification, success states.
- **Background**: Off-white (#FAFAFA) for light mode, Dark Charcoal (#1E1E1E) for dark mode.
- **Typography**: Use a geometric sans-serif (e.g., Inter, Poppins) for Latin; Noto Sans Ethiopic for Amharic.
- **Iconography**: Rounded, filled icons (Material Design style). Use custom icons for Ethiopian-specific services.
- **Illustration Style**: Flat, warm, inclusive illustrations featuring diverse Ethiopian people in home/work settings.

## Platform Architecture (Pages to Design)

The platform has **three portals**: Customer App, Service Professional App, and Admin Dashboard.

### Customer App Pages
1. Splash / Onboarding Screen
2. Login / Registration (Phone + OTP)
3. Home / Dashboard
4. Service Category Listing
5. Worker Listing (filtered by category)
6. Worker Profile Detail
7. Booking Flow (multi-step)
8. Booking Confirmation & Receipt
9. Active Bookings / Order Tracking
10. Rating & Review Submission
11. Customer Profile / Settings
12. Booking History
13. Notifications Center
14. Help & Support / FAQ

### Service Professional App Pages
15. Professional Onboarding / Registration
16. Professional Dashboard (Home)
17. Job Requests / Incoming Orders
18. Job Detail & Accept/Decline
19. Active Job View (in-progress)
20. Earnings & Payment History
21. Professional Profile Management
22. Schedule / Availability Management
23. Reviews & Ratings Received
24. Professional Notifications
25. Professional Help & Support

### Admin Dashboard Pages (Web Only)
26. Admin Login
27. Admin Dashboard / Analytics Overview
28. Worker Verification Queue
29. User Management (Customers & Professionals)
30. Booking Management / Dispute Resolution
31. Platform Analytics & Reports
32. Content Management (Categories, Pricing)
33. System Settings & Configuration

## File Structure

Each page has its own prompt file in this `/prompts` directory. Files are numbered and named to match the list above. Each prompt is self-contained but references this master context for overall consistency.

---

**Use this document as the foundational context before designing any individual page. Every page prompt file should be read alongside this master context.**
