# Page 17 — Job Requests / Incoming Orders

**Portal**: Service Professional App  
**Assigned To**: Biruh Alemayehu  
**Priority**: High

---

## Prompt for UI/UX Designer AI

Design the **job requests page** for the FixMate professional app. This page shows all incoming service requests that the professional can accept or decline. It's accessible from the "Jobs" tab in the bottom navigation.

### Top Bar
- **Page title**: "Job Requests" / "የሥራ ጥያቄዎች".
- **Filter icon** (top-right): Filter by service type, date, or distance.

### Tab Switcher
- Three tabs below the top bar:
  - **"New"** (default, with count badge "3"): Pending requests awaiting response.
  - **"Accepted"**: Jobs the professional has accepted but not yet started.
  - **"Completed"**: Recent completed jobs.

### New Requests List
- Vertical list of request cards, sorted by urgency (expiring soonest first).
- Each request card (full-width, ~180px height):

  **Header Row**:
  - **Urgency indicator**: Time remaining to respond — "⏱ Expires in 25 min" (amber → red as time decreases).
  - **"New"** tag (right side, small pill, blue).

  **Customer Info Row**:
  - Customer's first name + last initial: "Chera M." (no full name for privacy until accepted).
  - Customer rating (if available): "★ 4.5 customer rating".
  - Member since: "Customer since Jan 2026".

  **Service Details**:
  - **Service type** (bold, 16sp): "Electrical Wiring"
  - **Description** (14sp, grey, max 3 lines with "Read More"): "Two outlets in the bedroom stopped working after a power surge..."
  - **Photos attached**: Small thumbnails if the customer uploaded issue photos (tappable for full view).

  **Logistics Row**:
  - 📍 **Distance**: "2.3 km from you" with a small static map preview.
  - 📅 **Requested Date**: "Mon, May 12, 2026"
  - ⏰ **Requested Time**: "10:00 AM"
  - ⏱️ **Estimated Duration**: "~2 hours"

  **Payment Row**:
  - 💰 **Estimated Earnings**: "450 ETB" (large, bold, teal).
  - Breakdown link: "See breakdown" (platform fee, your take).

  **Action Buttons** (bottom of card, full-width):
  - **"Accept"** (filled, green, left): Tapping confirms the job.
  - **"Decline"** (outlined, grey, right): Tapping shows a reason selector.
  - **"View Details"** text link (center): Opens full job detail page.

### Decline Flow
- When "Decline" is tapped, show a bottom sheet:
  - "Why are you declining?" with selectable reasons:
    - "I'm not available at this time"
    - "Too far from my location"
    - "I don't do this type of work"
    - "Price is too low"
    - "Other" (with optional text input)
  - "Submit" button to confirm decline.
  - Note: "Declining requests won't affect your rating, but responding quickly helps your visibility."

### Accept Confirmation
- On accept, show a brief **success modal**:
  - Green checkmark animation.
  - "Job Accepted! 🎉"
  - "The customer has been notified. The job details are now in your schedule."
  - "View Job Details" button.

### Empty State
- If no new requests: Illustration of a phone with a notification bell.
- "No new requests right now" (18sp, bold).
- "Make sure you're online and your availability is up to date." (14sp, grey).
- Toggle: Quick "Go Online" button if currently offline.

### Design Specifications
- **Screen size**: 360×800px, vertically scrollable.
- **Urgency design**: As expiration approaches, the card's border color transitions from grey → amber → red. At <5 minutes, add a pulsing animation.
- **Sound/haptic**: Note in annotations that new requests should trigger a notification sound and vibration.
- **Auto-refresh**: List should refresh automatically; new requests slide in from the top.
- **Swipe actions**: Swipe right to accept, swipe left to decline (with haptic feedback).

### Deliverables
- Job requests list — multiple requests (1 frame)
- Individual request card — expanded view (1 frame)
- Decline reason bottom sheet (1 frame)
- Accept confirmation modal (1 frame)
- Empty state — no requests (1 frame)
