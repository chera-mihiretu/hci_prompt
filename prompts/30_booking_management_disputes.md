# Page 30 — Booking Management / Dispute Resolution

**Portal**: Admin Dashboard (Web)  
**Assigned To**: Eliyas Siyum  
**Priority**: Medium

---

## Prompt for UI/UX Designer AI

Design the **booking management and dispute resolution page** for the FixMate admin dashboard. This page allows admins to oversee all bookings on the platform and intervene when disputes arise between customers and professionals.

### Page Header
- **Title**: "Booking Management" (24sp, bold).
- **Stats bar**: "Total Bookings: 847 · Active: 23 · Disputes: 5 · Completed Today: 18".

### Tab Switcher
- **"All Bookings"**, **"Active"**, **"Completed"**, **"Cancelled"**, **"Disputes" (with red badge count: "5")**.

### Booking Table
- Data table with sortable columns:
  | # | Booking ID | Customer | Professional | Service | Date/Time | Status | Amount | Actions |
  |---|---|---|---|---|---|---|---|---|
  | 1 | #FX-2026-05847 | Chera M. | Abebe K. | Electrical Wiring | May 12, 10 AM | Confirmed ✅ | 475 ETB | View |
  | 2 | #FX-2026-05832 | Sara T. | Tadesse G. | Plumbing | May 10, 2 PM | Disputed ⚠️ | 350 ETB | View · Resolve |

- **Status color coding**:
  - Pending: Amber
  - Confirmed: Blue
  - In Progress: Teal
  - Completed: Green
  - Cancelled: Grey
  - Disputed: Red (elevated row with red left-border)

### Dispute Resolution Section
- When a disputed booking is clicked, open a **full detail page** with:

  **Dispute Summary Card**:
  - Booking ID, service type, date, amount.
  - Customer name and professional name (both clickable to their profiles).
  - **Dispute filed by**: "Customer — Chera M." (or Professional).
  - **Dispute reason**: Selected from categories: "Poor quality work", "Professional didn't show up", "Overcharged", "Damage to property", "Rude behavior", "Other".
  - **Dispute description**: Full text submitted by the filing party.
  - **Filed on**: "May 11, 2026 at 3:45 PM" (time since filing: "2 days ago").

  **Evidence Section**:
  - **Customer's evidence**: Photos, screenshots, or additional text.
  - **Professional's evidence**: Work photos, timeline, response to dispute.
  - **Booking timeline**: Full audit trail of the booking from creation to dispute.

  **Communication Log**:
  - Messages between customer and professional (if any in-app messaging occurred).
  - Admin can view but not modify these messages.

  **Resolution Actions**:
  - **"Refund Customer"** (partial or full refund amount input).
  - **"Pay Professional"** (release payment if dispute is in favor of professional).
  - **"Warn Professional"** — issue a warning (counts toward suspension threshold).
  - **"Suspend Professional"** — temporary or permanent.
  - **"Dismiss Dispute"** — if unfounded.
  - **Resolution notes** (required text area): Admin must document the reasoning.
  - **"Submit Resolution"** button — sends notification to both parties with the decision.

### Booking Detail View (Non-Dispute)
- For non-disputed bookings, clicking "View" shows:
  - Full booking information (same as customer booking detail).
  - Admin-specific info: Internal booking ID, platform fee collected, payment status.
  - Admin actions: "Cancel Booking", "Reassign Professional", "Adjust Price", "Contact Parties".

### Design Specifications
- **Screen size**: 1440×900px (desktop).
- **Dispute priority**: Disputed bookings should visually stand out with red indicators and elevated cards.
- **SLA tracking**: Show time since dispute was filed. Highlight if >48 hours (SLA breach warning).
- **Resolution templates**: Offer pre-written resolution message templates for common scenarios.

### Deliverables
- Booking management table (1 frame)
- Dispute detail page with evidence (1 frame)
- Resolution action panel (1 frame)
- Booking detail view — non-dispute (1 frame)
