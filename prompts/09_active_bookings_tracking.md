# Page 09 — Active Bookings / Order Tracking

**Portal**: Customer App  
**Assigned To**: Nahom Sisay  
**Priority**: High

---

## Prompt for UI/UX Designer AI

Design the **active bookings and order tracking page** for FixMate. This page is accessible from the bottom navigation bar's "Bookings" tab. It shows all current and upcoming bookings, and provides real-time tracking when a professional is en route.

### Top Bar
- **Page title**: "My Bookings" / "ቦታ ማስያዣዎቼ" (left-aligned or centered).
- No back arrow (this is a root tab screen).

### Tab Switcher (Below Top Bar)
- Two segmented tabs:
  - **"Active"** (default selected): Shows confirmed, in-progress, and pending bookings.
  - **"Past"**: Shows completed and cancelled bookings (navigates to booking history).
- Active tab: Teal underline (3px), bold text. Inactive: Grey text, no underline.

### Active Bookings List
- Vertical list of booking cards, sorted by date (nearest first).
- Each booking card (full-width, ~130px height):
  - **Status tag** (top-left of card): Colored pill — "Pending" (amber), "Confirmed" (green), "In Progress" (teal), "Professional En Route" (blue).
  - **Worker info row**: Photo (40px, circular) + Name + Star rating.
  - **Service**: "Electrical Wiring" (14sp, bold).
  - **Date & Time**: "Mon, May 12 · 10:00 AM" (14sp, grey, with calendar icon).
  - **Location**: "Home — Adama" (12sp, grey, with pin icon).
  - **Progress bar** (conditional, for "In Progress" status): A thin horizontal bar showing estimated completion (e.g., 60% filled teal).
  - **Action buttons** (bottom-right of card):
    - "View Details" (text button, teal).
    - "Message" (icon button, chat bubble).
    - "Call" (icon button, phone).

### Live Tracking View (When Professional is En Route)
- When a professional has been dispatched and is traveling to the customer's location, show a **special tracking card** at the top of the list (elevated, with a blue border-left):
  - **Map section** (200px height): Embedded map showing:
    - Professional's real-time location (moving pin with their photo).
    - Customer's location (fixed pin, house icon).
    - Route line between them (blue dashed line).
    - **ETA badge** on the map: "Arriving in ~12 min" (floating card on map).
  - **Below the map**:
    - Worker's name and photo (compact row).
    - "Your electrician is on the way!" (14sp, bold).
    - **ETA countdown**: "Estimated arrival: 10:08 AM" (with live countdown).
    - **Action row**: "Call" (phone icon button) + "Message" (chat icon button) + "Share Location" (share icon).
  - A **"Track" button** that expands the map to full-screen for detailed tracking.

### Empty State
- If no active bookings: Friendly illustration of a person relaxing on a couch.
- Text: "No active bookings" (18sp, bold) + "When you book a service, it will appear here." (14sp, grey).
- CTA button: "Browse Services" (amber, navigates to home).

### Booking Status Timeline (Inside Each Card — Expandable)
- A compact collapsible timeline inside each card showing booking progress:
  1. ✅ "Booking placed" — May 6, 10:23 PM
  2. ✅ "Professional confirmed" — May 6, 10:45 PM
  3. 🔵 "Professional en route" — May 12, 9:45 AM (current step, pulsing dot)
  4. ⬜ "Service in progress" — Upcoming
  5. ⬜ "Service completed" — Upcoming
- Collapsible: Show only current step by default, expandable to see full timeline.

### Design Specifications
- **Screen size**: 360×800px, vertically scrollable.
- **Card spacing**: 12px between cards, 16px horizontal margins.
- **Real-time updates**: Cards should update live without requiring manual refresh (indicate with a subtle animation when status changes).
- **Notification integration**: When status changes, a push notification should be referenced in the design (show the notification banner at the top of the screen as an overlay).
- **Badge on bottom nav**: The "Bookings" tab icon should show a badge with the count of active bookings.

### Deliverables
- Active bookings list — multiple bookings (1 frame)
- Live tracking view with en-route map (1 frame)
- Booking card — expanded timeline view (1 frame)
- Empty state — no active bookings (1 frame)
- Status change notification overlay (1 frame)
