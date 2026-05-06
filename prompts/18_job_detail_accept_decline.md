# Page 18 — Job Detail & Accept/Decline

**Portal**: Service Professional App  
**Assigned To**: Biruh Alemayehu  
**Priority**: Medium

---

## Prompt for UI/UX Designer AI

Design the **full job detail page** for the FixMate professional app. This is the expanded view of a job request, showing all available information to help the professional make an informed accept/decline decision.

### Top Bar
- **Back arrow** (top-left).
- **Page title**: "Job Details" / "የሥራ ዝርዝሮች".
- **Timer** (top-right): Countdown to response deadline — "⏱ 24:32 remaining" (amber text).

### Status Banner
- Full-width banner indicating request status:
  - **New Request** (blue): "New request — respond within [time]"
  - **Accepted** (green): "You've accepted this job"
  - **Declined** (grey): "You declined this request"

### Customer Section
- Customer's first name + last initial: "Chera M."
- Customer rating: "★ 4.5" (from previous interactions with other professionals).
- Number of previous bookings on FixMate: "8 bookings completed".
- Member since: "January 2026".
- Note: Full name and contact details only revealed after acceptance.

### Service Details Section
- **Service Type** (bold, 18sp): "Electrical Wiring"
- **Full Description**: Customer's detailed description of the problem (no truncation on this page).
- **Attached Photos**: Full-width gallery of the customer's issue photos (swipeable, tappable for zoom).

### Logistics Section
- **Requested Date**: "Monday, May 12, 2026" (calendar icon).
- **Requested Time**: "10:00 AM" (clock icon).
- **Estimated Duration**: "~2 hours" (timer icon).
- **Location**: Map view (200px height) with a pin showing the general area (exact address hidden until acceptance, shown as a ~500m radius circle for privacy).
  - Distance from professional: "2.3 km from your current location".
  - Estimated travel time: "~10 min by car, ~25 min on foot".

### Earnings Breakdown Section
- **Total Estimated Earnings**: "450 ETB" (large, bold, teal).
- Breakdown:
  - Customer pays: 475 ETB
  - Platform fee (5%): -25 ETB
  - **Your earnings**: 450 ETB
- Note: "Final amount may vary based on actual work. You can adjust the price with customer agreement after the job."

### Action Buttons (Sticky Bottom)
- Two large buttons at the bottom of the screen (sticky):
  - **"Accept Job"** (full-width if only one option, or left half — green, filled, white text, 48px height).
  - **"Decline"** (right half — grey, outlined, 48px height).
- If already accepted: Show **"Navigate to Location"** (teal, with map pin icon) + **"Contact Customer"** (outlined, phone icon).
- If already declined: Show a muted "You declined this job" message with no action buttons.

### Additional Information
- **Special Instructions**: Customer's access notes (if any): "Ring the gate bell twice. Third floor, no elevator."
- **Similar Past Jobs**: "You've completed 12 similar electrical jobs with an average rating of 4.9★" — builds confidence.

### Design Specifications
- **Screen size**: 360×800px, vertically scrollable.
- **Privacy**: Emphasize that customer details are partially hidden until acceptance (show why: "Full details available after you accept").
- **Map interaction**: The map should be non-interactive (static preview) — just shows the general area.
- **Timer urgency**: When <10 minutes remain, the timer should pulse red.

### Deliverables
- Job detail — new request state (1 frame)
- Job detail — accepted state with full details revealed (1 frame)
- Job detail — declined state (1 frame)
- Photo gallery expanded (1 frame)
