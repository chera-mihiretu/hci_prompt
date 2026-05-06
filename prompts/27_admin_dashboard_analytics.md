# Page 27 — Admin Dashboard / Analytics Overview

**Portal**: Admin Dashboard (Web)  
**Assigned To**: Siham Kasim  
**Priority**: High

---

## Prompt for UI/UX Designer AI

Design the **main admin dashboard and analytics overview page** for the FixMate web admin panel. This is the landing page admins see after logging in. It provides a high-level overview of platform health, key metrics, and quick actions.

### Sidebar Navigation (Persistent)
- A **vertical sidebar** (240px wide, dark charcoal #1E1E1E background, white/teal text):
  - **FixMate logo** (top, small, 32px height).
  - **Admin name** and role (below logo): "Daniel Ts. — Admin" with a small avatar.
  - **Navigation items** (vertical list, icons + labels):
    1. 📊 **Dashboard** (active — teal text, teal left-border indicator)
    2. ✅ **Verification Queue** (with count badge)
    3. 👥 **User Management**
    4. 📋 **Bookings**
    5. 📈 **Analytics & Reports**
    6. 📝 **Content Management**
    7. ⚙️ **Settings**
  - **Divider** before bottom section.
  - **Bottom items**: "🔔 Notifications" (with badge), "❓ Help", "🚪 Log Out".
  - Hover state: Light teal background on item.
  - Active state: Teal left-border (3px), teal text.
  - **Collapsible**: Sidebar can collapse to icon-only mode (60px wide) with a toggle button.

### Top Bar (Main Content Area)
- **Page title**: "Dashboard" (left-aligned, 24sp, bold).
- **Date range picker** (right side): "Last 7 days" dropdown with calendar icon. Options: "Today", "Last 7 Days", "Last 30 Days", "Last 3 Months", "Custom Range".
- **Search bar** (right side): Global search for users, bookings, etc.
- **Notification bell** + **Admin avatar** (far right).

### KPI Cards Row (Top of Content)
- **4 KPI summary cards** in a horizontal row (equal width):
  1. **Total Bookings** (this period): "847" with trend arrow "↑ 12% from last period" (green). Icon: Calendar (teal circle bg).
  2. **Active Professionals**: "124" with "↑ 8 new this month" (green). Icon: Users (green circle bg).
  3. **Revenue (Platform Fees)**: "42,350 ETB" with "↑ 15%" (green). Icon: Money (amber circle bg).
  4. **Average Rating**: "4.6★" with "↓ 0.1" (red — slight decrease). Icon: Star (amber circle bg).
- Each card: White background, rounded (12px), subtle shadow, icon (left), number (large, bold), trend (small, colored), label (grey, 12sp).

### Charts Section (Main Content)
- **Row 1** (two charts side by side, 50/50 width):
  - **Bookings Over Time** (line chart): Daily booking count for the selected period. X-axis: dates, Y-axis: count. Two lines: "Completed" (green) and "Cancelled" (red).
  - **Revenue Over Time** (bar chart): Daily revenue. X-axis: dates, Y-axis: ETB amount. Stacked bars: "Platform Fees" (teal) + "Professional Earnings" (light teal).

- **Row 2** (two charts side by side):
  - **Popular Services** (donut/pie chart): Breakdown of bookings by service category. Segments: Electrical (35%), Plumbing (25%), Painting (15%), Dish/Satellite (12%), Other (13%).
  - **User Growth** (area chart): Cumulative customer and professional sign-ups over time. Two shaded areas.

### Recent Activity Feed (Right Column or Below Charts)
- **"Recent Activity"** section (card format, scrollable, max 10 items):
  - Real-time feed of platform events:
    - "New professional registered: Abebe K. — Pending verification" (2 min ago)
    - "Booking #FX-2026-05847 completed — Rating: 5★" (15 min ago)
    - "Dispute filed on Booking #FX-2026-05832" (1 hour ago)
    - "New customer registered: Sara T." (2 hours ago)
  - Each item: Timestamp, event icon, description, and a "View" link.

### Quick Actions Section
- A row of **quick action buttons**:
  - "Review Pending Verifications (5)" — amber badge.
  - "Resolve Open Disputes (2)" — red badge.
  - "View Flagged Reviews (3)" — grey badge.

### Alerts & Warnings (Conditional)
- If there are system alerts, show a **banner** below the top bar:
  - "⚠️ 5 professional verifications pending for more than 3 days" (amber banner, dismissible).
  - "🔴 2 unresolved disputes require attention" (red banner).

### Design Specifications
- **Screen size**: 1440×900px (desktop), responsive to 1024px.
- **Layout**: Sidebar (240px) + Main content area (1200px max-width, centered).
- **Grid system**: 12-column grid for main content, 24px gutters.
- **Charts**: Interactive — hovering shows tooltips with exact values. Use a modern chart library style (Recharts, Chart.js).
- **Refresh**: Auto-refresh every 5 minutes, with a manual "Refresh" button.
- **Dark mode**: Admin dashboard should support dark mode toggle (dark charcoal backgrounds, lighter text).

### Deliverables
- Admin dashboard — full view with all sections (1 frame, wide)
- Admin dashboard — sidebar collapsed (1 frame)
- Admin dashboard — dark mode (1 frame)
- Individual chart tooltips/hover states (annotations)
