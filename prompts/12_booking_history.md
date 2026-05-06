# Page 12 — Booking History

**Portal**: Customer App  
**Assigned To**: Nahom Sisay  
**Priority**: Medium

---

## Prompt for UI/UX Designer AI

Design the **booking history page** for FixMate. This page shows all past (completed and cancelled) bookings. It is accessible from the "Past" tab on the bookings screen or from the profile settings.

### Top Bar
- **Back arrow** (top-left).
- **Page title**: "Booking History" / "የቦታ ማስያዣ ታሪክ".
- **Search icon** (top-right) to search bookings by worker name, service type, or date.

### Filter Bar
- Horizontally scrollable filter chips:
  - **"All"** (default, active).
  - **"Completed"** (green dot indicator).
  - **"Cancelled"** (red dot indicator).
  - **Date range picker** chip: "Last 30 days", "Last 3 months", "Last 6 months", "All time".

### Booking History Cards
- Vertical list of compact booking cards, grouped by month (section headers: "May 2026", "April 2026", etc.).
- Each card (~100px height):
  - **Left**: Worker photo (40px, circular) with status overlay icon.
  - **Center**:
    - Service name (14sp, bold): "Electrical Wiring".
    - Worker name (12sp, grey): "by Abebe Kebede".
    - Date (12sp, grey): "May 12, 2026 · 10:00 AM".
  - **Right**:
    - Price paid (14sp, bold, teal): "475 ETB".
    - Status badge: "Completed ✓" (green) or "Cancelled ✗" (red).
  - **Bottom row** (conditional):
    - If completed & not reviewed: "⭐ Rate this service" (amber text link).
    - If completed & reviewed: "★★★★☆ Your rating" (amber stars, small).
    - "Book Again" (teal text link).

### Card Tap Behavior
- Tapping navigates to the full **Booking Confirmation & Receipt** page for that booking.

### Summary Statistics (Top of Page)
- A compact stats bar above the list:
  - "**12** Bookings" | "**10** Completed" | "**2** Cancelled" | "**4.6★** Avg Given"
- Horizontal row, evenly spaced, 12sp text, teal for numbers.

### Empty State
- If no booking history: Illustration of a toolbox.
- "No booking history yet" (18sp, bold).
- "Your completed and cancelled bookings will appear here." (14sp, grey).
- CTA: "Book Your First Service" (amber button).

### Design Specifications
- **Screen size**: 360×800px, vertically scrollable.
- **Card spacing**: 8px vertical gap, 16px horizontal margins.
- **Month section headers**: Sticky while scrolling through that month's bookings.
- **Pagination**: Load 20 bookings initially, infinite scroll for more.
- **Pull-to-refresh**: Supported.

### Deliverables
- Booking history — with multiple bookings (1 frame)
- Booking history — with active filter (1 frame)
- Empty state (1 frame)
- Search expanded (1 frame)
