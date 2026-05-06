# Page 08 — Booking Confirmation & Receipt

**Portal**: Customer App  
**Assigned To**: Chera Mihiretu  
**Priority**: Medium

---

## Prompt for UI/UX Designer AI

Design the **booking confirmation and digital receipt page** for FixMate. This page is accessible from "View Booking Details" after a successful booking, or from the bookings list. It serves as a reference document the customer can revisit at any time.

### Top Bar
- **Back arrow** (top-left).
- **Page title**: "Booking Details" / "የቦታ ማስያዣ ዝርዝሮች".
- **Three-dot menu** (top-right): Options — "Cancel Booking", "Reschedule", "Share Details", "Get Help".

### Status Banner
- Full-width colored banner at the top of the content area indicating booking status:
  - **Pending Confirmation** (yellow/amber background, clock icon): "Waiting for professional to confirm..."
  - **Confirmed** (green background, checkmark icon): "Booking confirmed! See you on Monday."
  - **In Progress** (teal background, wrench icon): "Your professional is on their way / currently working."
  - **Completed** (green background, double-checkmark): "Service completed. Please rate your experience."
  - **Cancelled** (red background, X icon): "This booking was cancelled."

### Booking Reference
- **Reference number**: "#FX-2026-05847" (monospace, 18sp, bold, copyable — tap to copy with toast notification).
- **Booked on**: "May 6, 2026 at 10:23 PM" (12sp, grey).

### Professional Card
- Worker's photo (circular, 56px), name (bold), rating (star + number), and verification badge.
- **"Call"** button (circular, phone icon, teal) and **"Message"** button (circular, chat icon, outlined).
- Tappable to navigate to the worker's full profile.

### Service Details Section
- **Service**: "Electrical Wiring (per room)"
- **Description**: Customer's problem description (if provided), truncated with "Read More".
- **Attached photos**: Thumbnail row of the issue photos (tappable for lightbox).

### Schedule Section
- **Date**: "Monday, May 12, 2026" (with calendar icon).
- **Time**: "10:00 AM" (with clock icon).
- **Estimated duration**: "~2 hours".
- **"Add to Calendar"** text button — integrates with device calendar (Google Calendar, etc.).

### Location Section
- **Address**: Full address text.
- **Mini map**: Static map preview (200px height) with a pin at the job location.
- **"Get Directions"** button — opens in device's map app.
- **Access instructions**: "Ring the gate bell twice" (if provided).

### Price Summary Section
- Same breakdown as the booking flow's review step:
  - Service fee: 450 ETB
  - Platform fee: 25 ETB
  - **Total: 475 ETB**
- **Payment method**: "💵 Cash on Completion"
- **Payment status**: "Pending" (yellow badge) or "Paid" (green badge).

### Action Buttons (Bottom)
Context-dependent based on booking status:
- **Pending/Confirmed**: "Reschedule" (outlined) + "Cancel Booking" (red outlined).
- **Completed**: "Rate & Review" (amber, primary) + "Book Again" (outlined).
- **Cancelled**: "Book Again" (amber, primary).

### Cancellation Policy Note
- Small card at bottom (light grey background):
  - "Free cancellation up to 24 hours before the appointment. Late cancellations may incur a fee."
  - Link: "View full cancellation policy".

### Design Specifications
- **Screen size**: 360×800px, vertically scrollable.
- **Section separators**: Subtle 1px dividers (#F0F0F0) with 16px vertical padding.
- **Status banner**: 48px height, full-width, rounded bottom corners (0 top, 12px bottom).
- **Shareable**: The receipt should be designed to look clean when screenshotted or shared (no UI chrome in the middle content area).

### Deliverables
- Booking detail — Pending Confirmation state (1 frame)
- Booking detail — Confirmed state (1 frame)
- Booking detail — Completed state with "Rate" CTA (1 frame)
- Booking detail — Cancelled state (1 frame)
