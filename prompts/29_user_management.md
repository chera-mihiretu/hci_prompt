# Page 29 — User Management (Customers & Professionals)

**Portal**: Admin Dashboard (Web)  
**Assigned To**: Eliyas Siyum  
**Priority**: Medium

---

## Prompt for UI/UX Designer AI

Design the **user management page** for the FixMate admin dashboard. This page allows admins to view, search, and manage all platform users — both customers and service professionals.

### Page Header
- **Title**: "User Management" (24sp, bold).
- **Stats bar**: "Total Users: 1,847 · Customers: 1,523 · Professionals: 324".
- **"Export"** button (top-right): Export user data as CSV.

### Tab Switcher
- **"All Users"**, **"Customers"**, **"Professionals"** — filters the table below.

### Search & Filter Bar
- **Search input** (large, prominent): "Search by name, phone, email, or ID..."
- **Filter dropdowns**:
  - **Status**: "Active", "Suspended", "Deactivated", "Pending Verification".
  - **City**: "Adama", "All Cities".
  - **Registration Date**: Date range picker.
  - **Rating Range** (professionals only): Slider (1.0–5.0).
- **Active filters** shown as removable chips below the search bar.

### User Table
- A **data table** with sortable columns:
  | # | User | Phone | Type | City | Status | Rating | Joined | Actions |
  |---|---|---|---|---|---|---|---|---|
  | 1 | Abebe Kebede (photo) | +251 9... | Professional ⚡ | Adama | Active ✅ | 4.8★ | Jan 2026 | View · Suspend |
  | 2 | Chera Mihiretu (photo) | +251 9... | Customer | Adama | Active ✅ | N/A | Feb 2026 | View · Suspend |

- **Column details**:
  - **User**: Avatar (small, 32px) + Full name. Clicking navigates to user detail.
  - **Phone**: Partially masked (+251 9XX XXX XX).
  - **Type**: "Customer" (grey badge) or "Professional" (teal badge with service icon).
  - **City**: Text.
  - **Status**: Color-coded badge — Active (green), Suspended (red), Deactivated (grey), Pending (amber).
  - **Rating**: Stars (professionals only). "N/A" for customers.
  - **Joined**: Date (e.g., "Jan 2026").
  - **Actions**: "View" link + "Suspend" / "Activate" toggle + three-dot menu for more options.

### User Detail Panel (Side Panel)
- Clicking "View" opens a **right-side panel** (400px wide) with:
  - **Profile section**: Photo, name, phone, email, city, type, joined date.
  - **Account status** with toggle: Active ↔ Suspended.
  - **Activity summary**:
    - For customers: Total bookings, total spent, average rating given.
    - For professionals: Total jobs, total earned, average rating, verification status.
  - **Recent activity** (last 5 actions): Login dates, bookings, reviews written/received.
  - **Admin actions**:
    - "Send Notification" — send a direct message.
    - "Reset Password" (customers with email login).
    - "Suspend Account" — with reason input.
    - "Deactivate Account" — permanent, with confirmation.
    - "View Bookings" — navigates to filtered bookings list.
  - **Admin notes**: Internal notes about this user (text area).

### Pagination
- Table pagination at the bottom: "Showing 1–25 of 1,847" with page navigation (previous, 1, 2, 3... last, next).
- Rows per page selector: 25, 50, 100.

### Design Specifications
- **Screen size**: 1440×900px (desktop), responsive to 1024px.
- **Table**: Alternating row backgrounds (white / off-white) for readability.
- **Sort**: Clicking column headers sorts ascending/descending (arrow indicator).
- **Bulk actions**: Checkbox on each row. Bulk bar: "Suspend Selected", "Send Notification to Selected", "Export Selected".
- **Loading**: Table shows skeleton rows while data loads.

### Deliverables
- User management table — full view (1 frame)
- User detail side panel — customer (1 frame)
- User detail side panel — professional (1 frame)
- Suspend account confirmation modal (1 frame)
- Filtered/search results state (1 frame)
